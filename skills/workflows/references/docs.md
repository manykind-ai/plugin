# Reading the developer docs

The docs at https://developers.manykind.ai serve every page as Markdown:
append `.md` to the page's path. WebFetch returns a paraphrase and flattens
code blocks, so fetch with `curl` when you need exact field names or examples.

## Order of sources

1. **The CLI and the installed SDK.** `mk <command> --help`, `mk schema <name>`,
   `node_modules/@manykind-ai/agent-sdk/dist/**/*.d.ts`. They match the
   version the project uses; the docs describe the latest release.
2. **One docs page as Markdown.**

   ```sh
   curl -s https://developers.manykind.ai/agents/workflows/steps.md
   ```

   To find a page that isn't listed below, read the index first. It is small,
   lists every page with a one-line summary, and links to the `.md` files:
   `curl -s https://developers.manykind.ai/llms.txt`.
3. **A whole section, rarely.** `llms.txt` also links one file per section
   (`/llms/<section>.txt`, at most about 100 KB each). Never load
   `/llms-full.txt` whole: it holds every page in one file.

When the docs and `--help` disagree, trust `--help`.

## Key pages

| Topic | URL |
|---|---|
| What a workflow is: graph, carried item, runs, versions | https://developers.manykind.ai/agents/workflows/overview.md |
| Every step kind and its params | https://developers.manykind.ai/agents/workflows/steps.md |
| Authoring a workflow in code, including its parameters | https://developers.manykind.ai/agents/workflows/author-in-code.md |
| Triggers: events, schedules, webhooks, connectors | https://developers.manykind.ai/agents/workflows/triggers.md |
| Cubbies | https://developers.manykind.ai/agents/building-blocks/cubbies.md |
| Cubby schema and migrations | https://developers.manykind.ai/agents/building-blocks/cubby-schema.md |
| Workflow best practices | https://developers.manykind.ai/agents/workflows/best-practices.md |
| Memory bank | https://developers.manykind.ai/vaults/memory-bank.md |
| Evaluations | https://developers.manykind.ai/agents/workflows/evaluate/overview.md |
| Release and deploy a workflow | https://developers.manykind.ai/agents/workflows/release.md |
| Push and deploy an agent | https://developers.manykind.ai/agents/ship/push-and-deploy.md |
| CLI reference | https://developers.manykind.ai/reference/cli.md |
| Eval reference | https://developers.manykind.ai/reference/eval.md |

The memory bank page may lag behind the SDK. The rule that holds regardless:
the bank is typed. Every record is of a certified type; workflows don't write
it by default, and a curator files records.
