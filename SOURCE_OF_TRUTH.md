# Pitchroom source authority

[Pitchy](https://github.com/shaunlidev/Pitchy) contains the engineering history. Start in [the application README](pitchroom-app/README.md#run-locally) to run Pitchroom. In the original local workspace, `.pitchroom-github/` is the checkout for this repository.

| To find | Read |
| --- | --- |
| Product requirements and design decisions | [v6 product requirements](pitchroom-v6/PRD.md), [design](pitchroom-v6/DESIGN.md) and [section index](pitchroom-v6/manifest.json). The [v6 guide](pitchroom-v6/README.md) identifies the files in the complete local package. |
| Executable application | [Web entry](pitchroom-app/apps/web/app/page.tsx), [workspace scripts](pitchroom-app/package.json) and [runtime modes](pitchroom-app/RUNBOOK.md#runtime-modes). |
| What a particular run established | [Verification by stage](pitchroom-app/README.md#verification-by-stage) and [task acceptance protocol](pitchroom-app/docs/evals/task-acceptance-protocol.md). |
| Evidence and execution rules | [Repository instructions](AGENTS.md) and the [v6 evidence guide](pitchroom-v6/HARNESS.md). |
| How a change is delivered | [Delivery policy](docs/development/PIPELINE.md) and [pipeline configuration](tooling/pipeline/policy.json). |

The [migration inventory](docs/development/git-migration.json) lists the selected source files. On October 26, 2026, `66e5ab7` joined the original commit history to `main` and retained the engineering tree. An earlier tree in that history contains the v6 prototype. [PR #1](https://github.com/shaunlidev/Pitchy/pull/1) established the engineering baseline at `b9a616d`. [PR #4](https://github.com/shaunlidev/Pitchy/pull/4) integrated the PR CI workflow at `6e255e8`.

The current engineering checkout includes the v6 text guides. To open the prototype and its screenshot gallery, use the complete local v6 package. For original run reports, follow the locations in the [dated application notes](pitchroom-app/README.md#october-25-run-notes) in the original local workspace. Add later verification results to the stage record with their tested revision and remaining checks.
