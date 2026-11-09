# Pitchroom source authority

[Pitchy](https://github.com/shaunlidev/Pitchy) contains the engineering history. Start in [the application README](pitchroom-app/README.md#run-locally) to run Pitchroom. In the original local workspace, `.pitchroom-github/` is the checkout for this repository.

| To find | Read |
| --- | --- |
| Product requirements and design decisions | [v6 product requirements](pitchroom-v6/PRD.md), [design](pitchroom-v6/DESIGN.md) and [section index](pitchroom-v6/manifest.json). The [v6 guide](pitchroom-v6/README.md) dates the prototype and explains what was preserved locally. |
| Executable application | [Web entry](pitchroom-app/apps/web/app/page.tsx), [workspace scripts](pitchroom-app/package.json) and [runtime modes](pitchroom-app/RUNBOOK.md#runtime-modes). |
| What a particular run established | [Verification by stage](pitchroom-app/README.md#verification-by-stage) and [task acceptance protocol](pitchroom-app/docs/evals/task-acceptance-protocol.md). |
| Evidence and execution rules | [Repository instructions](AGENTS.md) and the [v6 evidence guide](pitchroom-v6/HARNESS.md). |
| How a change is delivered | [Delivery policy](docs/development/PIPELINE.md) and [pipeline configuration](tooling/pipeline/policy.json). |

The October 26 migration integrated the selected source on `main` at `6e255e8`. The [migration inventory](docs/development/git-migration.json) records that import. The prototype, screenshots, raw runs and participant records stay in the original local workspace. For a later verification, add the tested revision, observed result and remaining checks to the application’s stage record, keeping the earlier observations intact.
