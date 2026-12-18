# Changelog

## 0.3.0

Needs the `@manykind-ai/agent-sdk` and `@manykind-ai/testing` releases that
ship typed-only memory (minimum: the `@manykind-ai/agent-sdk` release that
ships typed-only memory). Older SDKs still have `accepted`, `proposed`,
`domain` and the metric APIs; stay on plugin 0.2.1 for them.

- `develop`: the memory bank reference is rewritten for the typed bank:
  every record is of a certified type in a pack bound to its scope; statuses
  are `live`, `superseded` and `retired`; ids are `<type>:<key>`; `propose`
  updates in place when `source_hash` changes; `describe()`, `query()` and
  `patch()`; the `remember` step's literal certified `type`; certified
  measures replace metrics. `domain` is gone.
- `develop`: `query()` resolves `{ rows, truncated }` with one object per
  row (`truncated` means the row cap cut the answer); measures are read by
  name in ROC, dashboards and views, and code computes with SQL through
  `query`.
- `develop`: a curator connection's `propose` or `patch` only adds the props
  a stored thing lacks and never overwrites them; `OWNER_RESERVED` surfaces
  as `WRITE_REFUSED` with `serverCode: "OWNER_RESERVED"`.
- `develop`: the testing reference covers the typed fake bank (`memory.types`,
  `memory.packs`, `setStatus`, `failRead`); `accept`, `reject` and
  `seed({ status: "proposed" })` are gone.
- `develop`: the engagements and skill text list the typed `ctx.memory`
  methods and drop `proposeMetric`, `proposeObservation`, `metric` and
  `metrics`.
- `design`: the memory-bank prompt asks which certified type a curator files
  a conclusion as, and no longer asks who accepts it.
- `workflows`: a `recall` step sees live records; the cubby-versus-bank check
  and the sets reference say a curator files the records.
- Evals: the review and set graders follow the new wording.

## 0.2.1

- `develop`: the memory bank reference says the bank records who wrote a
  record and in which run (`originRun`, `writer`, `include: ["provenance"]`,
  `@manykind-ai/agent-sdk >= 5.17.0`), and that `propose` no longer fills
  `run_id` and `curator`.

## 0.2.0

- `design`: workflow parameters (`@manykind-ai/agent-sdk >= 5.16.0`) are a
  place a value can live, set per vault or per deployment, beside a data row
  and a code constant. The templates' Parameters tables say so.
- `workflows`: a check that every `$params` reference is declared, that a
  required parameter has someone to set it, and that a connection a
  parameter chooses is granted by hand. The docs index lists the
  author-in-code page.
- `develop`: the anatomy reference tells a workflow's `params` declarations
  from an agent's `params` record.
- `develop`: the workflows-in-code overview lists `params` and `$params`.
- Evals: `parameter-per-vault-design`; `reverse-engineer-lead-prefilter` no
  longer fails an accurate note that parameters can be declared.

## 0.1.0

First release of the `manykind` plugin for Claude Code and Codex. Install
with `/plugin marketplace add manykind-ai/plugin` and
`/plugin install manykind@manykind-ai`.

- Skills:
  - `workflows`: background knowledge (anatomy of a workflow, where data
    lives, composing workflows through shared keys, the two living files, the
    CLI version, driving the CLI as an agent). It shapes the output by
    the request: a review, a production-readiness check, a bug hunt or a
    small fix gets a ranked findings list (file:line, how each was checked,
    the fix) and no new files.
  - `define`: writes `intent.md` (Goal, Outcome, Trigger, Done when,
    Examples), the problem first, for a new workflow or set or when the goal
    changes.
  - `design`: writes `design.md` (Steps, Data, Parameters, Composes with),
    how it works on the platform, after `intent.md` or when steps or data
    change. It also reverse-engineers an existing workflow.
  - `develop`: workflow and agent code, cubbies and migrations, the memory
    bank, widgets, tests, and running a workflow once against a vault.
  - `evaluate`: datasets seeded from `intent.md` Examples, experiments,
    baselines and version comparisons with `mk eval`.
  - `deploy`: release, deploy and roll back workflows; build, push, deploy
    and publish agents; credentials.
- Sets of workflows (a funnel, a content factory): one `intent.md` and one
  `design.md` in the parent folder, with per-workflow details as sections of
  the set's `design.md` and one Data table that checks who writes and reads
  each table by which key.
- A platform-generic checklist (`workflows/references/checks.md`) used when
  designing and reviewing: idempotent reruns, keys that match across
  workflows, cubby versus memory-bank visibility, failure mid-run, supported
  expressions, and the installed CLI version.
- Retrieval first: `--help`, `mk schema`, the installed SDK types, then one
  docs page fetched with `curl` (`workflows/references/docs.md`). The
  skills need the Manykind CLI (`@manykind-ai/cli`) 5.0 or newer.
- A SessionStart hook says, once a day, when the plugin or the project's CLI
  is behind. Opt out with `MK_NO_UPDATE_NOTIFIER=1`.
- Development docs (`AGENTS.md`, `REVIEW.md`), scenario evals in `evals/`
  (`claude plugin eval` format), and a CI workflow that validates manifests,
  versions, skill frontmatter and the hook.
