# Workspace

Opening a workspace from [Workspaces](App/Workspaces.md) replaces the first-level sidebar with workspace navigation. The top bar shows the workspace name - click it to return to the Workspaces list.

Examples in these pages use **GrayMoon** (a small two-repo workspace) and **MezzoRecovery** (eleven repos: services, libraries, and tools that share packages).

## Pages

| Page | What it is for |
| --- | --- |
| [Repositories](Workspace/Repositories.md) | Main grid: branches, versions, deps, push, PRs |
| [Changes](Workspace/Changes.md) | Multi-repo staged/unstaged changes and commit |
| [Projects](Workspace/Projects.md) | `.csproj` inventory for the workspace |
| [Packages](Workspace/Packages.md) | Package references and registry view |
| [Files](Workspace/Files.md) | Pinned files and version-token configs (for example `.env`) |
| [Dependencies](Workspace/Dependencies.md) | Dependency graph across workspace repos |
| [Actions](Workspace/Actions.md) | GitHub Actions for the current branch |

## Common workflows

| Workflow | Doc |
| --- | --- |
| Restore NuGet packages (fresh, no cache) | [Restore packages](Workspace/Restore-Packages.md) |
| Create a branch across repos | [New Branch](Workspace/New-Branch.md) |
| Switch branch or pin a tag | [Switch Branch](Workspace/Switch-Branch.md) |
| Bring a feature branch up to date with default | [Update branch from default](Workspace/Update-Branch-from-Default.md) |
| Pull incoming commits | [Incoming commits](Workspace/Incoming-Commits.md) |
| Declare extra ordering edges | [Custom dependencies](Workspace/Custom-Dependencies.md) |
| Branch + optional update + push in one wizard | [New Feature](Workspace/New-Feature.md) |
| After merge: return everyone to default | [Sync to Default](Workspace/Sync-to-Default.md) |
| Reset local outgoing commits before push | [Undo Push Commits](Workspace/Undo-Push-Commits.md) |
| Leave a tag pin and return to main | [Checkout from tags](Workspace/Checkout-from-Tags.md) |
| Notice a newer tag and upgrade the pin | [Tag upgrade](Workspace/Tag-Upgrade.md) |
| Manage branches per repository | [Repository branch management](Workspace/Repository-Branch-Management.md) |
| What happens when push fails on a protected default branch | [Protected branch and push failure](Workspace/Protected-Branch-and-Push-Failure.md) |

## End-to-end walkthroughs

| Walkthrough | Focus |
| --- | --- |
| [Library-update](Walkthroughs/Library-Update.md) | Dependency-only rollout with some repos frozen on tags |
| [Tape-density](Walkthroughs/Tape-Density.md) | Full feature lifecycle: prepare, implement, push, PRs, merge |
