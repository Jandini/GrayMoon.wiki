# Getting started after a clean install

This walkthrough assumes a **clean GrayMoon database**. The App is running (Docker on port 8384). There are no connectors, no catalog repositories, and no workspaces yet. The Agent is not installed, so the top-bar badge shows **offline**.

If you still need to start the App, see [Install the App](Install-the-App.md).

## Before GrayMoon can do real work

You need two things on the host before fetch, clone, push, package checks, or GitHub Actions features will work:

| Prerequisite | Why it matters |
| --- | --- |
| **Agent online** | The Agent runs git and filesystem work on your machine. The App never touches the disk. Without the Agent, nothing clones, fetches, or syncs. |
| **Working connectors** | GitHub and NuGet connectors hold the tokens GrayMoon uses at runtime. Each connector you rely on must be **Active** with status **OK**. Inactive or **Error** connectors block fetch, catalog import, synchronized push, and Actions. |

Install the Agent first. Add and test connectors next. Do not skip connector testing - a saved connector with **Error**, or one that is inactive, is the same as having no credentials.

See [Connectors](App/Connectors.md) for inactive vs **Error**, activation, and what happens when a test fails.

Workspace folders are created under **Settings -> Root Path** (for example `C:\Workspace`). **Add Workspace** stays disabled until that path is set. See [Settings](App/Settings.md).

## Steps

| Step | What you do | Doc |
| --- | --- | --- |
| 1 | Install the Agent Windows service (Administrator PowerShell) | [Install the Agent](Getting-Started/Install-the-Agent.md) |
| 2 | Add GitHub and NuGet connectors, activate them, and confirm **OK** | [Add connectors](Getting-Started/Add-Connectors.md) |
| 3 | Fetch the GitHub catalog | [Fetch repositories](Getting-Started/Fetch-Repositories.md) |
| 4 | Create a workspace, pick repos, then **Sync** (clone) | [Create a workspace](Getting-Started/Create-a-Workspace.md) |

After step 4 the clones sit as **sibling folders** under `{Root Path}\{WorkspaceName}` (for example `C:\Workspace\Demo\TapeTools`, `C:\Workspace\Demo\MezzoRecovery`, ...). That is the main first-day win: one Sync clones every selected repository next to each other, instead of cloning each repo by hand.

## Related reference pages

- [Connectors](App/Connectors.md)
- [Repository catalog](App/Repository-Catalog.md)
- [Workspaces](App/Workspaces.md)
- [Workspace Repositories](Workspace/Repositories.md)
