Opening a workspace from [Workspaces](App-Workspaces) replaces the first-level sidebar with workspace navigation. The top bar shows the workspace name - click it to return to the Workspaces list.

Examples in these pages use **GrayMoon** (a small two-repo workspace) and **MezzoRecovery** (eleven repos: services, libraries, and tools that share packages).

## Pages

| Page | What it is for |
| --- | --- |
| [Repositories](Workspace-Repositories) | Main grid: branches, versions, deps, push, PRs |
| [Changes](Workspace-Changes) | Multi-repo staged/unstaged changes and commit |
| [Projects](Workspace-Projects) | `.csproj` inventory for the workspace |
| [Packages](Workspace-Packages) | Package references and registry view |
| [Files](Workspace-Files) | Pinned files and version-token configs (for example `.env`) |
| [Dependencies](Workspace-Dependencies) | Dependency graph across workspace repos |
| [Actions](Workspace-Actions) | GitHub Actions for the current branch |

## Common workflows

| Workflow | Doc |
| --- | --- |
| Restore NuGet packages (fresh, no cache) | [Restore packages](Workspace-Restore-Packages) |
| Create a branch across repos | [New Branch](Workspace-New-Branch) |
| Switch branch or pin a tag | [Switch Branch](Workspace-Switch-Branch) |
| Bring a feature branch up to date with default | [Update branch from default](Workspace-Update-Branch-from-Default) |
| Pull incoming commits | [Incoming commits](Workspace-Incoming-Commits) |
| Declare extra ordering edges | [Custom dependencies](Workspace-Custom-Dependencies) |
| Worktree checkout beside the workspace | [Features](Workspace-Features) |
| Branch + optional update + push in one wizard | [Prepare Workspace](Workspace-Prepare-Workspace) |
| After merge: return everyone to default | [Return to Default](Workspace-Return-to-Default) |
| Reset local outgoing commits before push | [Undo Push Commits](Workspace-Undo-Push-Commits) |
| Leave a tag pin and return to main | [Checkout from tags](Workspace-Checkout-from-Tags) |
| Notice a newer tag and upgrade the pin | [Tag upgrade](Workspace-Tag-Upgrade) |
| Manage branches per repository | [Repository branch management](Workspace-Repository-Branch-Management) |
| What happens when push fails on a protected default branch | [Protected branch and push failure](Workspace-Protected-Branch-and-Push-Failure) |

## End-to-end walkthroughs

| Walkthrough | Focus |
| --- | --- |
| [Library-update](Feature-Walkthrough-Library-Update) | Dependency-only rollout with some repos frozen on tags |
| [Tape-density](Feature-Walkthrough-Tape-Density) | Full feature lifecycle: prepare, implement, push, PRs, merge |

## What a Basic workspace hides

Projects, Packages, Dependencies, the Version column, level groups, dependency badges, Update, Push Updated, and Restore are hidden on a **Basic** workspace. Actions is hidden when **GitHub Actions** is off. Opening one of those pages directly says **Projects are only available for .NET Dependency workspaces.** or **CI is not enabled for this workspace.** and offers **Back to Repositories**.

**Merge PRs...** is on the header **Branch** menu, because a Basic workspace has no level menus. **Update Files** appears only while a version file is out of date.
