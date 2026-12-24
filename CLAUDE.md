# CLAUDE.md

This repository deploys one LLM Grader portal on Render. Read `README.md`
first.

## What lives here

- `requirements.txt` -- the pinned LLM Grader release. The only line that
  changes routinely.
- `render.yaml` -- the Render Blueprint, used once to create a new portal.
- `.python-version` -- the Python Render builds with, unless the service sets
  `PYTHON_VERSION`.

There is no Python code here. A change to how the portal behaves belongs in
LLM Grader itself (github.com/sdrangan/llmgrader), not in this repo.

## Rules

- **Never commit course content, student data or secrets.** Units, rubrics
  and solutions live in each course's own private solutions repo. The
  database, database backups and uploaded packages live on the Render disk
  or offline. OAuth secrets, `LLMGRADER_SECRET_KEY`, `LLMGRADER_PRIVATE_KEY`
  and `LLMGRADER_MCP_TOKEN` are Render environment variables.
- **Upgrading** is a pull request that changes the tag in `requirements.txt`.
  Before proposing one, read the "Upgrading" notes in LLM Grader's
  `CHANGELOG.md` for every version between the current tag and the new one,
  and say what each requires. If any mentions storage or a migration, the
  instructor backs up the database first. Merging deploys: stop for the
  instructor to merge.
- **Never create a Render service from `render.yaml` for a portal that already
  runs.** A new service gets an empty disk. A running portal is moved by
  changing its existing service's settings.
- Never delete a Render service or disk.

## Adding a course

Courses are not added here. Create the course's own private solutions repo,
run `llmgrader_agent_setup --init` in it, follow the course-authoring skill it
installs, build the package with `create_soln_pkg`, and upload it in the
portal's **Manage Courses -> Add Course**.
