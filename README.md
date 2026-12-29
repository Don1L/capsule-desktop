# Capsule Desktop

A native Rust workspace for reviewing what a coding agent can see, what it may change, and how to check the result.

**Status — early design.** Windows and macOS are the first target platforms. The repository currently contains documentation only. There is no build or installer yet.

## What is a capsule?

A capsule describes one task at a specific project revision. It brings together the goal, selected context, permitted changes and acceptance checks. The developer can inspect that package before handing it to an agent.

For example, suppose an agent needs to change a chart on a dashboard. The task can include the shared navigation code for reference, allow edits to the chart and its tests, and require a check that a neighboring screen still works.

## Planned workflow

1. **Open a local project.** Inspect the file tree and the evidence behind suggested project settings.
2. **Prepare a capsule.** Review the selected files, adjust permissions and see why each item is included.
3. **Run a task.** Inspect the executor's actual capabilities and any requests for more context.
4. **Review the patch.** Check the diff and test results, edit the proposal and decide what to accept.

The first prototype will focus on opening a folder, browsing files during a background scan and previewing a capsule offline. Its core and user interface will share a Rust codebase across both platforms.
