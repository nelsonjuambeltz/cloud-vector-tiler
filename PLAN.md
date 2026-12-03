# Vector Tile Pipeline: Project Plan

Event-driven pipeline. When a geospatial file is created or changed in a source S3 bucket, a tiling engine turns it into **one PMTiles archive** of Mapbox Vector Tiles and writes it to an output bucket. The engine is `ogr2ogr` (GDAL PMTiles driver) by default, or [tippecanoe](https://github.com/felt/tippecanoe) (Felt's open-source fork) when selected (§4). When the source file is deleted, its archive is deleted too. A CloudFront distribution serves each archive **two ways**:

- **Direct.** Clients that read PMTiles (MapLibre, OpenLayers, Leaflet, QGIS, GDAL) fetch the archive with HTTP range requests. No compute is involved.
- **Decoded.** All other clients, including Mapbox GL JS and the Mapbox mobile SDKs, get standard `{z}/{x}/{y}.pbf` tiles and TileJSON from a small decoder Lambda.

Infrastructure is Terraform. Tests run on the official **AWS Emulator** (GA 2026-11-11). The plan ends with a best-effort GCP port and a cost assessment.

---

## 0. Assumptions and interpretations (confirm before starting)

| # | Requirement as written | How this plan reads it |
|---|---|---|
| A1 | "ECR task triggered with an S3 trigger" | An **ECS Fargate task** that runs an image stored in **ECR**, started by **S3 → EventBridge → ECS RunTask**. ECR only stores images and can't run anything, so this is the closest working match. |
| A2 | "Terraform self hosted on AWS" | **Confirmed.** Terraform state lives in an S3 bucket in your own AWS account: an S3 backend with native lock files (`use_lockfile = true`, Terraform ≥ 1.10, no DynamoDB). The deploy command creates the state bucket itself (§3.2). Terraform runs locally on the user's machine; nothing runs Terraform inside AWS (D5). |
| A3 | "Everything except the buckets on a private VPC" | Everything that can attach to a VPC (the Fargate tasks and the decoder Lambda) runs in **private subnets with no IGW and no NAT**. Regional services that can't sit in a VPC (EventBridge, ECR, CloudWatch Logs, SQS DLQ) are reached only through **VPC endpoints**. CloudFront is a global edge service and can't sit in a VPC either. It reaches the bucket through OAC and the Lambda through a function URL locked to the distribution with OAC. With `tile_access = private` there is no CloudFront: an `execute-api` interface endpoint is added, and all reads stay inside the VPC (§1.1). |
| A4 | "All zoom levels" | The GDAL PMTiles/MVT drivers support z0–z22, and both tiling engines are held to that range. Tile counts grow ~4× per zoom level, so the zoom range, simplification and tiling engine are configurable. With tippecanoe, high max zooms are more practical, because it thins dense data by density at low zooms instead of cutting tiles off at a size limit (§4). The container has a built-in default for every setting. Any env var set at project creation (`TF_VAR_tile_*`, §4.1) replaces its default. An optional custom function can then overwrite some or all of the values per file, based on business rules (§4.2). The built-in default is **0–22, no simplification**, as asked; see the cost section and Decision D1. |
| A5 | "Formats readable by ogr2ogr" | Single-file formats are accepted directly: GPKG, GeoJSON(Seq), FlatGeobuf, KML/KMZ, GML, GPX, CSV with geometry, Parquet/GeoParquet, etc. Multi-file formats (Shapefile, FileGDB, MapInfo TAB) must be uploaded **as a `.zip`** and are read through `/vsizip//vsis3/`. A bare `.shp` upload would fire before its `.dbf`/`.shx` siblings arrive. |
| A6 | "Mapbox Vector Tiles" output | The tiles are standard MVT, gzip-compressed, stored inside one PMTiles v3 archive per source instead of as loose `{z}/{x}/{y}.pbf` objects. Clients that need loose XYZ tiles still get them at the same kind of URL through the decoder (§1), so all tile clients stay compatible. **Confirmed:** one PMTiles archive per source (D2). |
| A7 | "Plug and play" | The user sets AWS credentials and, optionally, `TF_VAR_*` env vars, then runs **one command** (`./deploy`, or `.\deploy.ps1` on Windows). That command creates the Terraform state bucket, builds both container images and pushes them to ECR, applies all infrastructure, and prints the URLs. It is idempotent: the same command updates an existing deployment. Only Terraform, the AWS CLI and Docker need to be installed. Details are in §3.2. |
| A8 | "Tiles public, private or authenticated" | One setting, `TF_VAR_tile_access`, takes `public` (default), `authenticated` or `private` and applies to both read paths. **Authenticated** accepts only **access grants**: credentials that a system admin issues and can revoke one at a time. Clients send a grant with standard HTTP authentication (Basic or Bearer) or as an `access_token` query parameter, so browsers, desktop GIS (QGIS, GDAL) and native apps all work. **Private** means reachable only from inside the VPC: there is no CloudFront, reads go to S3 through VPC endpoints, and the decoder sits behind a private API Gateway. Details are in §1.1. |

---

## 1. Architecture (AWS)

```
                 ┌──────────────────────────── AWS account ──────────────────────────────┐
  upload/delete  │                                                                       │
 ──────────────▶ │  S3 source bucket ──(EventBridge notifications)──▶ EventBridge rules   │
                 │                                                     │  Object Created  │
                 │                                                     │  Object Deleted  │
                 │                                                     ▼                  │
                 │                                    ECS RunTask (input transformer →    │
                 │                                    containerOverrides: MODE,BUCKET,KEY) │
                 │                                    retry policy + SQS DLQ + alarm      │
                 │  ┌──────────── VPC (private subnets only, 2 AZ) ────────────────┐      │
                 │  │  Fargate task "tiler" (image from ECR)                       │      │
                 │  │    MODE=tile   : GDAL or tippecanoe → out.pmtiles → PUT      │      │
                 │  │    MODE=delete : DeleteObject archive + marker               │      │
                 │  │  Lambda "decoder" (PMTiles → z/x/y + TileJSON, read-only)    │      │
                 │  │  SG: egress 443 only → endpoint SG + S3 prefix list          │      │
                 │  │  Endpoints: S3 (gateway), ecr.api, ecr.dkr, logs (interface) │      │
                 │  └──────────────────────────────────────────────────────────────┘      │
                 │                          ▼                         ▲                   │
                 │   S3 output bucket  pmtiles/<name>.pmtiles         │ GetObject (range) │
                 │                     meta/<name>.json               │                   │
                 │          ▲ OAC (range GET)                         │                   │
                 │          │                         Lambda function URL (OAC, AWS_IAM)  │
                 │  CloudFront ── /pmtiles/*  ──▶ S3 origin           │                   │
                 │            └── /tiles/*    ──▶ decoder origin ─────┘                   │
                 └──────────┬────────────────────────────────────────────────────────────┘
                            ▼
        PMTiles clients:  https://<cdn>/pmtiles/<name>.pmtiles          (range requests)
        Other clients:    https://<cdn>/tiles/<name>/{z}/{x}/{y}.pbf    https://<cdn>/tiles/<name>.json
```

Design points:

- **One image, two modes.** Deletion uses the same ECS task (`MODE=delete`), so there is a single compute artifact, a single IAM task role and a single network path for tile production.
- **Event wiring.** Enable `eventbridge = true` on the source bucket. Rule 1 matches `detail-type: "Object Created"`. Rule 2 matches `"Object Deleted"`, which covers both permanent deletes and `Delete Marker Created` on versioned buckets. Both rules filter `object.key` by a suffix allow-list (A5). An input transformer maps `detail.bucket.name`, `detail.object.key` and `detail.object.etag` to container env overrides. An optional Rule 3 (`retile_on_tag_change = true`) matches `Object Tags Added`/`Object Tags Deleted` and starts `MODE=tile`. This is useful when the custom function reads object tags (§4.2): changing a file's tags re-tiles it without uploading it again.
- **Output layout.** Each source key maps to a `<name>`. The name is a single URL path segment: a slug of the key plus a short hash of the full key (for example `city-roads-gpkg-3f9a1c2e`), so it is deterministic, collision-free and needs no escaping. `keys.py` computes it, and the tile and delete modes share that code. Names use only `a–z`, `0–9` and `-`, so the grant check at the edge (§1.1) can read the name from every path unambiguously and compare it as a whole.
  - `pmtiles/<name>.pmtiles`: the archive. Tiles inside it are gzip-compressed MVT (PMTiles header `tile_compression = gzip`). It is stored with `Content-Type: application/vnd.pmtiles` and **without** an object-level `Content-Encoding`, because range readers need the raw bytes.
  - `meta/<name>.json`: the source key, ETag, version ID, tile count, layer list, and the **resolved tiling parameters with the source of each value** (container default, env var or custom function). This prefix is not exposed through CloudFront.
- **Tiling parameters.** For each file, the tiler resolves the zoom range and simplification in three steps, each overriding the previous one:
  1. Container defaults.
  2. Env vars, where set.
  3. The custom function, which by default changes nothing.

  The result is then validated. Details are in §4.1–4.2.
- **Two consumption paths from one stored object.**
  - **Direct (`/pmtiles/*`).** A CloudFront behavior with the S3 bucket as its origin through **OAC**. Range requests pass through and CloudFront caches them. MapLibre GL JS (`pmtiles` protocol), MapLibre Native (`pmtiles://`), OpenLayers (`ol-pmtiles`), Leaflet (`protomaps-leaflet`), QGIS and GDAL read the archive directly, and no Lambda runs.
  - **Decoded (`/tiles/*`).** A CloudFront behavior whose origin is the **decoder Lambda function URL** (auth `AWS_IAM`, OAC). It uses the Protomaps serverless PMTiles decoder (pinned version, or a thin fork), packaged as a **Lambda container image in ECR** so it is built and shipped exactly like the tiler (§3.2), and maps `/tiles/<name>/{z}/{x}/{y}.pbf` and `/tiles/<name>.json` (TileJSON) to range reads of `pmtiles/<name>.pmtiles`. Mapbox GL JS and the Mapbox mobile SDKs use the TileJSON URL as an ordinary vector source. Decoded tiles get a long cache TTL, so the Lambda runs about once per tile per edge per TTL.
  - **CORS.** The S3 bucket CORS rule allows `GET`/`HEAD` with the `Range` and `If-Match` headers and exposes `ETag`, `Content-Range` and `Content-Length`. The `/pmtiles/*` behavior uses the managed `CORS-S3Origin` origin-request policy and a response-headers policy with the allowed origins (variable). The decoder sets CORS headers itself. In `authenticated` mode all three also allow the `Authorization` request header (§1.1).
- **Idempotency and ordering, with no extra database:**
  - The tile task does a `HeadObject` on the source at start and again just before publishing. If the ETag doesn't match the event, a newer event exists, so the task exits 0 without writing.
  - A modified file is handled by **one atomic overwrite** of `pmtiles/<name>.pmtiles` (multipart upload above 5 GB, still a single object), followed by the marker. A reader never sees a half-written tile set, and stale tiles from zoom or extent changes disappear with the old archive. The old sync-with-delete step is no longer needed.
  - The delete task first confirms with `HeadObject` that the source is really gone. Out-of-order delivery can otherwise put a delete after a re-upload. It then deletes the archive and the marker (2 requests).
- **Cache coherence on replacement.** A client or CDN can hold the old archive's header and directories while fetching byte ranges from the new archive. Two mitigations:
  - `/pmtiles/*` uses a short TTL (`Cache-Control: max-age=300`, variable). The PMTiles JS client and the decoder both key their header/directory cache on the object `ETag` and re-read the header when it changes.
  - `/tiles/*` decoded tiles use a longer TTL (variable, default 1 day), since each response is self-contained. An update shows up after at most one TTL.
  - Decision D6 covers instant invalidation if that delay is too long.
- **Large inputs.** Task CPU/memory and **ephemeral storage (up to 200 GiB)** are variables. GDAL reads the source by streaming (`/vsis3/`) and writes the archive to local disk, because the PMTiles writer needs a seekable file and a temporary MBTiles. With the `tippecanoe` engine, the local FlatGeobuf copies and tippecanoe's temporary files also use this disk (§4). The archive is then uploaded in parallel multipart parts.
- **Bulk-upload backpressure.** EventBridge → RunTask has no queue, so a bulk load can hit Fargate's concurrent-task quota and RunTask throttling. The target gets a retry policy (max age 24 h) and an SQS DLQ with a CloudWatch alarm. Decision D3 covers an optional SQS-buffered variant.
- **Task-failure alarm.** The DLQ only receives events that EventBridge couldn't deliver to RunTask. A task that starts and then fails (non-zero exit, out of memory, image pull error) never reaches it. A separate EventBridge rule catches those:
  - It matches `ECS Task State Change` with `lastStatus = STOPPED` on the tiler cluster and task-definition family, where a container exit code is not `0` or the task never started (`stopCode = TaskFailedToStart`).
  - Its target is a CloudWatch Logs log group, which keeps one record per failed task: the task ARN, the `MODE`/`BUCKET`/`KEY` overrides, the stop code and reason, and the exit codes.
  - A CloudWatch alarm on the rule's `MatchedEvents` metric goes into `ALARM` when any task fails.
  - Failed tasks are **not retried**. After fixing the cause, re-run the file with `scripts/retile`. The alarm has no notification action; adding one (for example an SNS topic) is a later change.

### 1.1 Tile access modes (`tile_access`)

One setting decides who can read tiles. Both read paths always follow the same mode. The diagram above shows `public`/`authenticated`. Tile production (bucket → EventBridge → Fargate) is the same in every mode.

| `TF_VAR_tile_access` | Who can read | Direct path (PMTiles) | Decoded path (XYZ + TileJSON) |
|---|---|---|---|
| `public` (default) | Anyone | CloudFront `/pmtiles/*` → S3 (OAC) | CloudFront `/tiles/*` → decoder function URL (OAC) |
| `authenticated` | Anyone presenting a valid, unexpired, unrevoked **access grant** issued by an admin | Same, with the grant-check function on the behavior | Same, with the grant-check function on the behavior |
| `private` | Only clients **inside the VPC**, or networks whose S3 endpoint IDs are listed | S3 directly, through a VPC endpoint | Private API Gateway → decoder, through an `execute-api` interface endpoint |

Terraform `validation` rejects any other value. Mode-specific variables set in the wrong mode, for example `tile_grant_admin_principal_arns` with `public`, fail at plan time instead of being silently ignored.

**`authenticated`: admin-issued access grants**

- **What a grant is.** A grant gives one client read access to a set of tilesets until an expiry date.
  - Only a system admin creates grants, with `scripts/grant` (below).
  - The project has no sign-up, login or token endpoint. Holding a grant doesn't let anyone create another one.
- **The credential.**
  - `scripts/grant issue` generates a random 256-bit token with a fixed prefix: `tsg_<43 base64url characters>`. The prefix lets secret scanners (for example, custom patterns in GitHub secret scanning) find leaked tokens.
  - The token is printed once, so the admin can hand it to the user. It is never stored, only its SHA-256 hash.
- **Where grants live.**
  - **Edge copy: a CloudFront KeyValueStore.**
    - The key is the SHA-256 hash of the token (hex).
    - The value is JSON of at most 1 KB: grant ID, client ID, allowed tilesets (a list of `<name>`s, or `*`), expiry, and optional IP CIDRs.
    - The store holds only hashes, so reading it gives no usable credential.
  - **Record of truth: `grants/<grant_id>.json` in the output bucket.**
    - It holds the same fields, plus who issued the grant, when, and when it was revoked.
    - It isn't exposed through CloudFront, because the OAC grant covers `pmtiles/*` only.
    - `scripts/grant sync` rebuilds the store from these records. `./deploy` runs it after every apply in `authenticated` mode (§3.2), so recreating the store, for example after switching modes, loses no grants.
  - Terraform creates the store but never manages its entries, so no grant data enters Terraform state.
- **Enforcement at the edge.** A CloudFront Function (`edge/grant-check.js`, runtime `cloudfront-js-2.0`, associated with the store) runs on viewer request on every behavior, cache hits included. For each request it:
  1. Lets `OPTIONS` through without a grant, because CORS preflights never carry credentials.
  2. Reads the token from the first of these it finds:
     - `Authorization: Bearer <token>` (RFC 6750 §2.1);
     - `Authorization: Basic` with the client ID as user name and the token as password (RFC 7617);
     - the `access_token` query parameter (RFC 6750 §2.3).
  3. Hashes the token, looks the hash up in the store, and checks:
     - the expiry;
     - the client ID (Basic only);
     - the viewer IP, if the grant lists IP ranges.
  4. Reads `<name>` from the path and checks it against the grant's tilesets. The recognized paths are `/pmtiles/<name>.pmtiles`, `/tiles/<name>.json` and `/tiles/<name>/{z}/{x}/{y}.pbf`. Any other path is refused.

  Responses:
  - **No credential: 401** with `WWW-Authenticate: Basic realm="tiles", Bearer realm="tiles"` (RFC 9110). If the request has an `Origin` header (a browser `fetch`), the `Basic` challenge is left out, so the browser doesn't show a login dialog.
  - **Unknown, expired or revoked grant, wrong tileset or wrong IP: 403.**
  - Tokens are 256-bit random values, so guessing one isn't practical. The optional WAF rate-based rule (§2) also limits repeated attempts.
- **Revocation and changes.**
  - `scripts/grant revoke --grant <id>` or `--client <id>` deletes the store entries and marks the records revoked. CloudFront propagates store changes to edge locations within seconds; L5 measures the actual delay. No redeploy is needed, and other grants are unaffected.
  - `scripts/grant update` changes a grant's tilesets, expiry or IP ranges the same way. The user keeps the same token.
- **Admin CLI (`scripts/grant`).**
  - `issue --client <id> --tilesets <name,…|'*'> [--expires 90d|<date>|never] [--ip <cidr,…>] [--note …]`: prints the token once, plus ready-to-paste settings for the clients below.
  - `list [--client <id>]`, `show <grant>`, `update <grant> …`, `revoke …`, `sync`.
  - `prune` deletes expired entries from the store and marks their records expired.
  - Store writes need the store's ETag (optimistic locking), so the script retries on a conflict. The store's API is signed with SigV4A, which AWS CLI v2 supports, and boto3 supports with the `crt` extra.
  - Only principals in `tile_grant_admin_principal_arns` (default: the deployer) can run it (§2).
- **Limits.**
  - The store holds up to 5 MB, roughly 15,000 to 20,000 grants.
  - A value holds at most 1 KB, so one grant can list about 20 tilesets by name. For more, issue several grants or use `*`.
  - A grant with no expiry must be requested explicitly with `--expires never`.
- **How clients send a grant.** Every method below uses open standards and works with open-source clients. Header methods keep the token out of URLs, logs and shared project files, so prefer them where the client supports them.

  | Client | Direct path (PMTiles) | Decoded path (XYZ + TileJSON) |
  |---|---|---|
  | **MapLibre GL JS** | `pmtiles://https://<cdn>/pmtiles/<name>.pmtiles?access_token=…` (every range request reuses that URL) | TileJSON URL with `?access_token=…` (the decoder copies the token into the tile URLs, below), or a `transformRequest` hook that adds `Authorization: Bearer …` |
  | **OpenLayers** (`ol-pmtiles`), **Leaflet** (`protomaps-leaflet`) | Archive URL with `?access_token=…` | XYZ URL template with `?access_token=…` |
  | **QGIS** | GDAL/OGR layer on `/vsicurl/https://<cdn>/pmtiles/<name>.pmtiles`, with the token in the URL or in a GDAL config file `[credentials]` section | Vector tile connection (XYZ template) with a **Basic** authentication config (client ID + token). QGIS keeps the token in its encrypted authentication database, not in the project file. |
  | **GDAL/OGR** (command line, and Python through GDAL, pyogrio or fiona) | `/vsicurl/https://<cdn>/pmtiles/<name>.pmtiles` with any of:<br>• `GDAL_HTTP_AUTH=BASIC` + `GDAL_HTTP_USERPWD=<client>:<token>`;<br>• `GDAL_HTTP_AUTH=BEARER` + `GDAL_HTTP_BEARER` (GDAL ≥ 3.9);<br>• the same options for a URL prefix, in the `[credentials]` section of a GDAL config file (GDAL ≥ 3.5) | Not needed: GDAL reads the archive directly |
  | **MapLibre Native** (Android, iOS) | `pmtiles://https://…?access_token=…`, in releases that read PMTiles | A style or TileJSON URL with `?access_token=…` needs no code. To send a header instead, use an OkHttp interceptor (Android) or `MLNNetworkConfiguration` (iOS). |
  | **Mapbox GL JS, Mapbox mobile SDKs** (not open source, still supported) | Not supported (no PMTiles reader) | TileJSON URL with `?access_token=…`, or `transformRequest` / `HttpServiceInterceptor` adding the header |

  **P0 checks:**
  - Does QGIS apply an authentication config to PMTiles sources, through its vector tile layer or a GDAL layer? If not, QGIS users put the token in the archive URL, or use the XYZ path with Basic auth.
  - Which MapLibre Native releases read PMTiles, and do they keep the query string on every range request?
  - Confirm that the GDAL options in the table behave as described in the pinned GDAL version.
- **TileJSON.**
  - If a TileJSON request carries `access_token`, the decoder copies it into the `tiles` URLs. Clients that take only a TileJSON URL then need nothing else.
  - `/tiles/*.json` gets its own behavior:
    - its origin request policy forwards `access_token` to the decoder;
    - its cache key includes `access_token`, so a cached TileJSON is never served with another grant's token.
  - The function runs before the cache, so a revoked grant can't read a cached TileJSON either.
  - The decoder doesn't log query strings.
  - Header-based clients send the header on every request, so their TileJSON contains no token.
- **Caching.**
  - Tile and archive cache keys exclude `access_token` and `Authorization`, so all authorized clients share cached tiles.
  - The viewer's `Authorization` header is never forwarded to an origin. The decoder origin authenticates CloudFront through OAC, which uses its own `Authorization` header.
- **CORS.**
  - A query-string token adds no CORS preflight.
  - A browser request with an `Authorization` header triggers a preflight. So the response-headers policy, the S3 bucket CORS rule and the decoder all allow the `Authorization` request header, and `Access-Control-Max-Age` caches the preflight.
  - The function's 401 and 403 responses carry the same CORS headers, so browser apps can read the error.
- **Logging.** CloudFront standard logs record query strings. If logging is on, tokens sent as `access_token` appear in those logs, so treat them as secret or prefer the header methods.
- **No cookies.**
  - Cross-origin browser clients would still need code (`credentials: 'include'`) to send a cookie, and the project would need a route that sets it.
  - Query strings and headers already cover every client in the table.
  - Open item in D7.

**`private`: VPC only**

- **No internet-facing surface.** No CloudFront distribution, WAF, OAC or decoder function URL is created. The `cdn_domain` output is `null`. The `pmtiles_base_url` and `tiles_base_url` outputs give the in-VPC URLs in every mode.
- **Direct path.**
  - Clients in the VPC fetch `https://<output_bucket>.s3.<region>.amazonaws.com/pmtiles/<name>.pmtiles` with range requests, through the S3 gateway endpoint, **without credentials**.
  - The output bucket policy grants `s3:GetObject` on `pmtiles/*` to `Principal: *` only when `aws:SourceVpce` is this VPC's endpoint or one of `tile_reader_vpce_ids`. Block Public Access stays on, because S3 doesn't treat a policy restricted by `aws:SourceVpce` as public.
  - **Readers in other VPCs** in the same region: create an S3 gateway endpoint in that VPC and add its ID to `tile_reader_vpce_ids`.
  - **Peered VPCs, VPN and Direct Connect** can't use gateway endpoints. Set `private_s3_interface_endpoint = true` (≈$7/AZ/month); that endpoint's ID is added to the policy automatically.
  - Reader workloads placed **in this VPC** inherit its S3 gateway endpoint policy, which allows only the project buckets (§2). They can add the other buckets they need with `extra_s3_endpoint_arns`.
- **Decoded path.**
  - A **private REST API Gateway** (endpoint type `PRIVATE`) proxies to the decoder Lambda. Clients reach it through an `execute-api` interface endpoint in the private subnets.
  - The API resource policy denies any request whose `aws:SourceVpce` isn't that endpoint. The endpoint SG allows 443 only from `tile_reader_cidrs` (default: the VPC CIDR).
  - Binary media type `*/*` lets the `.pbf` bytes through. API Gateway supplies the TLS certificate, so there's no certificate to manage.
  - URL: `https://<api-id>-<vpce-id>.execute-api.<region>.amazonaws.com/tiles/…`. This hostname also works from peered networks. From inside the VPC, `https://<api-id>.execute-api.<region>.amazonaws.com/…` works when private DNS is on.
- **No CDN cache.** Every decoded tile request runs the decoder. The decoder sets `Cache-Control` so clients cache tiles, and API Gateway caching is optional (`private_api_cache_size`, charged hourly).
- **Smoke test.** `./deploy` can't reach the VPC from outside. It instead runs the tiler image once as a Fargate task with `MODE=probe`, which fetches both URLs from inside the VPC and reports the result (§3.2).

**Switching modes.** Change `tile_access` and run `./deploy`. That adds or removes CloudFront, the grant-check function and its KeyValueStore, the private API and its endpoint. Archives are untouched, but URLs change between CDN and in-VPC forms. Creating or deleting CloudFront takes several minutes. Switching between `public` and `authenticated` keeps the same CDN domain, so only whether clients send a grant changes. Grant records in `grants/` survive every switch, and `./deploy` re-syncs them into the store when `authenticated` is turned back on. A grant revoked while the store didn't exist stays revoked, because its record says so.

---

## 2. Least-privilege IAM and network policy

| Principal | Allowed actions | Scoped to |
|---|---|---|
| **Task execution role** | `ecr:GetAuthorizationToken` (account-level, `*` required); `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer`; `logs:CreateLogStream`, `logs:PutLogEvents` | Tiler repo ARN; tiler log-group ARN |
| **Task role** | `s3:GetObject`, `s3:GetObjectVersion`, `s3:GetObjectTagging` | `arn:…:source-bucket/*` |
| | `s3:ListBucket` (only for HeadObject 404-vs-403 semantics, so the delete task can tell "gone" from "denied") | `arn:…:source-bucket` (the bucket ARN: `ListBucket` is a bucket-level action and has no effect on an object ARN) |
| | `s3:PutObject`, `s3:DeleteObject`, `s3:AbortMultipartUpload` | `arn:…:output-bucket/pmtiles/*`, `arn:…:output-bucket/meta/*` |
| | `kms:Decrypt` / `kms:GenerateDataKey` (only if SSE-KMS) | Per-bucket CMKs, `kms:ViaService = s3.<region>.amazonaws.com` |
| | `s3:GetObject` (only if `tiler_policy_read_arns` is set) | Exactly the object ARNs a custom policy needs, such as a lookup table. These are also added to the S3 gateway endpoint policy, because the task has no other route out. |
| **Decoder Lambda role** | `s3:GetObject` (read-only; no list, no write) | `arn:…:output-bucket/pmtiles/*` |
| | `logs:CreateLogStream`, `logs:PutLogEvents`; `ec2:CreateNetworkInterface`/`DescribeNetworkInterfaces`/`DeleteNetworkInterface` (VPC attachment, from `AWSLambdaVPCAccessExecutionRole` scoped down where the API allows) | Decoder log group; account |
| | `kms:Decrypt` (only if SSE-KMS) | Output CMK, `kms:ViaService` condition |
| **Decoder ECR repository policy** | `ecr:BatchGetImage`, `ecr:GetDownloadUrlForLayer` for `lambda.amazonaws.com` | `Condition aws:SourceArn = <decoder function ARN>`. The Lambda service pulls the image at deploy time, outside the VPC. |
| **Deployer** (whoever runs `./deploy`) | Create/update everything in this table, plus `s3:CreateBucket`/`PutBucket*` on the state bucket and `ecr:InitiateLayerUpload`/`UploadLayerPart`/`CompleteLayerUpload`/`PutImage` on the two repos | A least-privilege deployer policy ships as `infra/deployer-policy.json`, and an L2 test keeps it in sync with the resources Terraform manages. AdministratorAccess works for a first try. |
| **Decoder function URL resource policy** (`public`/`authenticated`) | `lambda:InvokeFunctionUrl` for `cloudfront.amazonaws.com` | `Condition aws:SourceArn = <distribution ARN>`; auth type `AWS_IAM`, so direct calls to the URL are rejected |
| **CloudFront OAC (bucket policy grant)** (`public`/`authenticated`) | `s3:GetObject` for `cloudfront.amazonaws.com` | `arn:…:output-bucket/pmtiles/*` only, `Condition aws:SourceArn = <distribution ARN>`. `meta/*` is never readable from the edge. |
| **Grant admins** (`authenticated`): `tile_grant_admin_principal_arns` (default: deployer) | `cloudfront-keyvaluestore:DescribeKeyValueStore`, `GetKey`, `ListKeys`, `PutKey`, `DeleteKey`, `UpdateKeys` | The grant KeyValueStore ARN only |
| | `s3:GetObject`, `s3:PutObject` | `arn:…:output-bucket/grants/*`. No other principal has any access to `grants/*`. |
| | `s3:ListBucket` with `s3:prefix = grants/` | `arn:…:output-bucket` (the bucket ARN; the prefix condition limits the listing to `grants/`) |
| **Grant-check function** (`authenticated`) | Reads the KeyValueStore through its function association; no IAM role | The one associated store |
| **In-VPC read grant (bucket policy)** (`private`) | `s3:GetObject` for `Principal: *` | `arn:…:output-bucket/pmtiles/*` only, `Condition aws:SourceVpce ∈ {gateway endpoint, optional S3 interface endpoint, tile_reader_vpce_ids}` |
| **Private API resource policy** (`private`) | `execute-api:Invoke` for `Principal: *` | Allowed only when `aws:SourceVpce` is the project's `execute-api` endpoint; everything else denied explicitly |
| **Decoder invoke permission** (`private`) | `lambda:InvokeFunction` for `apigateway.amazonaws.com` | `Condition aws:SourceArn = <API execution ARN>/*/GET/tiles/*` |
| **EventBridge invoke role** | `ecs:RunTask` with `Condition ArnEquals ecs:cluster = <cluster ARN>` | Task-definition family ARN (`…:task-definition/tiler:*`) |
| | `iam:PassRole` with `Condition iam:PassedToService = ecs-tasks.amazonaws.com` | Only the two task roles above |
| | `sqs:SendMessage` | DLQ ARN |
| **Task-failure log group resource policy** | `logs:CreateLogStream`, `logs:PutLogEvents` for `events.amazonaws.com` | The task-failure log group only, `Condition aws:SourceArn = <task-failure rule ARN>` |

Trust policies: the task roles trust `ecs-tasks.amazonaws.com`, and the decoder role trusts `lambda.amazonaws.com`. Each has `aws:SourceAccount` (and, for ECS, `aws:SourceArn`) conditions against confused-deputy attacks. The invoke role trusts `events.amazonaws.com`, with `aws:SourceArn` set to the rule ARNs.

Bucket policies (both buckets):

- Deny any non-TLS request (`aws:SecureTransport = false`).
- Deny data-plane actions (`s3:GetObject`/`PutObject`/`DeleteObject`) unless `aws:SourceVpce` is the gateway endpoint. Exemptions:
  - Uploader/admin principals named in a variable, since humans and upstream systems upload from outside.
  - On the output bucket in `authenticated` mode, `tile_grant_admin_principal_arns` for `grants/*` only, since admins run `scripts/grant` from outside the VPC.
  - On the output bucket only, `GetObject` requests whose `aws:SourceArn` is the CloudFront distribution (the OAC grant above). In `private` mode there's no distribution, and in-VPC readers are already covered by the `aws:SourceVpce` exemption.
  - The Deny's conditions are ANDed, so a request is denied only if it is from none of these.
- If the output bucket uses SSE-KMS, the CMK key policy must also allow `kms:Decrypt` for `cloudfront.amazonaws.com` with the same `aws:SourceArn` condition. SSE-S3 avoids this, and is the default here.
- Block Public Access on, ObjectOwnership `BucketOwnerEnforced`, default encryption on. The source bucket has versioning on (an audit trail of what was tiled). The output bucket stays private; all public reads go through CloudFront.

CloudFront (`public` and `authenticated` modes):

- HTTPS only (`redirect-to-https`, TLS 1.2+ policy), optional custom domain and ACM certificate.
- Only `GET`/`HEAD`/`OPTIONS` are allowed.
- Optional AWS WAF web ACL with a rate-based rule.
- Who can read is set by `tile_access` (§1.1). In `authenticated` mode, every behavior has the grant-check function on viewer request, and none is left unchecked.

The **S3 gateway endpoint policy** allows only the two bucket ARNs plus the AWS-managed ECR layer bucket (`arn:aws:s3:::prod-<region>-starport-layer-bucket/*`). The **interface endpoint policies** allow only the actions the execution role and decoder need. In `private` mode, the `execute-api` endpoint policy allows `execute-api:Invoke` only on the project's API.

Security groups: no ingress on either the task SG or the decoder SG. Egress is TCP 443 to the endpoint SG and to the S3 managed prefix list, nothing else. In `private` mode, the `execute-api` endpoint SG allows ingress 443 from `tile_reader_cidrs` only.

Policy verification (the emulator doesn't evaluate IAM, so it is done separately):

- Run IAM Access Analyzer `validate-policy` on every JSON policy (bucket, function-URL resource policy and endpoint policies included), then `check-no-new-access` against a committed baseline in CI.
- Run `checkov`/`trivy config` offline.
- Assert policy documents structurally with `terraform test` and mock providers (see §5).

---

## 3. Repository layout and deployment

### 3.1 Repository layout

```
tileserver/
├── README.md                   # how to configure, deploy, consume and extend (start here)
├── deploy, deploy.ps1          # the one command (§3.2): bash and PowerShell, same steps and flags
├── destroy, destroy.ps1        # tear-down (§3.2)
├── tiler/                      # container
│   ├── Dockerfile              # FROM ghcr.io/osgeo/gdal:ubuntu-small-<pinned, ≥ 3.8>; tippecanoe + tile-join built from a pinned
│   │                           #   felt/tippecanoe release in a build stage; non-root user; installs extensions/
│   ├── tiler/main.py           # MODE dispatch (tile | delete | explain | probe), ETag guard, run engine, upload, delete
│   ├── tiler/engines.py        # command builders: gdal (ogr2ogr → PMTiles) and tippecanoe (ogr2ogr → FlatGeobuf → tippecanoe)
│   ├── tiler/params.py         # TilingParams + container defaults; defaults → env vars → custom function; provenance, validation
│   ├── tiler/inspect.py        # SourceInfo: read-only GDAL inspection (layers, geometry types, counts, extent, SRS)
│   ├── tiler/policy.py         # custom-function interface + loader (module:function or entry point), timeout
│   ├── tiler/policies/         # built-ins: identity (the default), by_tags, by_feature_density, by_key_prefix
│   ├── tiler/keys.py           # source key → <name> mapping (shared with decoder config and tests)
│   ├── extensions/             # custom business-logic policies; installed into the image at build time
│   └── tests/                  # pytest unit tests + fixtures/ (tiny GPKG, GeoJSON, zipped SHP, FGB, KML)
├── decoder/                    # pinned Protomaps serverless PMTiles decoder (or thin fork); Dockerfile (Lambda base image, Node build inside it) + tests
├── infra/
│   ├── modules/
│   │   ├── images/             # 2 ECR repos (tiler, decoder: scan on push, immutable tags, lifecycle) + build & push (§3.2)
│   │   ├── network/            # VPC, private subnets, route tables, endpoints, SGs, endpoint policies
│   │   ├── buckets/            # source + output buckets, policies, CORS, EventBridge notification flag
│   │   ├── tiler/              # ECS cluster, task def, roles, log group
│   │   ├── events/             # rules, targets, input transformers, invoke role, DLQ, task-failure rule + log group, alarms
│   │   └── serving/            # decoder Lambda + per-mode front door (§1.1): CloudFront, OACs, cache/response-header policies,
│   │                           #   grant-check function + KeyValueStore, optional WAF | private REST API + execute-api endpoint
│   ├── envs/{emulator,dev,prod}/  # root modules; emulator/ pins provider + endpoints (see §5)
│   ├── deployer-policy.json    # least-privilege policy for whoever runs ./deploy (§2)
│   └── tests/*.tftest.hcl      # terraform test with mock_provider: policy & wiring assertions
├── gcp/                        # §7 port: same tiler image, separate Terraform
├── test/
│   ├── emulator/               # docker-compose + Dockerfile for AWS Emulator, env scripts (PowerShell + bash)
│   ├── integration/            # pytest + boto3 against emulator
│   ├── harness/                # event-capture → local tiler runner (see §5 L4)
│   └── clients/                # headless MapLibre (direct PMTiles) + Mapbox-style XYZ/TileJSON fetch checks
├── edge/                       # grant-check.js (CloudFront Function, cloudfront-js-2.0) + Node unit tests with a KeyValueStore shim (§1.1)
├── scripts/                    # retile (re-tile a prefix; dry-run + cost estimate first), name-of (key → <name>), smoke,
│                               #   grant (issue | list | show | update | revoke | prune | sync, §1.1)
├── cost/                       # infracost config, usage model, report generator
└── .github/workflows/ (or buildspec.yml)   # calls ./deploy --yes; no separate CI-only deploy path
```

### 3.2 One-command deployment

**Goal.** In an empty AWS account, a user sets credentials and the env vars they care about, runs one command, and gets a working pipeline: buckets, event wiring, both images in ECR, the tiler task, the decoder and CloudFront, with the URLs printed at the end. No step needs a value copied from a previous step's output.

**What the user sets:**

| Env var | Required | Notes |
|---|---|---|
| AWS credentials (`AWS_PROFILE`, or `AWS_ACCESS_KEY_ID`/`AWS_SECRET_ACCESS_KEY`/`AWS_SESSION_TOKEN`) | yes | The standard AWS SDK chain; SSO profiles work |
| `TF_VAR_region` | yes, unless `AWS_REGION`/`AWS_DEFAULT_REGION` or the profile sets one | The script copies the resolved region into `TF_VAR_region` |
| `TF_VAR_*` for any setting in §4.1 or the README infrastructure table | no | Everything has a default. Nothing else is required. |
| `TILESERVER_ENV` | no, default `dev` | Selects `infra/envs/<env>`; same as `--env` |
| `TILESERVER_STATE_BUCKET` | no | Overrides the derived state bucket name, for example to use an existing one |
| `TILESERVER_AUTO_APPROVE` | no, default `false` | Same as `--yes`; CI sets it |

Defaults chosen so that a first run works without further input:

- `uploader_principal_arns` unset → the **identity running deploy** (resolved from an assumed-role session to its role ARN with `aws_iam_session_context`), so the smoke test can upload.
- `cors_allowed_origins` unset → `["*"]`. Tiles are public by default (D7), so this exposes nothing new. Restrict it for production.
- The tiler and decoder image tags are computed (below), so the user never sets them.

**What `./deploy` does.** Each step is idempotent, so a re-run after a failure continues, and a re-run after a code or setting change is the update path.

1. **Preflight.** Checks Terraform ≥ 1.10, AWS CLI v2 and a running Docker daemon. Calls `sts get-caller-identity` to confirm the credentials work and to get the account ID. Validates `project_name` (lowercase, ≤ 20 chars, so derived bucket names stay ≤ 63). Exports `DOCKER_HOST` from the current Docker context, so the Terraform Docker provider finds Docker Desktop on Windows/macOS. Prints account, region, env and every `TF_VAR_*` that is set.
2. **State bucket.** Name: `<project>-tfstate-<account_id>-<region>`, unless `TILESERVER_STATE_BUCKET` is set. Created with the AWS CLI, not Terraform: a bucket can't hold the state of the config that creates it, and the CLI path needs no local state that could get lost.
   - `head-bucket --expected-bucket-owner <account_id>`. If the bucket exists in another account, stop with a clear error. If it is missing, `create-bucket`.
   - Every run then re-applies the settings: versioning on, default encryption (SSE-S3; SSE-KMS if `TF_VAR_state_kms_key_arn` is set), Block Public Access, `BucketOwnerEnforced`, and a TLS-only bucket policy. It also adds a lifecycle rule that expires noncurrent state versions after 90 days.
3. **Init.** `terraform -chdir=infra/envs/<env> init -reconfigure -backend-config=bucket=… -backend-config=key=<project>/<env>/terraform.tfstate -backend-config=region=… -backend-config=use_lockfile=true`. Several machines can share a deployment, because the lock file in S3 serializes them.
4. **Apply.** One `terraform apply`. It shows the plan and waits for confirmation, unless `--yes` is passed. The images are built and pushed **inside this apply** (below), so there's no separate push step and no second apply. In `authenticated` mode, the script then runs `scripts/grant sync`, so the KeyValueStore matches the grant records even when the store was just created.
5. **Smoke test** (on by default after the first deploy, `--no-smoke` to skip; `--smoke` forces it on later runs). `scripts/smoke` uploads a small fixture under `_smoke/` and waits for the archive. It then fetches the archive with a range request and the TileJSON plus one tile through the mode's read paths. Finally it deletes the fixture and waits for the archive to go. A failure prints the ECS task's stopped reason and the last log lines. Per mode:
   - `public`: unsigned requests through CloudFront must succeed.
   - `authenticated`: the script issues a temporary grant for the smoke tileset (client `_smoke`). Then:
     - A request without a grant must get 401.
     - The grant sent as `access_token`, as Basic auth and as Bearer must each get 200 on both paths.
     - After `scripts/grant revoke`, requests must get 403 within a timeout.
     - Finally the grant record is deleted.
   - `private`: the fetches run inside the VPC as a one-off Fargate task (`MODE=probe`, §4). The script also checks that the bucket URL is refused from outside.
6. **Summary.** Prints `tile_access`, `source_bucket`, `output_bucket`, `cdn_domain` (if any), example direct and TileJSON URLs for the mode, and an upload command. In `authenticated` mode it also prints the number of active grants and an example `scripts/grant issue` command; in `private` mode, the in-VPC hostnames.

**Images inside the apply (`modules/images`).** This removes the deadlock where the task definition needs an image, and the image needs the ECR repo Terraform creates:

- Terraform creates the two ECR repos first. The `kreuzwerker/docker` provider then builds each image (`docker_image` with `build {}`) and pushes it (`docker_registry_image`). It logs in to ECR with `aws_ecr_authorization_token`, so no `docker login` is needed.
- **Tag = content hash** of the build context: a `sha1` over `filesha1()` of every file in `tiler/` (including `extensions/`) or `decoder/`, minus `.dockerignore` entries. Unchanged code → same tag → nothing is rebuilt or pushed, and the plan is empty. Changed code → a new tag, which ECR's immutable tags accept, and a new task-definition revision or Lambda version. No git repository is needed.
- The task definition and the Lambda reference the pushed image **by digest** (`repo@sha256:…`), so what runs is exactly what was pushed.
- Images are built for one platform: `linux/amd64` by default, or `linux/arm64` if `TF_VAR_cpu_architecture=arm64` (Fargate and Lambda on Graviton are ~20% cheaper). On a machine of the other architecture Docker cross-builds with QEMU, which works but is slower. The decoder image is built **without provenance/SBOM attestations**, because Lambda rejects image indexes.
- **Prebuilt images.** If `TF_VAR_tiler_image` or `TF_VAR_decoder_image` holds a full image URI (for example a derived tiler image with a separate policy package, §4.2, or an image CI already pushed), that build is skipped and the URI is used as is. Docker is then only needed if the other image is still built locally.
- The decoder is built inside its Dockerfile (Node in a build stage), so Node.js is not a prerequisite.

**Tear-down.** `./destroy` runs `terraform destroy` with the same init.
- ECR repos use `force_delete = true`, so their images go with them.
- The source and output buckets are **not** emptied unless `--purge-data` is passed. Without it, destroy stops at the buckets and says so, rather than deleting user data.
- The state bucket is kept unless `--delete-state-bucket` is passed, after a successful destroy.

**Known first-run delays and limits**, printed by the script so a long first run doesn't look stuck:

- The first tiler image build pulls the GDAL base image, which takes a few minutes. Later builds use the layer cache.
- The CloudFront distribution takes about 5–15 minutes to deploy. Terraform waits for it.
- Brand-new AWS accounts sometimes need CloudFront enabled through support before a distribution can be created. Preflight can't detect this. The error is reported with that hint.

**The same command everywhere:**

- **CI** (P5) runs `./deploy --env <env> --yes` with OIDC credentials. The pipeline adds only scan gates and a manual approval between plan and apply (`./deploy --plan-only` writes `tfplan`; `./deploy --apply-plan tfplan` applies it).
- The **emulator** runs `./deploy --env emulator` (§5 L3). The script points the AWS CLI, the S3 backend and the provider at the emulator endpoint. The state bucket therefore lives in the emulator, and its lifetime matches the resources it describes. Image build/push is gated by `build_images`, which is off in the emulator unless P0 shows its ECR data plane accepts pushes. The L4 harness runs locally built images instead.

---

## 4. Tiler container: implementation detail

`MODE=tile` runs these steps:

1. ETag guard (`HeadObject`).
2. **Inspect** the source into a `SourceInfo`.
3. **Resolve** `TilingParams` (§4.1–4.2).
4. If the result says `skip`, delete any existing archive and marker for this key and exit 0.
5. Run the tiling engine chosen in the resolved parameters (`gdal` or `tippecanoe`, below).
6. Verify the archive.
7. ETag guard again.
8. Upload the archive and the marker.

`MODE=explain` runs steps 1–3 only. It prints the `SourceInfo`, the resolved parameters with the source of each value, and the exact engine command lines, and writes nothing. Use it to test configuration and policies (§4.2).

`MODE=probe` fetches a list of URLs given in `PROBE_URLS`, optionally with a `Range` header and an expected status, and exits non-zero on any mismatch. `./deploy` uses it for the smoke test in `private` mode, where only tasks inside the VPC can reach the tiles (§1.1). The task role gains no permissions for this: S3 reads go through the anonymous in-VPC grant, and the API through its endpoint.

**Tiling engines.** The image always contains both engines, so choosing one is a runtime setting (`TILE_ENGINE`, §4.1), not a different build. Both produce the same output contract: one PMTiles v3 archive with gzip-compressed MVT tiles, one MVT layer per source layer, and `vector_layers` metadata. The decoder, both read paths, access modes and IAM are therefore the same for either engine.

| | `gdal` (default) | `tippecanoe` |
|---|---|---|
| What it is | GDAL's PMTiles driver, in one `ogr2ogr` call | [felt/tippecanoe](https://github.com/felt/tippecanoe) (BSD-2-Clause), the maintained open-source fork of Mapbox's tippecanoe. It writes PMTiles directly since 2.17. The image pins a release ≥ 2.17. |
| When a tile is too dense | Features beyond `MAX_SIZE`/`MAX_FEATURES` are dropped from that tile | Detail is reduced first. With the default `--drop-densest-as-needed`, the densest features are then thinned evenly. Low zooms stay representative of the data. |
| Input | Any format in A5, read straight from S3 | GDAL first converts each layer to a local FlatGeobuf in EPSG:4326, which tippecanoe then reads. Every format in A5 is still accepted. |
| Extra local disk | Temporary MBTiles + archive | Also the FlatGeobuf copies and tippecanoe's temporary files (`-t /work/tmp`), often several times the source size. Size `ephemeral_storage` for this (§1, Large inputs). |

Core invocation for `gdal` (values come from the resolved `TilingParams`):

```bash
ogr2ogr -f PMTiles /work/out.pmtiles "/vsis3/${SRC_BUCKET}/${SRC_KEY}"   # or /vsizip//vsis3/... for .zip
  -dsco MINZOOM=${min_zoom} -dsco MAXZOOM=${max_zoom} \
  -dsco NAME="${LAYER_NAME}" -dsco MAX_SIZE=500000 -dsco MAX_FEATURES=200000 \
  [-dsco SIMPLIFICATION=${simplification}] [-dsco SIMPLIFICATION_MAX_ZOOM=${simplification_max_zoom}] \
  [-dsco CONF=/work/conf.json] \
  --config GDAL_NUM_THREADS ALL_CPUS --config GDAL_DISABLE_READDIR_ON_OPEN EMPTY_DIR \
  --config CPL_TMPDIR /work/tmp
```

Core invocation for `tippecanoe`:

```bash
# 1. One FlatGeobuf per source layer, reprojected to WGS84 (tippecanoe's expected input)
ogr2ogr -f FlatGeobuf /work/in/${LAYER}.fgb "/vsis3/${SRC_BUCKET}/${SRC_KEY}" "${LAYER}" \
  -t_srs EPSG:4326 -lco SPATIAL_INDEX=NO --config CPL_TMPDIR /work/tmp
# 2. Tile all layers into one archive
tippecanoe -o /work/out.pmtiles --force -t /work/tmp \
  -Z ${min_zoom} -z ${max_zoom} \
  -L "${LAYER_1}:/work/in/${LAYER_1}.fgb" -L "${LAYER_2}:/work/in/${LAYER_2}.fgb" … \
  [--no-line-simplification]            # when simplify = false
  [-S ${simplification}]                # when simplify = true
  [--simplify-only-low-zooms]           # when simplification_max_zoom = 0
  [-j '<per-layer zoom filter>']        # when layers have their own zoom range (below)
  ${tippecanoe_args}                    # default: --drop-densest-as-needed
```

How the shared settings map to tippecanoe:

- **Zooms.** `min_zoom` and `max_zoom` become `-Z`/`-z`. The 0–22 limit applies to both engines, so archives stay readable by the same clients and decoder.
- **Simplification.** tippecanoe simplifies by default, so `simplify = false` (the container default) adds `--no-line-simplification`. With `simplify = true`, `simplification` becomes `-S`. Both engines measure tolerance roughly in tile-coordinate units; P0 confirms this on fixtures. `simplification_max_zoom = 0` becomes `--simplify-only-low-zooms`. tippecanoe has no equivalent for other values, so any other value is rejected for this engine.
- **Per-layer zooms.** These come from the custom function. They become a `-j` feature filter that compares `$zoom` with each layer's range. If P0 shows that the pinned release can't filter on `$zoom`, the fallback is one tippecanoe run per zoom range, merged with `tile-join`.
- **Extra options.** `tippecanoe_args` passes other tippecanoe flags through, for example `--coalesce-densest-as-needed`, `--detect-shared-borders` or `-y`/`-x` to keep or drop attributes. The tiler sets some flags itself and rejects them in `tippecanoe_args`:
  - input, output and zoom flags: `-o`, `-e`, `-f`, `-L`, `-l`, `-n`, `-t`, `-z`, `-Z`;
  - flags that read files, such as `-J`;
  - flags that break the output contract, such as `--no-tile-compression` and `--extend-zooms-if-still-dropping`.

### 4.1 Tiling configuration: container defaults and env vars

- **Container defaults.** The container defines a default for every setting, in one place (`params.py`).
- **Env vars.** If an env var is set, it replaces that default. Unset env vars leave the default in place.
- **Project creation.** You set the env vars by setting the matching Terraform variables, normally as `TF_VAR_*` env vars before the first `terraform apply`.
  - These Terraform variables default to `null`. Terraform adds an env var to the task definition only for variables that are set, so the container stays the **single source of defaults**.
  - A local `docker run` takes the same env var names.
- **Validation.** Terraform `validation` blocks reject bad values at plan time. Examples:
  - `min > max`, a zoom outside 0–22, or a negative simplification factor;
  - an unknown engine;
  - a flag in `tile_tippecanoe_args` that the tiler sets itself;
  - `tile_simplification_max_zoom` other than `0` when `tile_engine = tippecanoe`.

  The container repeats the same checks at startup.

| Terraform variable → container env | Container default | Meaning |
|---|---|---|
| `tile_engine` → `TILE_ENGINE` | `gdal` | Tiling engine: `gdal` (`ogr2ogr` PMTiles driver) or `tippecanoe` (§4). The choice of default is Decision D8. |
| `tile_tippecanoe_args` → `TILE_TIPPECANOE_ARGS` | `--drop-densest-as-needed` | Extra tippecanoe flags, used only when the engine is `tippecanoe`. Setting it replaces the whole default, so keep `--drop-densest-as-needed` (or another dropping/coalescing flag) unless tiles that are too big should fail the task. |
| `tile_min_zoom` → `TILE_MIN_ZOOM` | `0` | Lowest zoom generated |
| `tile_max_zoom` → `TILE_MAX_ZOOM` | `22` | Highest zoom generated (D1) |
| `tile_simplify` → `TILE_SIMPLIFY` | `false` | Turns on geometry simplification for lines and polygons |
| `tile_simplification` → `TILE_SIMPLIFICATION` | `1.0` | GDAL `SIMPLIFICATION` factor, in tile-coordinate units after quantization. Used only when simplification is on. |
| `tile_simplification_max_zoom` → `TILE_SIMPLIFICATION_MAX_ZOOM` | unset | GDAL `SIMPLIFICATION_MAX_ZOOM`: the factor at the highest zoom only. `0` keeps full detail at max zoom, which suits clients that scale tiles beyond it. |
| `tiler_policy` → `TILER_POLICY` | unset = built-in `identity` (no changes) | The custom function (§4.2) |
| `tiler_policy_config` → `TILER_POLICY_CONFIG` | `{}` | JSON handed to the custom function, so business thresholds can change without rebuilding the image |
| `tiler_policy_on_error` → `TILER_POLICY_ON_ERROR` | `fail` | `fail`: the task exits non-zero, and the task-failure alarm fires (§1). The file is not retried. `defaults`: log the error and tile with the values from defaults and env vars. |
| `tiler_policy_timeout_seconds` → `TILER_POLICY_TIMEOUT_SECONDS` | `60` | Time limit for the custom function |
| `tiler_policy_read_arns` (infra only) | `[]` | Extra S3 objects the custom function may read (§2) |
| `retile_on_tag_change` (infra only) | `false` | Adds EventBridge Rule 3 (§1) |

**Per-file settings.** The pipeline has no built-in per-file layer. Anything that differs per file is decided by the custom function, which receives the file's key, tags and contents. The built-in `by_tags` function implements the common case: it reads `tiler-engine`, `tiler-min-zoom`, `tiler-max-zoom`, `tiler-simplify`, `tiler-simplification`, `tiler-simplification-max-zoom` and `tiler-skip` from object tags set in the upload request. It is turned on with `TILER_POLICY=by_tags`. It deliberately doesn't read tippecanoe flags from tags, so uploaders can't pass command-line options; only the deployer (env var) or the custom function can set `tippecanoe_args`.

**Changing settings after creation.** `terraform apply` registers a new task-definition revision, which applies only to files tiled from then on. Existing archives are not rebuilt automatically. `scripts/retile` re-tiles a prefix by copying each source object onto itself with the same metadata, which fires `Object Created`. It runs in dry-run mode first and reports the number of files and the estimated cost from §6.

### 4.2 Custom tiling function (extension point)

The custom function (called a "policy" in code) is a plain Python function. It runs **after** container defaults and env vars are resolved, and **before** tiling. It receives the resolved values and can return them unchanged or overwrite any or all of them. When `TILER_POLICY` is unset, the built-in `identity` function runs, so the env var values are used as they are.

```python
# tiler/policy.py (interface, simplified)
@dataclass(frozen=True)
class LayerInfo:
    name: str; geometry_type: str; feature_count: int | None
    extent_3857: tuple[float, float, float, float] | None; srs: str | None; fields: list[str]

@dataclass(frozen=True)
class SourceInfo:
    bucket: str; key: str; etag: str; version_id: str | None
    size_bytes: int; driver: str; tags: dict[str, str]; layers: list[LayerInfo]
    def open(self) -> "gdal.Dataset": ...   # lazy, read-only handle for deeper inspection (e.g. sampling)

@dataclass(frozen=True)
class TilingParams:
    engine: Literal["gdal", "tippecanoe"]
    tippecanoe_args: tuple[str, ...]        # used only when engine == "tippecanoe"
    min_zoom: int; max_zoom: int
    simplify: bool; simplification: float; simplification_max_zoom: float | None
    layers: dict[str, LayerParams]          # per-layer min/max zoom: GDAL CONF, or a tippecanoe -j filter
    skip: bool = False; reason: str | None = None
    def replace(self, **changes) -> "TilingParams": ...

Policy = Callable[[SourceInfo, TilingParams, dict], TilingParams]   # (source, proposed, TILER_POLICY_CONFIG)
```

- **Loading.** `TILER_POLICY` names exactly one function, in one of two forms:
  - `module:function`, such as `acme_policies:decide` from `tiler/extensions/`.
  - The name of a Python entry point in the `tiler.policies` group, for functions shipped as a separate package.

  To combine several rules, call them from that one function. The built-ins can be imported and reused, for example `by_tags` followed by your own logic.
- **Packaging.** Either add a module under `tiler/extensions/`, which the Dockerfile installs into the image (the next `./deploy` sees the content hash change and rebuilds and pushes it, §3.2), or build a derived image (`FROM <ecr>/tiler:<tag>` + `pip install your-policies`), push it, and set `TF_VAR_tiler_image` to its URI. No tiler code changes are needed either way.
- **Validation (no clamping).** The function has the final say on values. The tiler only rejects results that can't be tiled:
  - the return value is not a `TilingParams`;
  - zooms are outside the 0–22 range, or `min_zoom > max_zoom`;
  - a factor is negative;
  - a layer name is unknown;
  - the engine is unknown, or a setting has no equivalent in the chosen engine (§4), or `tippecanoe_args` contains a flag the tiler sets itself.

  Each of these counts as a function error and is handled by `TILER_POLICY_ON_ERROR`. Any cost limit, such as a maximum zoom for certain uploaders, belongs in the function.
- **Runtime limits.** The function runs inside the task's private network: it can read S3 objects listed in `tiler_policy_read_arns` and nothing on the internet. It must finish within `TILER_POLICY_TIMEOUT_SECONDS`.
- **Provenance.** `params.py` records where each final value came from: `default`, `env`, or `policy:<name>` when the function changed it. The record goes to the JSON log and to `meta/<name>.json`.
- **Skipping.** The function can return `skip=True` with a reason. The task then removes any existing archive for that key, so the output always matches the latest decision.
- **Built-ins** in `tiler/policies/`, usable directly or as building blocks:
  - `identity`: the default; returns the values unchanged.
  - `by_tags`: per-file overrides from object tags (§4.1).
  - `by_feature_density`: lowers `max_zoom` for sparse files, using feature count per km² of extent. With `TILER_POLICY_CONFIG` it can also switch dense files to `tippecanoe`.
  - `by_key_prefix`: maps key prefixes to settings, taken from `TILER_POLICY_CONFIG`.

### 4.3 Other details

- **Driver.** GDAL ≥ 3.8 PMTiles driver. It writes PMTiles v3 with gzip-compressed MVT tiles and clustered, compressed directories, which is the layout range readers expect. tippecanoe (≥ 2.17) writes the same layout, with tiles gzip-compressed by default. With either engine, the task runs `pmtiles verify` (or reads the archive back with GDAL) before upload, checks that the header says `tile_compression = gzip`, and records the tile count from the header.
- **Layers.** Multi-layer sources map each layer to an MVT layer, with either engine. Per-layer min/max zoom set by the custom function is rendered to `-dsco CONF=` for `gdal`, and to a `-j` filter for `tippecanoe` (§4).
- **Reprojection.** The GDAL driver reprojects to EPSG:3857 automatically. For `tippecanoe`, the `ogr2ogr` step reprojects to EPSG:4326 first. Either way, the task fails clearly when a source has no SRS, unless the `SRC_SRS` tag is set.
- **Versions in the marker.** `meta/<name>.json` records the engine and the GDAL and tippecanoe versions that built the archive, alongside the resolved parameters.
- **Upload.** `boto3` `upload_file` with a `TransferConfig` (part size ≥ 64 MiB, ~16 concurrent parts) puts `pmtiles/<name>.pmtiles` with `Content-Type: application/vnd.pmtiles` and `Cache-Control: public, max-age=${PMTILES_TTL}`, then writes `meta/<name>.json`. A failed multipart upload is aborted; a bucket lifecycle rule also aborts incomplete uploads after 1 day.
- **Exit codes.** 0 = done or superseded; non-zero = failure, which ends up in the logs and the task-failure alarm (§1), and is not retried. Structured JSON logs record file size, feature count, tile count, archive bytes, and phase timings. **These metrics also drive the cost model in §6.**
- **Emulator compatibility.** Endpoint configuration comes only from env vars (`AWS_ENDPOINT_URL`, `AWS_S3_ENDPOINT`, `AWS_HTTPS`, `AWS_VIRTUAL_HOSTING=FALSE`, `CURL_CA_BUNDLE`/`AWS_CA_BUNDLE`). The same image therefore runs against the emulator and against real AWS with no code changes. The decoder takes its bucket and endpoint the same way.

---

## 5. Testing with AWS Emulator

**What the emulator is.** AWS Emulator is a local, in-memory emulator of the AWS APIs. It serves HTTPS on `127.0.0.1:9297`, uses account `000000000000`, and generates credentials and a CA under `~/.aws/emulator/9297/`. It covers all services with published API models, has no service fee, and has a fidelity score per service. On **Windows**, you build the Docker image from AWS's Dockerfile (no image is published).

**Known limits that shape this test plan:**

- **IAM is not evaluated.** The emulator never denies a request signed with its own key.
- Fidelity is highest for **control-plane** APIs. **Data-plane and IaC fidelity vary by service.** ECS scored about 63% in one mid-November run, and a write-up found that ECS resources report as created without a working backend. Assume the same for CloudFront (no edge serving) and for Lambda function URLs until the fidelity page says otherwise.
- An early Terraform report found two problems:
  - With **AWS provider 6.x, S3 bucket creation hangs** (an S3 Control tagging call). Workaround: pin `~> 5.100` for the emulator env.
  - A **security-group default-egress revoke fails**.
- Everything is lost on restart, and only one region per emulator process is supported.

Re-check all of these against the current release's fidelity scores before relying on them. The emulator ships many times a day.

**Test layers:**

| Layer | What runs | Proves | Where |
|---|---|---|---|
| **L1 Unit** | `pytest` on `tiler/`: key → `<name>` mapping (determinism, single path segment, no collisions on a fuzzed key set that includes adversarial keys, only `a–z0–9-` characters), ETag guard, **every fixture tiled with both engines** (`gdal` and `tippecanoe`), `pmtiles verify`, gzip tile compression in the header, tile-count and layer snapshot per fixture and engine. **Engine mapping:** the tippecanoe command line for each combination of zooms, simplification and per-layer zooms; `tippecanoe_args` passed through, with tiler-owned and file-reading flags rejected; `simplification_max_zoom` other than `0` rejected for `tippecanoe`; a dense fixture keeps features at z0 with `tippecanoe` where `gdal` drops them at its size limit. **Parameter resolution:**<br>• container defaults with no env vars set; each env var overriding only its own default;<br>• the custom function overwriting none, some or all values, and default `identity` leaving env values unchanged;<br>• simplification on/off produces fewer vertices at low zoom, and the same at max zoom when `SIMPLIFICATION_MAX_ZOOM=0`;<br>• function loading by `module:function` and entry point;<br>• the timeout, `ON_ERROR=fail\|defaults`, invalid return values, `skip`;<br>• each built-in function;<br>• `MODE=explain` output and provenance.<br>**Decoder unit tests:** z/x/y and TileJSON responses for a fixture archive, 404 outside zoom/extent, ETag change triggers header re-read, `access_token` copied into TileJSON tile URLs only when present.<br>**Grant check (`edge/`, Node with a KeyValueStore shim):**<br>• each way of sending a grant (Bearer, Basic, `access_token`) is accepted;<br>• `OPTIONS` passes without a grant;<br>• 401 when no credential is sent, with the `Basic` challenge only when there is no `Origin` header;<br>• 403 for unknown, expired or revoked grants, a wrong tileset, a wrong IP, a Basic user name that doesn't match the client, and unrecognized paths;<br>• malformed `Authorization` headers;<br>• the code uses only what the `cloudfront-js-2.0` runtime provides.<br>**`scripts/grant`:** issue/update/revoke/prune/sync against a stubbed store and bucket; tokens are never written anywhere; `sync` reproduces the store from the records | Tiling correctness per format; archive validity; decoder correctness | Laptop, CI |
| **L2 Static IaC** | `terraform validate`, `tflint`, `checkov`; `terraform test` with **`mock_provider "aws"`** asserting: no public IPs, no IGW/NAT, every policy's actions ⊆ allow-list, every resource ARN scoped (no `*` except `ecr:GetAuthorizationToken`), PassRole condition present, OAC grants limited to `pmtiles/*` with the distribution `SourceArn`, function URL auth = `AWS_IAM`, CloudFront viewer protocol = HTTPS only, only GET/HEAD/OPTIONS allowed; every set `tile_*`/`tiler_*` variable reaches the task definition env unchanged, unset ones are absent (so container defaults apply), and invalid values fail `validation`; the task definition and Lambda reference images by digest; the image tag changes when, and only when, a build-context file changes; `infra/deployer-policy.json` covers every resource type in the plan. **Access modes, one `run` block per `tile_access` value:**<br>• `public`: no grant-check function, KeyValueStore or trusted key groups.<br>• `authenticated`:<br>&nbsp;&nbsp;– *every* behavior has the grant-check function on viewer request, and there are no trusted key groups;<br>&nbsp;&nbsp;– tile and archive cache policies exclude query strings, cookies and `Authorization`, while only the `/tiles/*.json` behavior keys on and forwards `access_token`;<br>&nbsp;&nbsp;– no origin request policy forwards the viewer's `Authorization`;<br>&nbsp;&nbsp;– no Terraform resource manages KeyValueStore entries;<br>&nbsp;&nbsp;– only `tile_grant_admin_principal_arns` can write the store or read `grants/*`.<br>• `private`: no CloudFront distribution, OAC, WAF or function URL; the API endpoint type is `PRIVATE` with an `aws:SourceVpce` resource policy; the only `Principal: *` bucket grant is `pmtiles/*` with an `aws:SourceVpce` condition; Block Public Access stays on.<br>• Mode-specific variables set in the wrong mode fail.<br>**Deploy script:** `shellcheck` and PSScriptAnalyzer; bash and PowerShell versions given the same env produce the same backend config and `TF_VAR_*` set | Least-privilege, network and edge posture; configuration wiring; deploy script parity | Offline, CI |
| **L3 Emulator apply** | `infra/envs/emulator`: provider `endpoints {}` → `https://host.docker.internal:9297` (or localhost), `skip_credentials_validation`, `skip_requesting_account_id`, `s3_use_path_style`, emulator CA via `custom_ca_bundle`. Run **`./deploy --env emulator --yes --no-smoke`** from an empty emulator, so the state-bucket creation, backend init and apply are tested as users run them. Then pytest/boto3 asserts resources via Describe/Get APIs. Then run `./deploy` a **second time and assert an empty plan** (idempotency), then `./destroy --purge-data`. The `serving` module is behind `enable_serving`; it is applied in the emulator only if CloudFront/Lambda URL control-plane fidelity allows, and otherwise covered by L2 + L5 | Terraform applies cleanly; resource wiring (rule → target → task def → roles; distribution → origins → OAC) is consistent | Emulator |
| **L4 Event flow + consumption** | (a) `events test-event-pattern` with real S3 sample events (positive/negative suffixes, deletes, delete markers), and with sample `ECS Task State Change` events for the task-failure rule (exit code 0 doesn't match; non-zero exit, out of memory and `TaskFailedToStart` match). (b) In the emulator env only, an **extra SQS target** on both rules captures the transformed input. (c) The `test/harness` runner reads that message and runs the **real tiler container** with the same overrides via `docker run`, pointed at emulator S3. (d) Assertions: archive and marker exist with the right headers; modify → archive replaced, old tiles gone, ETag changed; delete → both keys gone; out-of-order delete is ignored. (e) **Both read paths against emulator S3:** the PMTiles JS client and `pmtiles show` read the archive directly with range GETs; the decoder runs locally (container or Node) and serves z/x/y + TileJSON, and `test/clients` fetches them like a Mapbox source; byte-compare a sample of tiles across the two paths. This runs once per engine, on archives built by each. (f) An **edge shim** runs `edge/grant-check.js` with a local KeyValueStore in front of the local decoder and emulator S3. `test/clients` then reads through it in every way a grant can be sent: MapLibre GL JS with `access_token`, and GDAL `ogrinfo` on `/vsicurl/` with Basic and with Bearer. A grant revoked in the shim's store is refused on the next request. `MODE=probe` passes and fails as expected against emulator S3 | End-to-end behavior and both consumption paths, without relying on the emulator executing Fargate, Lambda or CloudFront | Emulator + Docker |
| **L5 Real-AWS smoke** | **From an empty sandbox account, `./deploy --env dev --yes` only** (state bucket, image builds/pushes, apply and the built-in smoke test, with no manual step). Then: upload fixtures, wait, assert archive; fetch via CloudFront both ways (direct range read from a headless MapLibre page, and z/x/y + TileJSON); confirm the function URL and the bucket reject direct, non-CloudFront requests; replace a file and confirm both paths serve the new data within the TTLs; delete, assert gone; change one tiler file and re-run `./deploy`: exactly one image push and one new task-definition revision; `./destroy --purge-data --delete-state-bucket` leaves nothing behind. **Per mode:**<br>• `authenticated`:<br>&nbsp;&nbsp;– requests without a grant get 401;<br>&nbsp;&nbsp;– requests with an expired, revoked or altered token, a grant for another `<name>`, or the wrong IP get 403 on both paths;<br>&nbsp;&nbsp;– valid grants get 200, sent as `access_token`, Basic and Bearer;<br>&nbsp;&nbsp;– revocation takes effect within a measured delay;<br>&nbsp;&nbsp;– QGIS (XYZ connection with a Basic auth config) and GDAL (`/vsicurl/` PMTiles) read a tileset;<br>&nbsp;&nbsp;– a browser MapLibre page works with both `access_token` and a `transformRequest` Bearer header, the latter through a CORS preflight;<br>&nbsp;&nbsp;– switching to `public` and back keeps every grant after the re-sync.<br>• `private`: the bucket URL and the API hostname are refused from outside AWS and from an unlisted VPC; a probe task in the VPC succeeds; a listed peer VPC succeeds.<br>• Switching `public` → `authenticated` → `private` → `public` with `./deploy` converges each time, and the archives survive.<br>Then: Access Analyzer unused-access findings after a soak period | IAM, VPC endpoints, OAC, Fargate pulls and Lambda S3 reads with no internet: the things the emulator can't prove | Short-lived sandbox; nightly or pre-release only |

Emulator gaps handled explicitly:

- **SG egress revoke.** If it still fails, gate the default-egress management behind a variable (`manage_default_sg_egress`, on in real envs, off in the emulator) and cover SG rules in L2 and L5.
- **ECS RunTask not executing containers.** L4(b)/(c) replaces that one hop. If a later release does run containers, add an L4(f) that asserts directly on emulator-run tasks.
- **CloudFront/Lambda URL not serving.** L4(e) runs the decoder outside the emulator against emulator S3; the edge itself is proven in L5.

Before L3 is first built, run the emulator's own project check (the `aws-emulator` agent skill / `check-project`) to get the list of unimplemented operations for our exact call set (now including CloudFront, Lambda and function URLs). Then decide per gap: work around it, mock it, or push it to L5.

---

## 6. Cost assessment

**Finding: AWS Emulator has no cost-estimation, billing or usage-metering feature.** The docs and early reviews mention only "no additional service fee". The emulator still helps indirectly: a run on it is a free, deterministic measurement of **request counts and archive sizes**. The plan uses it that way:

1. **Fixed costs.** Run `infracost breakdown` on the Terraform plan, which works for both the AWS and GCP stacks. The main fixed cost is the **interface endpoints**: 3 endpoints (ecr.api, ecr.dkr, logs) × 2 AZs × ~$0.01/h ≈ **$44/month**, plus $0.01/GB processed. The S3 gateway endpoint is free. A single-AZ dev environment halves this. CloudFront, the decoder Lambda and an optional WAF have no meaningful fixed cost apart from WAF's monthly ACL/rule fees. By `tile_access`:
   - `authenticated` has no fixed cost of its own. It adds a per-request charge instead: the grant-check function costs $0.10 per million requests, cache hits included (roughly 10% on top of CloudFront's HTTPS request price), plus a KeyValueStore read per request. The serving model takes this into account (item 3).
   - `private` adds the `execute-api` endpoint (about $7.30 per AZ per month), plus about $7.30 per AZ per month for the optional S3 interface endpoint. It drops CloudFront.
2. **Production costs, measured.** The L4 harness records, per fixture, zoom range and engine: task wall time, peak memory, ephemeral disk used, archive bytes and S3 request counts (counted at the boto3 layer). Writes are now **about 1 object per source file** (plus multipart parts and the marker) instead of one PUT per tile, so a z22 re-tile no longer costs tens of dollars in PUTs. Fargate compute and ephemeral storage become the main per-file cost.
3. **Serving costs, modeled.** These scale with **map views**, not with tiles produced:
   - **Direct path:** CloudFront requests and data transfer, plus S3 range GETs on cache misses only.
   - **Decoded path:** the same, plus Lambda invocations and duration on cache misses only.
   - **`private` mode:** there's no CDN cache, so the decoded path costs API Gateway requests (≈$3.50/M) plus a Lambda invocation **per tile request**, and the direct path costs S3 range GETs per request. Interface endpoint data processing is $0.01/GB.
   - The model takes tile requests/month, cache-hit ratio, the direct/decoded split and `tile_access` as inputs.
4. **Outputs.** `cost/model.py` extrapolates to expected monthly volumes (files/month × size distribution × zoom range; views/month) and writes an **`infracost-usage.yml`** and a Markdown report.
5. **Prices.** Prices come from the **AWS Price List API** (`pricing:GetProducts`). Some emulators implement this API, but its data won't be real, so the model always reads prices from real AWS (or uses cached values). Record the date and region with every report.
6. **What the model will show.** The report gives the cost per file for z0–14, z0–16 and z0–22 with each engine, which is the data needed for Decisions D1 and D8. Expect tippecanoe to need more disk and possibly more time per file for the FlatGeobuf conversion, but to produce smaller archives where it thins dense data. At high zoom the cost is now dominated by **task duration and ephemeral storage** (archive build time and size), not request count.

---

## 7. Google Cloud port (best effort)

| AWS | GCP equivalent |
|---|---|
| S3 source/output buckets | Cloud Storage buckets (uniform bucket-level access, public access prevention enforced) |
| S3 → EventBridge rules | **Eventarc** triggers on `google.cloud.storage.object.v1.finalized` and `.deleted` |
| EventBridge → ECS RunTask with overrides | Eventarc → **Workflows** → `googleapis.run.v2.projects.locations.jobs.run` with per-execution **overrides** (env vars). Eventarc can't start a Cloud Run *job* directly. |
| ECS Fargate task + ECR | **Cloud Run Jobs** + **Artifact Registry**, same tiler image (GDAL reads `/vsigs/`; boto3 calls are behind a small storage interface with S3 and GCS backends) |
| CloudFront `/pmtiles/*` → S3 (OAC) | External HTTPS load balancer + **Cloud CDN** with a **backend bucket** for the output bucket's `pmtiles/` objects. A private bucket needs Cloud CDN private-origin authentication, or a public-read IAM grant scoped by managed folder. GCS serves range requests natively. |
| CloudFront `/tiles/*` → decoder Lambda | Same load balancer, URL map path `/tiles/*` → serverless NEG → **Cloud Run service** running the Protomaps decoder (Google Cloud implementation), ingress `internal-and-cloud-load-balancing`, Direct VPC egress |
| Private VPC + endpoints | Custom VPC with Cloud Run **Direct VPC egress** (`egress = ALL_TRAFFIC`), subnet **Private Google Access**, no Cloud NAT. Optional **VPC Service Controls** perimeter around Storage/Run/Artifact Registry (needs an org) |
| IAM roles | Dedicated service accounts. Job SA: `storage.objectViewer` on the source bucket and a custom role on the output bucket (`storage.objects.create/delete/get`). Decoder SA: `storage.objectViewer` on the output bucket. Workflows SA: a custom role with `run.jobs.runWithOverrides` on that job only. Eventarc SA: `workflows.invoker` + `eventarc.eventReceiver`. The GCS service agent needs `pubsub.publisher`. |
| DLQ + alarm | Pub/Sub dead-letter topic on the Eventarc subscription; Cloud Monitoring alert |
| S3 state backend | `backend "gcs"`, which has built-in locking |
| `tile_access = authenticated` (admin-issued grants) | **Gap: no direct equivalent.** Cloud CDN has no edge function that can look up a grant before the cache, and checking in the decoder would let cache hits through unchecked. Two candidates for P7:<br>• Service Extensions plugins on the load balancer, if they can run before Cloud CDN and read a key-value store;<br>• falling back to Cloud CDN signed URLs, which means no Basic/Bearer and no per-grant revocation.<br>Until one is chosen, the port documents `authenticated` as unsupported on GCP. |
| `tile_access = private` (VPC only) | No external load balancer. An **internal Application Load Balancer** with a serverless NEG for the decoder, and GCS reads through Private Google Access, restricted to the VPC by a VPC Service Controls perimeter (needs an org). Without VPC-SC, `private` on GCP is IAM-only, and the port documents this gap. |

GCP-specific details:

- On a non-versioned bucket, **an overwrite fires `object.v1.deleted` for the old generation.** The delete-mode existence check (§1) is required here, not optional.
- Use object `generation` instead of ETag in the guard and in the readers' cache key.

Testing: GCP has no equivalent of the full AWS Emulator.

- L1/L2 are reused, with `terraform test` using `mock_provider "google"`.
- The tiler and the decoder run against **fake-gcs-server**. Check its range-request support during P6.
- Event routing is validated by publishing sample CloudEvents to the **Pub/Sub emulator**.
- A real-project smoke test (L5) is required for IAM, VPC-SC and Cloud CDN.
- Costs come from Infracost (GCP is supported) plus the same measured-usage model with GCS Class A/B operation, Cloud CDN and Cloud Run prices.

---

## 8. Delivery phases

| Phase | Output | Exit criteria |
|---|---|---|
| **P0 Spike** (2–3 d) | Emulator running in Docker on Windows; GDAL PMTiles run on every fixture format; archive opened in MapLibre (direct) and through a local decoder (XYZ); confirm the PMTiles driver honors `SIMPLIFICATION`/`SIMPLIFICATION_MAX_ZOOM`/`CONF` in the pinned GDAL; build the pinned felt/tippecanoe release in the image and confirm: FlatGeobuf input, PMTiles output with gzip tiles that both read paths serve, `$zoom` in `-j` filters (else the `tile-join` fallback), and how `-S` compares with GDAL's `SIMPLIFICATION`; emulator `check-project` gap report | Gap list documented; zoom/tile-count/archive-size/build-time numbers for D1 and D8, with and without simplification, for both engines |
| **P1 Tiler** | Container with both engines, parameter resolution (defaults → env → function), custom-function hook + built-ins, `MODE=explain`, L1 tests, local run against emulator S3; README configuration and extension sections kept in sync | All formats tiled to valid PMTiles with each engine; modify/delete/out-of-order cases pass; a sample policy in `extensions/` changes zoom and simplification without tiler code changes |
| **P2 Infra + deploy** | `deploy`/`destroy` scripts (bash + PowerShell, §3.2) + modules (images, network, buckets, tiler, events) + `envs/emulator` + `envs/dev`; L2 + L3 | `terraform test` green; `./deploy --env emulator` from an empty emulator succeeds, the second run has an empty plan, destroy is clean |
| **P3 Event flow** | Rules, transformer, DLQ, L4 harness (a)–(d) | L4 event suite green on the emulator |
| **P4 Serving** | `serving` module with all three `tile_access` modes (CloudFront, OACs, decoder Lambda + URL, CORS, cache policies; grant-check function, KeyValueStore, `edge/` tests, `scripts/grant`; private API + `execute-api` endpoint), `MODE=probe`, decoder build, L4(e)/(f) client tests through the edge shim | Both read paths return byte-identical tiles locally; L2 serving assertions green for every mode; GDAL and MapLibre GL JS read through the edge shim with each way of sending a grant; the §1.1 P0 client checks are answered and the client table is updated |
| **P5 Real AWS** | Sandbox deploy, L5 smoke, Access Analyzer validation, CI pipeline around the same script (`./deploy --plan-only` → image scan gate → manual approval → `./deploy --apply-plan`) | **A fresh account goes from credentials + env vars to a working pipeline with one `./deploy`**, on Windows (PowerShell) and Linux/macOS (bash); smoke test passes with no internet route in the VPC; direct and decoded paths work from a browser; direct bucket/URL access is denied; no Access Analyzer findings |
| **P6 Cost** | Infracost + measured production and serving usage report | Report reviewed; D1 decided |
| **P7 GCP** | `gcp/` Terraform, storage abstraction, fake-gcs tests, smoke test in a GCP project | Parity checklist passes, including both read paths |

---

## 9. Open decisions

- **D1 Max zoom.** Is z0–22 really "all", or z0–14/16 with client overzoom? The second is usually visually identical and orders of magnitude cheaper to build and store. Decide after the P6 report. This sets the **container default** for `TILE_MAX_ZOOM`. Deployments can still choose differently through env vars (§4.1), and the custom function per file (§4.2).
- **D2 Output format. Decided: one PMTiles archive per source**, readable directly by PMTiles clients and as XYZ/TileJSON through the decoder (A6, §1). Revisit only if a consumer needs loose objects in the bucket itself, for example a bulk copy into another system. In that case, add an optional `EXPORT_XYZ` mode to the tiler.
- **D3 Buffering.** Direct EventBridge → RunTask, or EventBridge → SQS → a small dispatcher with concurrency control? The second matters if bulk uploads of thousands of files are expected.
- **D4 Serving. Decided: CloudFront with two paths** (§1). Still open: custom domain/certificate, allowed CORS origins, and the PMTiles client versions to support.
- **D5 Terraform runner. Decided: Terraform runs locally on the user's machine** (A2), through `./deploy` (§3.2). State is in the S3 state bucket. There is no in-VPC CodeBuild runner.
- **D6 Update visibility.** Is "new data visible within the cache TTL (default 5 min direct, 1 day decoded)" acceptable? If not, two options:
  - (a) A small invalidation step: an output-bucket EventBridge rule → Lambda with `cloudfront:CreateInvalidation` scoped to the distribution. That Lambda needs a route to the global CloudFront API, which is not available through a VPC endpoint, so it runs outside the VPC (an exception to A3).
  - (b) Content-addressed archive keys plus a stable TileJSON/redirect, at the cost of a less stable direct URL.
- **D7 Access control. Decided: the `tile_access` setting** with `public` (default), `authenticated` and `private` (VPC only) (§1.1).
  - **`authenticated` uses admin-issued access grants.** They are checked at the edge by a CloudFront Function against a KeyValueStore, and can be revoked one at a time.
  - Users can't issue their own credentials; only `tile_grant_admin_principal_arns` can.
  - Clients send grants with standard HTTP auth (Basic, Bearer) or `access_token`, so browsers, QGIS/GDAL and native apps are all supported.
  - This replaces CloudFront signed URLs and cookies, which need one key per client to revoke clients separately (with a quota of about 10 keys per account), can't revoke a single URL, and aren't usable from QGIS/GDAL without refreshing URLs.
  - Still open:
    - the default grant expiry in `scripts/grant` (proposed: 90 days);
    - whether grants need named tileset groups when a list doesn't fit in 1 KB;
    - cookie support, if a same-site browser app needs it;
    - the GCP gap (§7);
    - self-service issuance. This is deliberately out of scope; adding it would need an issuing endpoint inside the project.
- **D8 Default tiling engine.** Both engines ship in the image, and `TILE_ENGINE` (§4.1) or the custom function (§4.2) selects one per deployment or per file. The container default is `gdal` for now. Switch the default to `tippecanoe` if the P6 report shows better low-zoom results at an acceptable cost, especially if D1 keeps z0–22. Still open:
  - whether `tippecanoe` should default to some simplification, since its usual quality depends on it, while the shared default is no simplification (A4);
  - whether to support tippecanoe's automatic max zoom (`-zg`). That would need `max_zoom` to accept `auto` and the archive's real max zoom to be read back from the header.

---

### Sources
- [AWS Emulator documentation](https://docs.aws.amazon.com/emulator/) · [What is AWS Emulator / limitations](https://docs.aws.amazon.com/emulator/latest/userguide/what-is-service.html) · [Fidelity](https://docs.aws.amazon.com/emulator/latest/userguide/fidelity.html)
- [AWS Emulator, hands-on: Terraform findings (dev.to)](https://dev.to/patricet/aws-emulator-hands-on-66-of-72-checks-pass-and-terraform-still-hits-a-wall-4l58)
- [AWS finally made an official local emulator (Chaos Guru)](https://chaosguru.substack.com/p/aws-finally-made-an-official-local)
- [AWS Emulator vs LocalStack (AWS Builder Center)](https://builder.aws.com/content/3M6cFw8bnnKEH1O7kuAxuRqj5EQ/aws-emulator-vs-localstack-the-new-era-of-local-aws-development)
- [Day 6 – AWS Just Released AWS Emulator](https://builder.aws.com/content/3M0rOzNk3BiQr3ToMNIayE6XbEo/day-aws-just-released-aws-emulator)
- [GDAL PMTiles driver](https://gdal.org/en/stable/drivers/vector/pmtiles.html) · [tippecanoe (Felt fork)](https://github.com/felt/tippecanoe) · [PMTiles spec and clients (protomaps/PMTiles)](https://github.com/protomaps/PMTiles) · [Protomaps on AWS (Lambda + CloudFront)](https://docs.protomaps.com/deploy/aws)
- [CloudFront origin access control for S3 and Lambda function URLs](https://docs.aws.amazon.com/AmazonCloudFront/latest/DeveloperGuide/private-content-restricting-access-to-origin.html)
