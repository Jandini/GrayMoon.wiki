# GrayMoon wiki

GrayMoon helps .NET teams work across many repositories as one coordinated workspace. Clone related services and packages together, create feature branches in one place, update shared package versions safely, and push in dependency order so CI does not fail waiting on packages that are not published yet.

This wiki is the user guide for the GrayMoon web UI (and GrayMoon Desktop, which wraps the same UI).

## Start here

| If you want to... | Go to |
| --- | --- |
| Understand what GrayMoon does | [What is GrayMoon?](What-is-GrayMoon.md) |
| Run the App in Docker | [Install the App](Install-the-App.md) |
| Get from a clean install to a cloned workspace | [Getting started](Getting-Started.md) |
| Learn the shared UI (sidebar, search, overlays, notifications) | [Layout](Layout.md) and [Shared chrome](Shared-Chrome.md) |
| Work inside a workspace (branches, update, push, PRs, Actions) | [Workspace](Workspace.md) |
| Follow a full multi-repo feature example | [Library-update walkthrough](Walkthroughs/Library-Update.md) or [Tape-density walkthrough](Walkthroughs/Tape-Density.md) |

## How GrayMoon is put together

GrayMoon is two parts. Keep both running for full functionality.

1. **GrayMoon App** - web UI and orchestration, usually in Docker on port `8384`.
2. **GrayMoon Agent** - a service on your machine that runs git and filesystem work. The App never touches your disk directly.

You also need **working connectors** (GitHub and NuGet as needed). Each one must be **Active** with status **OK** before fetch, clone, push, package checks, or GitHub Actions features will work.

## Typical day

1. Install the Agent (Administrator PowerShell; a user password is required on Windows).
2. Add connectors, turn them **Active**, and confirm **OK**.
3. Fetch repositories from GitHub into the catalog.
4. Create a workspace and select the repositories you need.
5. **Sync** to clone them under your workspace root path.
6. Create or switch a feature branch across selected repositories.
7. Run dependency or version updates when packages drift.
8. Keep working in your IDE. GrayMoon tracks checkout, commit, push, and merge through the Agent even when the UI is closed (as long as App and Agent are running).

## Browse by area

### App pages (sidebar when you are not in a workspace)

- [Home](App/Home.md)
- [Workspaces](App/Workspaces.md)
- [Repository catalog](App/Repository-Catalog.md)
- [Connectors](App/Connectors.md)
- [Agent](App/Agent.md)
- [Settings](App/Settings.md)

### Inside a workspace

Open a workspace and the sidebar switches to workspace tools: [Repositories](Workspace/Repositories.md), [Changes](Workspace/Changes.md), [Projects](Workspace/Projects.md), [Packages](Workspace/Packages.md), [Files](Workspace/Files.md), [Dependencies](Workspace/Dependencies.md), and [Actions](Workspace/Actions.md).

Common workflows from the Repositories page:

- Branches: [New Branch](Workspace/New-Branch.md), [Switch Branch](Workspace/Switch-Branch.md), [New Feature](Workspace/New-Feature.md), [Sync to Default](Workspace/Sync-to-Default.md)
- Updates and push: [Restore packages](Workspace/Restore-Packages.md), [Undo Push Commits](Workspace/Undo-Push-Commits.md), [Incoming commits](Workspace/Incoming-Commits.md)
- Tags and pins: [Checkout from tags](Workspace/Checkout-from-Tags.md), [Tag upgrade](Workspace/Tag-Upgrade.md)
- Ordering: [Custom dependencies](Workspace/Custom-Dependencies.md)

Screenshots for every page live in this wiki under `screenshots/` so the main GrayMoon repository does not store large image files.
