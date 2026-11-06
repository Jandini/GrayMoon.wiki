Open this from **Repositories**: header **Branch** caret, **Switch Branch**.

One list. One **Check out**. Every repository in the workspace moves to the same branch. That is the point: you do not walk the grid checking out 11 repos by hand.

It shares a dialog with [New Branch](Workspace-New-Branch) (two tabs). It does **not** create a branch, rewrite `.csproj` files, or push. For branch + update + synchronized push, use [Prepare Workspace](Workspace-Prepare-Workspace).

On **MezzoRecovery** (a real multi-repo project, 11 repos) the **Branch** caret opens:

![Branch menu with Switch Branch](screenshots/workspace2-switch-branch-menu.png)

- **Prepare Workspace** - [Prepare Workspace](Workspace-Prepare-Workspace).
- **New Branch** - [New Branch](Workspace-New-Branch).
- **Switch Branch** - this tab.
- **Create PR** / **Return to Default** - not this dialog. Return to Default is [Return to Default](Workspace-Return-to-Default).

The primary **Branch** button opens the same dialog on **New Branch**. Click **Switch Branch** in the caret, or switch tabs after it is open.

## Jumping from one branch to another

After [Prepare Workspace](Workspace-Prepare-Workspace) created `new-feature-demo`, every MezzoRecovery repo sat on that one branch. Versions include the branch name. Level 2 / 3 are ahead of `main` with yellow **create** (PR). Commits badges are green `↑0 ↓0` (already pushed). Header **Push** is outline.

![On new-feature-demo across the workspace](screenshots/workspace2-on-new-feature-demo.png)

**Branch** caret, **Switch Branch**. The list is only names that exist in **all** 11 repos. Here that is six rows: `main` (Default), `new-branch-demo`, `new-feature-demo` (Current), plus the matching `origin/...` remotes. Search (`search branch...`) filters the list. **Fetch** refreshes remotes from origin, then the intersection is recomputed.

![Switch Branch list while on new-feature-demo](screenshots/workspace2-switch-branch-from-new-feature.png)

Blue **Current** is the branch every repo is already on. Green **Default** is the shared default (`main`). Gray **Remote** marks `origin/...` names. Click a row that is not Current - here **new-branch-demo**, the other feature branch from the [New Branch](Workspace-New-Branch) walkthrough. **Check out** enables.

![new-branch-demo selected](screenshots/workspace2-switch-branch-new-branch-demo-selected.png)

**Check out** closes the dialog and runs a workspace job: overlay **Checking out...** then **Checked out N of M**, **Abort**. Checkout of 11 repos is usually a few seconds. GitVersion and branch cells catch up as each repo's checkout hook syncs.

After checkout every **Branch** cell is `new-branch-demo`. Version strings are `*-new-branch-demo.*` again. Working trees match that branch (whatever commits it already had - including earlier demo work). Switch Branch did not update packages or push; it only moved HEAD.

![After Switch Branch to new-branch-demo](screenshots/workspace2-switched-to-new-branch-demo.png)

Open **Switch Branch** again. **Current** has moved to `new-branch-demo`. `new-feature-demo` is still in the list, so jumping back is the same gesture: select it, **Check out**.

![Current badge after the jump](screenshots/workspace2-switch-branch-after-jump.png)

Same path works for `main` (Default). Select it, **Check out**, every repo is on `main`:

![main selected](screenshots/workspace2-switch-branch-main-selected.png)

![After Switch Branch to main](screenshots/workspace2-switched-to-main.png)

After landing on default, a full **Sync** is a good idea before [Prepare Workspace](Workspace-Prepare-Workspace) so remote tips and `.csproj` scans match `origin/main`.

## Conditions

These are the gates. Unmatched dependencies, outgoing commits, and PR badges do **not** block Switch Branch.

### To open the workspace dialog

- The workspace has at least one repository. With zero repos the Branch actions stay disabled.
- **Branch** and its caret stay disabled while a Repositories job is running or the Worker is showing pending tasks.

The Worker must be online for **Check out** (and **Fetch**) to succeed. The dialog can still open from persisted branch lists if the Worker is down; checkout will fail per repo.

### For a name to appear in the list

A branch is listed only if it exists in **every** workspace repository. A name missing from even one repo does not appear. Locals and remotes are intersected separately, so `new-feature-demo` and `origin/new-feature-demo` are two rows.

- Shared default (when every repo uses the same default name, e.g. `main`) is always shown with green **Default**. If defaults differ, that label is `multiple`.
- Empty list: **No common branches across all repositories.**
- Search miss: **No branches match the filter.**
- **Fetch** (in the search group) runs `git fetch` across the workspace, then rebuilds the common set. Use it when a remote exists on origin but is not in the list yet.

That intersection is why Switch Branch feels safe: you cannot pick a branch that only some repos have.

### To enable Check out

- A row is selected (radio). Opening from the header menu does not pre-select; click the branch you want.
- That selection is **not** already **Current**. Current means every repo is on that **local** name (case-insensitive). Tooltip when disabled for that reason: **Already on this branch across all repositories.**
- Remote rows never get **Current**. Checking out `origin/foo` still runs checkout (creates a local `foo` tracking that remote when the local ref is missing).

Enter submits **Check out** when it is enabled.

### Tags

**Skip repos on tags** appears in the footer only when at least one repo is on a tag. Checked (the default): tagged repos are left alone. Unchecked: those repos are included in the checkout. Walkthrough (per-repo and workspace-wide): [Checkout from tags](Workspace-Checkout-from-Tags).

### When git can still refuse

GrayMoon does not require a clean working tree before **Check out**. If a repo has local changes that `git checkout` would overwrite, that repo fails and the error is toasted / shown on the row. The other repos still switch. Commit or stash those changes (or use [Changes](Workspace-Changes)) and retry.

### Per-repo branch dialog

Clicking a row **Branch** cell opens a **different** dialog: **Branch - {repo}**, with tabs **Locals** / **Remotes** / **Tags** / **New Branch**. That one repo can check out any of *its* branches, create a branch, delete locals/remotes, or check out a tag - including names that are not common to the workspace. Full walkthrough (tabs, deletion, checkout): [Repository branch management](Workspace-Repository-Branch-Management).

Workspace-wide Switch Branch (this page) is only the header **Branch** caret.

On a tag, the row click opens that per-repo dialog on **Tags**. The `upgrade` PR badge (newer tag exists) does the same. Tag checkout and frozen-repo behavior: [Repository branch management](Workspace-Repository-Branch-Management#frozen-on-the-repositories-grid).

## What Check out does not do

- It does not create a new branch name (use [New Branch](Workspace-New-Branch) or [Prepare Workspace](Workspace-Prepare-Workspace)).
- It does not bump package / file versions or commit.
- It does not push, and it does not open PRs.
- It does not reset or delete the branch you left. That branch stays in the common list so you can jump back.

## Occupancy

A branch row is badged **Current**, **Feature**, **Workspace**, or **Worktree**. Checkout is offered only when the branch is unoccupied or it is the current checkout.
