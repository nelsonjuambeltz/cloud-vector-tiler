# CLAUDE.md

## The plan can change

[PLAN.md](PLAN.md) is the current proposal, not a fixed spec. When you work on the project or answer questions about the plan, you can question it and suggest changes. If a different design, tool, scope, or order of work would be better, say so, even if the plan already decides otherwise.

When you suggest a change, say exactly which parts of the plan it affects:

- Name the PLAN.md sections, decisions, or components that would change, and say what each one would become.
- Separate the suggestion from what the plan says now, so the reader can tell the current plan apart from your proposal.
- Point out knock-on effects on other parts of the plan, such as dependencies, deployment, or open gaps.

Don't edit PLAN.md to match a suggestion unless the user asks you to. Until then, answer questions about what the plan says based on the current text.

## The project is self-contained

This project deploys and runs on its own. Don't assume any external system exists unless [PLAN.md](PLAN.md) says it does. That includes a backend, an auth provider, user accounts, an API gateway in front of it, or an existing app.

- If a feature seems to need something outside the project, say so and treat it as an open gap in the plan. Don't quietly add it as an assumption.
- Any part a feature needs should be designed inside the project. For example, if signed URLs have to reach end users, something in this project has to give them out.
