# LLM Grader portal

This repository is what Render deploys to run an
[LLM Grader](https://github.com/sdrangan/llmgrader) portal. It holds no code
and no course content: only the LLM Grader version to install
(`requirements.txt`) and the Render service description (`render.yaml`).

- **LLM Grader**, the engine, is installed from a pinned release tag.
- **Courses** live in their own private solutions repositories, one per
  course, and reach the portal as a solution package uploaded in
  **Manage Courses -> Add Course**. One portal serves any number of courses.
- **Data** -- the submissions database, uploaded packages, preferences -- lives
  on the service's Render disk, never in this repository.

Create your own copy with **Use this template** (keep it private), not a fork.

## Deploy a new portal

1. Render dashboard -> **New -> Blueprint**, and pick your copy of this repo.
   Rename the service in `render.yaml` first if you like.
2. Render asks for the values marked `sync: false`: the Google OAuth client
   id and secret, the redirect URI (`https://<service>.onrender.com/auth/callback`)
   and the first admin's email. See
   [Setting up Google OAuth](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/setup/oauth.md).
3. Once it is live, sign in as the admin and add a course in
   **Manage Courses**.

The full guide is
[Deploying on Render](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/deploy/render.md).

**Moving a portal that already runs?** Do not create a Blueprint: a new
service gets a new, empty disk, and your submissions stay on the old one.
Change the existing service's start command to the one in `render.yaml`
(keep any gunicorn flags it already has, such as `--timeout`),
then its repository to this one, and keep its disk and environment
variables.

## Optional environment variables

Add these in the service's **Environment** page only when you use the
feature. A declared but empty variable looks configured and is not.

| Variable | Used for | Documented in |
| --- | --- | --- |
| `LLMGRADER_PRIVATE_KEY` | signing submissions for the Gradescope autograder | [gskeys.md](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/setup/gskeys.md) |
| `LLMGRADER_MCP_ENABLED` | `1` serves the students' course MCP at `/mcp` | [mcp/deploy.md](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/mcp/deploy.md) |
| `LLMGRADER_MCP_TOKEN` | a token every course MCP request must carry | [mcp/deploy.md](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/mcp/deploy.md) |
| `LLMGRADER_MCP_CODE` | serving a public code repo through the course MCP | [mcp/sources.md](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/mcp/sources.md) |
| `LLMGRADER_MIGRATE_COURSE_ID` | naming the course on the first boot after upgrading a pre-0.2 portal | [render.md](https://github.com/sdrangan/llmgrader/blob/main/docs/admin/deploy/render.md) |

## Upgrade

1. Read the "Upgrading" notes in LLM Grader's
   [CHANGELOG](https://github.com/sdrangan/llmgrader/blob/main/CHANGELOG.md)
   for every version after the one pinned here.
2. Back up the database if any of them mentions storage.
3. Change the tag in `requirements.txt` in a pull request and merge it.
   Render redeploys on the merge.

To roll back, revert that pull request.
