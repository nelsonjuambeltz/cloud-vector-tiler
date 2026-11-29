# tileserver

Upload a geospatial file to an S3 bucket and get vector tiles back, ready for a web or mobile map.

When a file is created or changed in the **source bucket**, a container on ECS Fargate runs GDAL's `ogr2ogr` and turns it into one [PMTiles](https://github.com/protomaps/PMTiles) archive of Mapbox Vector Tiles in the **output bucket**. When the file is deleted, its archive is deleted too. CloudFront serves each archive two ways:

- **Direct**, for clients that read PMTiles (MapLibre, OpenLayers, Leaflet, QGIS, GDAL): `https://<cdn>/pmtiles/<name>.pmtiles`
- **Decoded**, for every other client, including Mapbox GL JS and the Mapbox mobile SDKs: `https://<cdn>/tiles/<name>/{z}/{x}/{y}.pbf` and the TileJSON at `https://<cdn>/tiles/<name>.json`

You choose which zoom levels to build and whether to simplify geometry **through env vars when you create the project**. Any setting you don't set keeps the container's built-in default. You can also plug in your own Python function that sees each file before it is tiled and can overwrite some or all of those settings based on business rules.

> **Status:** planning. This README describes how the project is meant to be set up and used once it's built. The design, its trade-offs and the open decisions are in [PLAN.md](PLAN.md).

---

## Contents

