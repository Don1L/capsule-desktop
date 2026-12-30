# Capsule Desktop

A native Rust workspace for reviewing what a coding agent can see, what it may change, and how to check the result.

**Status — Windows x64 prototype in development.** This branch contains documentation only. See the [roadmap](ROADMAP.md) for early measurements and next steps. macOS is planned for a later phase.

## What is a capsule?

A capsule describes one task at a specific project revision. It brings together the goal, selected context, permitted changes and acceptance checks. The developer can inspect that package before handing it to an agent.

For example, suppose an agent needs to change a chart on a dashboard. The task can include the shared navigation code for reference, allow edits to the chart and its tests, and require a check that a neighboring screen still works.

## Planned workflow

1. **Open a local project.** Inspect the file tree and the evidence behind suggested project settings.
2. **Prepare a capsule.** Review the selected files, adjust permissions and see why each item is included.
3. **Run a task.** Inspect the executor's actual capabilities and any requests for more context.
4. **Review the patch.** Check the diff and test results, edit the proposal and decide what to accept.

The Windows prototype focuses on opening a folder, browsing files during a background scan and previewing a capsule offline. Its core and user interface use Rust, with platform-specific behavior isolated from the core.
