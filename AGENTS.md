# Working on Capsule Desktop

This public repository contains the product, its tests and public documentation. Keep changes understandable from a fresh checkout.

- Read README.md and inspect the current tree. Describe planned features as planned until they work.
- Use Rust and Cargo for the native desktop client and core. Keep the core independent of the UI toolkit. Exclude web runtimes, WebViews and JavaScript build steps.
- Keep file scanning and other expensive operations off the UI thread. Support cancellation and avoid unbounded queues.
- Opening a project must work offline. Keep user edits intact and distinguish suggested permissions from enforced limits.
- Use synthetic test projects. Keep private plans, personal notes, raw logs, credentials and machine-specific settings out of files, commits, issues and pull requests. Check the staged diff and destination before pushing.
- Once a Cargo workspace exists, run formatting, lint and relevant tests. Report the platforms actually tested. Verify UI behavior in a real window when changing interaction or rendering.