1. [Prerequisites](#1-prerequisites)
2. [Create the project](#2-create-the-project)
3. [Configuration reference](#3-configuration-reference)
4. [Upload files](#4-upload-files)
5. [Use the tiles in a map](#5-use-the-tiles-in-a-map)
6. [Custom tiling policies](#6-custom-tiling-policies)
7. [Change settings later](#7-change-settings-later)
8. [Local development and tests](#8-local-development-and-tests)

---

## 1. Prerequisites

- An AWS account and credentials that can create IAM, VPC, S3, ECS, ECR, Lambda, EventBridge and CloudFront resources. AdministratorAccess works; a least-privilege policy is in `infra/deployer-policy.json`.
- Terraform ≥ 1.10
- AWS CLI v2
- Docker, running (Docker Desktop on Windows and macOS)
- Python 3.12, only to run tests and develop policies outside the container. GDAL and the decoder's Node build both run inside Docker.

Every command has a bash form (`./deploy`) and a PowerShell form (`.\deploy.ps1`) with the same flags.

## 2. Create the project

### 2.1 Set your credentials and settings

Set AWS credentials the usual way (`AWS_PROFILE`, SSO, or access keys) and a region. That is all that's required:

```bash
export AWS_PROFILE=my-sandbox
export TF_VAR_region=us-east-1        # or rely on AWS_REGION / the profile's region
```

Everything else is optional. Every setting is a Terraform variable, set as a `TF_VAR_<name>` env var. Set only what you want to change: tiling settings you leave unset keep the container's defaults (z0–22, no simplification). The full list is in [§3](#3-configuration-reference).

```bash
# Infrastructure (optional)
export TF_VAR_project_name=tileserver
export TF_VAR_uploader_principal_arns='["arn:aws:iam::123456789012:role/data-uploader"]'   # default: you
export TF_VAR_cors_allowed_origins='["https://maps.example.com"]'                          # default: any origin

# Tiling (optional): overrides the container defaults for every file
export TF_VAR_tile_max_zoom=14
export TF_VAR_tile_simplify=true
export TF_VAR_tile_simplification=2.0
export TF_VAR_tile_simplification_max_zoom=0 # keep full detail at the highest zoom
```

PowerShell:

```powershell
$env:AWS_PROFILE = "my-sandbox"
$env:TF_VAR_region = "us-east-1"
$env:TF_VAR_tile_max_zoom = "14"
```

You can also put the same values in `infra/envs/<env>/terraform.tfvars` and leave out the `TF_VAR_` prefix. If a variable is set both ways, the `.tfvars` file wins.

### 2.2 Deploy

```bash
./deploy            # PowerShell: .\deploy.ps1
```

This one command:

1. Checks that Terraform, the AWS CLI and Docker are available and that your credentials work.
2. Creates the Terraform state bucket if it doesn't exist (`<project>-tfstate-<account>-<region>`: versioned, encrypted, public access blocked).
3. Initializes Terraform against that bucket.
4. Shows the plan and, once you confirm, applies it. The apply creates the ECR repositories and builds and pushes the tiler and decoder images to them, so there's no separate push step.
5. Runs a smoke test: uploads a sample file, checks that it is served both ways through CloudFront, and removes it.
6. Prints `source_bucket`, `output_bucket`, `cdn_domain` and example URLs.

The first run takes about 15–25 minutes, mostly the GDAL image build and the CloudFront deployment. Later runs take seconds when nothing changed.

Useful flags: `--env <name>` (default `dev`), `--yes` (no confirmation prompt, for CI), `--no-smoke`, `--plan-only`. Run the same command again after changing code or settings: only what changed is rebuilt or updated. To remove everything: `./destroy` (add `--purge-data` to also delete the buckets' contents).

### 2.3 Try it yourself

```bash
aws s3 cp tiler/tests/fixtures/sample.gpkg "s3://<source_bucket>/demo/sample.gpkg"
# ~1–2 minutes later:
aws s3 ls "s3://<output_bucket>/pmtiles/"
curl -I "https://<cdn_domain>/tiles/<name>.json"
```

The `<name>` of an archive comes from the source key: a slug plus a short hash, for example `demo-sample-gpkg-3f9a1c2e`. It is recorded in `s3://<output_bucket>/meta/<name>.json`, and `scripts/name-of <key>` prints it.

## 3. Configuration reference

### Tiling

The settings for each file are decided in three steps. Each step overrides the one before it:

```
1. container defaults   →   2. env vars (only those you set)   →   3. custom function (default: no changes)
```

1. **Container defaults.** The container has a built-in default for every setting (the "Container default" column below).
2. **Env vars.** Any env var that is set replaces its default. Terraform passes each variable you set to the container as an env var with the same name in upper case (`tile_max_zoom` → `TILE_MAX_ZOOM`). Variables you don't set aren't passed at all, so the container default applies.
3. **Custom function.** It receives the result and can return it unchanged, or overwrite any or all of the values for that file ([§6](#6-custom-tiling-policies)). If you don't configure one, nothing changes.

The final values, and where each one came from (`default`, `env` or `policy:<name>`), are logged and saved in `meta/<name>.json`. Bad values, such as `min > max` or a zoom outside 0–22, are rejected at `terraform plan` time, and the container checks them again at startup.

| Variable → container env | Container default | What it does |
|---|---|---|
| `tile_min_zoom` → `TILE_MIN_ZOOM` | `0` | Lowest zoom level built |
| `tile_max_zoom` → `TILE_MAX_ZOOM` | `22` | Highest zoom level built. Each extra level roughly multiplies the tile count, build time and storage by 4. Map clients can usually scale up the last level, so 14–16 is often enough. |
| `tile_simplify` → `TILE_SIMPLIFY` | `false` | Simplify lines and polygons |
| `tile_simplification` → `TILE_SIMPLIFICATION` | `1.0` | Simplification strength (GDAL `SIMPLIFICATION`, in tile-coordinate units). Higher means fewer vertices and smaller tiles. Start between 1 and 4 and check the result visually. |
| `tile_simplification_max_zoom` → `TILE_SIMPLIFICATION_MAX_ZOOM` | unset | Strength at the highest zoom only (GDAL `SIMPLIFICATION_MAX_ZOOM`). `0` keeps exact geometry there. |
| `tiler_policy` → `TILER_POLICY` | unset (built-in `identity`, which changes nothing) | Your custom function, such as `acme_policies:decide` ([§6](#6-custom-tiling-policies)) |
| `tiler_policy_config` → `TILER_POLICY_CONFIG` | `{}` | JSON passed to your function. Lets you change thresholds without rebuilding the image. |
| `tiler_policy_on_error` → `TILER_POLICY_ON_ERROR` | `fail` | `fail`: the tiling run fails and raises an alarm. `defaults`: log the error and tile with the values from steps 1–2. |
| `tiler_policy_timeout_seconds` → `TILER_POLICY_TIMEOUT_SECONDS` | `60` | Time limit for your function |
| `tiler_policy_read_arns` (infra only) | `[]` | S3 object ARNs your function may read, such as a lookup table. The tiler runs in a private network with no internet access. |
| `retile_on_tag_change` (infra only) | `false` | Re-tile a file when its tags change, without uploading it again. Useful when your function reads tags. |

### Infrastructure

| Variable | Default | What it does |
|---|---|---|
| `project_name` | `tileserver` | Prefix for every resource name |
| `region` | none (required) | AWS region |
| `az_count` | `2` | Availability zones for private subnets and VPC endpoints. `1` halves the endpoint cost for dev. |
| `uploader_principal_arns` | the identity running `./deploy` | IAM principals allowed to upload to and delete from the source bucket from outside the VPC |
| `tile_access` | `public` | Who can read tiles: `public` (anyone, through CloudFront), `authenticated` (only with an access grant issued by an admin) or `private` (only from inside the VPC, no CloudFront). See [§5.1](#51-authenticated-and-private-tiles). |
| `tile_grant_admin_principal_arns` | the identity running `./deploy` | `authenticated` only. IAM principals allowed to issue, change and revoke access grants with `scripts/grant` |
| `tile_reader_vpce_ids` | `[]` | `private` only. S3 VPC endpoint IDs in other VPCs that may read the archives |
| `tile_reader_cidrs` | the VPC CIDR | `private` only. Networks allowed to reach the decoder's private API |
| `private_s3_interface_endpoint` | `false` | `private` only. Adds an S3 interface endpoint, so peered VPCs, VPN and Direct Connect can read archives (~$7 per AZ per month) |
| `cors_allowed_origins` | `["*"]` | Web origins allowed to fetch tiles from a browser. Restrict this in production. |
| `cpu_architecture` | `x86_64` | `arm64` runs the tiler and decoder on Graviton (~20% cheaper) |
| `tiler_image` / `decoder_image` | unset (built from `tiler/` and `decoder/` and pushed by `./deploy`) | A full image URI to use instead of building, for example a derived tiler image |
| `task_cpu` / `task_memory` / `task_ephemeral_storage_gib` | `2048` / `8192` / `50` | Fargate size per tiling run. Raise these for large files or high zooms. |
| `pmtiles_cache_ttl_seconds` | `300` | CDN cache time for the direct PMTiles path |
| `tiles_cache_ttl_seconds` | `86400` | CDN cache time for decoded tiles |

## 4. Upload files

Accepted formats include GeoPackage, GeoJSON, FlatGeobuf, KML/KMZ, GML, GPX, CSV with geometry, and (Geo)Parquet. **Shapefile, FileGDB and MapInfo must be zipped** into a single `.zip`.

By default, every file is tiled with the same settings: container defaults plus your env vars. Anything that differs per file is decided by the custom function ([§6](#6-custom-tiling-policies)).

For the common case of "let the uploader choose", turn on the built-in `by_tags` function (`TF_VAR_tiler_policy=by_tags`). Uploaders can then set tags **in the same upload request**:

```bash
aws s3api put-object --bucket <source_bucket> --key parcels/county.gpkg --body county.gpkg \
  --tagging "tiler-max-zoom=18&tiler-simplify=true&tiler-simplification=3"
```

| Tag (read by `by_tags`) | Example |
|---|---|
| `tiler-min-zoom` | `4` |
| `tiler-max-zoom` | `18` |
| `tiler-simplify` | `true` / `false` |
| `tiler-simplification` | `3` |
| `tiler-simplification-max-zoom` | `0` |
| `tiler-skip` | `true`: don't tile this file |

Tags that are not set leave the env var or default value in place. Tags added after the upload are ignored unless `retile_on_tag_change = true`.

## 5. Use the tiles in a map

**MapLibre GL JS, direct PMTiles** (no decoder involved):

```js
import maplibregl from "maplibre-gl";
import { Protocol } from "pmtiles";

maplibregl.addProtocol("pmtiles", new Protocol().tile);

map.addSource("parcels", {
  type: "vector",
  url: "pmtiles://https://<cdn_domain>/pmtiles/<name>.pmtiles",
});
```

**Mapbox GL JS, or any client that wants XYZ/TileJSON:**

```js
map.addSource("parcels", {
  type: "vector",
  url: "https://<cdn_domain>/tiles/<name>.json",
});
```

Layer names inside the tiles are the source's layer names. They are listed in `meta/<name>.json` and in the TileJSON `vector_layers`.

The examples above are for `tile_access = public`.

### 5.1 Authenticated and private tiles

**`authenticated`.** Every request needs an **access grant**. A grant gives one client read access to some tilesets (or all of them) until an expiry date.
- Only an admin can create grants. Users can't create their own.
- Without a grant, requests get 401. With an expired, revoked or wrong grant, they get 403.

**Admins: issue and revoke grants**

```bash
scripts/grant issue --client acme --tilesets city-roads-gpkg-3f9a1c2e --expires 90d [--ip 203.0.113.0/24]
#   prints the token once (tsg_…) plus ready-to-paste client settings; give both to the user
scripts/grant list --client acme
scripts/grant update <grant-id> --expires 180d             # same token, new expiry, tilesets or IP ranges
scripts/grant revoke --grant <grant-id>                     # or --client acme: all of that client's grants
```

- A revocation takes effect at the edge within seconds, and no other grant is affected.
- Grant records live in `grants/` in the output bucket. Tokens are never stored, only their hashes.
- Only principals in `tile_grant_admin_principal_arns` can run these commands.

**Users: send the grant.** Use whichever method your client supports. Headers keep the token out of URLs and project files.

| Method | Format |
|---|---|
| Bearer header | `Authorization: Bearer <token>` |
| Basic auth | user name = client ID, password = token |
| Query parameter | `?access_token=<token>` |

```js
// MapLibre GL JS, direct PMTiles: every range request reuses this URL
url: `pmtiles://https://${cdn}/pmtiles/${name}.pmtiles?access_token=${token}`

// MapLibre / Mapbox GL JS, decoded path: the decoder copies the token into the tile URLs
url: `https://${cdn}/tiles/${name}.json?access_token=${token}`

// ...or send a header instead of the query parameter
transformRequest: (url) => url.startsWith(`https://${cdn}/`)
  ? { url, headers: { Authorization: `Bearer ${token}` } } : { url }
```

- **QGIS**:
  - **Decoded path.** Add a Vector Tiles connection with the XYZ URL `https://<cdn>/tiles/<name>/{z}/{x}/{y}.pbf`. Pick a **Basic** authentication config with the client ID and token. QGIS stores it in its encrypted authentication database, not in the project file.
  - **Direct path.** Open `/vsicurl/https://<cdn>/pmtiles/<name>.pmtiles?access_token=<token>` as a vector layer.
- **GDAL/OGR**:
  ```bash
  GDAL_HTTP_AUTH=BASIC GDAL_HTTP_USERPWD=acme:tsg_… ogrinfo /vsicurl/https://<cdn>/pmtiles/<name>.pmtiles
  ```
  Or put the same options in the `[credentials]` section of a GDAL config file, so they apply only to your CDN's URLs.
- **MapLibre Native** (Android, iOS): use a style or TileJSON URL with `?access_token=`. To send a header instead, use an OkHttp interceptor (Android) or `MLNNetworkConfiguration` (iOS).

**`private`.** There is no CDN, and tiles can be read only from inside the VPC: from this VPC, from VPCs whose S3 endpoints you listed in `tile_reader_vpce_ids`, or over peering, VPN or Direct Connect if `private_s3_interface_endpoint = true`. No credentials are needed from those networks. `./deploy` prints the URLs (also the `pmtiles_base_url` and `tiles_base_url` outputs):

- Direct: `https://<output_bucket>.s3.<region>.amazonaws.com/pmtiles/<name>.pmtiles`
- Decoded: `https://<api-id>-<vpce-id>.execute-api.<region>.amazonaws.com/tiles/<name>.json`

Switching modes is a settings change: set `TF_VAR_tile_access` and run `./deploy`. Archives stay where they are, but the URLs clients use change when you move to or from `private`.

## 6. Custom tiling policies

The custom function runs once per file, after the container defaults and env vars are resolved, and before tiling. It receives the resolved settings and the file, and returns the settings to use. It can return them unchanged, or overwrite some or all of them. If you don't configure one, the built-in `identity` function runs and changes nothing.

Use one when the zoom range or simplification depends on business rules: which folder the file is in, who uploaded it, how dense the data is, or a lookup table.

### 6.1 Write one

Create a module in `tiler/extensions/`:

```python
# tiler/extensions/acme_policies.py
from tiler.policy import SourceInfo, TilingParams
from tiler.policies import by_tags   # built-ins can be reused as building blocks


def decide(src: SourceInfo, params: TilingParams, config: dict) -> TilingParams:
    # Drafts are never tiled.
    if src.tags.get("status") == "draft":
        return params.replace(skip=True, reason="draft upload")

    # Cadastral data: overwrite everything. Deep zoom, simplified except at max zoom.
    if src.key.startswith("parcels/"):
        return params.replace(min_zoom=10, max_zoom=18, simplify=True,
                              simplification=2.0, simplification_max_zoom=0)

    # Sparse files: overwrite only max_zoom; keep the env var values for the rest.
    features = sum(layer.feature_count or 0 for layer in src.layers)
    if features < config.get("sparse_threshold", 10_000):
        return params.replace(max_zoom=12)

    # Everything else: let uploader tags decide, falling back to the env var values.
    return by_tags(src, params, config)
```

What the function receives:

- `src` (`SourceInfo`): bucket, key, ETag, version, size, GDAL driver, the object's tags, and per-layer geometry type, feature count, extent, SRS and field names. For deeper checks, `src.open()` returns a read-only GDAL dataset.
- `params` (`TilingParams`): the values from container defaults and env vars. `params.replace(...)` overwrites only the fields you pass.
- `config`: the parsed `tiler_policy_config` JSON.

Rules:

- **Return** a `TilingParams`. Return `params` as it is to change nothing.
- **Your values are final.** The tiler doesn't cap them; it only rejects values that can't be tiled (zoom outside 0–22, `min > max`, negative factors, unknown layer names). Put any cost limits, such as a maximum zoom, in the function.
- **Keep it deterministic.** The same file and config should always give the same answer.
- **Stay inside the time limit.**
- Returning `skip=True` means the file isn't tiled, and any archive it had before is removed.

### 6.2 Turn it on

```bash
export TF_VAR_tiler_policy='acme_policies:decide'
export TF_VAR_tiler_policy_config='{"sparse_threshold": 5000}'
```

`tiler_policy` names a single function; to combine rules, call them from that function as in the example. Then run `./deploy` ([§2.2](#22-deploy)). It notices that `tiler/` changed, rebuilds and pushes the image, and points the task at it. Changing only `tiler_policy_config` doesn't rebuild the image.

If you'd rather keep your function in its own package and repository, declare it under the `tiler.policies` entry-point group, build and push a derived image (`FROM <tiler_repository_url>:<tag>` then `RUN pip install your-policies`), set `TF_VAR_tiler_image` to its URI, and refer to the function by entry-point name in `tiler_policy`.

### 6.3 Try it before deploying

`explain` mode inspects a file and prints the settings that would be used, with where each value came from. It doesn't tile or write anything:

```bash
docker run --rm -v "$PWD/samples:/data" \
  -e TILE_MAX_ZOOM=14 -e TILE_SIMPLIFY=true -e TILER_POLICY=acme_policies:decide \
  tiler:dev explain /data/sparse_points.gpkg
```

```
min_zoom                  0     default
max_zoom                 12     policy:acme_policies:decide   (env: 14)
simplify               true     env
simplification          1.0     default
simplification_max_zoom  -      default
```

Add a unit test next to your policy in `tiler/tests/extensions/`. The fixtures in `tiler/tests/fixtures/` work as sample inputs.

## 7. Change settings later

Change the env var or `.tfvars` value and run `./deploy` again. New settings apply to files tiled **from then on**; existing archives are not rebuilt automatically. To rebuild them:

```bash
scripts/retile --prefix parcels/ --dry-run   # lists files and estimates cost
scripts/retile --prefix parcels/
```

## 8. Local development and tests

The tests run against **AWS Emulator** on your machine, so they need no AWS account. Setup, the test layers and the emulator's known gaps are in [PLAN.md §5](PLAN.md#5-testing-with-aws-emulator).

```bash
docker compose -f test/emulator/docker-compose.yml up -d   # start the emulator
pytest tiler/tests                                         # unit tests (L1)
terraform -chdir=infra test                                # IaC assertions (L2)
pytest test/integration                                    # emulator apply + event flow (L3/L4)
```
