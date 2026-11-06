
![Workspaces](screenshots/workspaces.png)

List of all workspaces. Opening a workspace name switches the sidebar to the [workspace pages](Workspace-Repositories).

## Header

- Title: **Workspaces**
- Subtitle count: `N workspace(s)` or `N workspace(s) found` when a search is active; `0 workspaces` when empty.
- [Filter search](Shared-Chrome#filter-search-shared) - placeholder "Search workspaces…". Disabled when there are no workspaces.
- **Restore from repository** - opens [Restore Workspace](Restore-Workspace). Use this when a repository already contains `graymoon.json`.
- **Add Workspace** (blue) - opens the Add Workspace modal. Creating a workspace requires a connected Worker and a configured workspace root path (Settings).

## Search fields

Plain terms match **name**, **path**, **repo count**, and **project count**.

Field prefix:

- `path:` - match only the displayed filesystem path.

See [Shared chrome](Shared-Chrome) for `and` / `or` / coloring.

Empty match: "No workspaces match your search."

Never-created: "No workspaces found. Add your first workspace to get started."

Load failure: red alert with triangle icon.

## Grid columns

| Column | What it shows | Interaction |
| --- | --- | --- |
| Name | Star, workspace name (link), optional **Default** badge | Star toggles default. Name opens `/workspaces/{id}` |
| Path | Absolute folder: `{root}\{WorkspaceName}` (or the workspace's own root) | Display only; truncated with ellipsis |
| Repos | Count of linked repositories | Display only |
| Projects | Sum of `.csproj` project counts across those repos | Display only |
| Actions | **Edit**, **Repositories**, **Remove** | See below |

Columns are resizable.

### Default star

- Hollow star: not default. Click to make this workspace the default (and clear any previous default).
- Filled star + blue **Default** badge: this is the default. Click the star to unset it.
- Tooltip: "Toggle default workspace".
- Default workspace is the one Home redirects to on first visit of a tab.

### Row actions

- **Edit** - opens Edit Workspace modal (same fields as Add). Rename and root changes stay disabled while the workspace still has Features.
- **Remove** - confirmation titled **Remove Workspace**: "Remove workspace **{name}**?" and "Only the GrayMoon workspace will be removed. Repositories on disk will stay untouched." If the workspace has Features, you must check the acknowledgement: removing the workspace loses track of those Features, and the folders on disk are left in place. Buttons: Cancel, **Remove** (red, spinner while removing). Escape cancels, Enter confirms.
- **Repositories** - opens the select-repositories modal for that workspace (not the nested Repositories page). Title: "Select repositories for {name}".

## Add / Edit Workspace modal

- Title: **Add Workspace** or **Edit Workspace**.
- **Workspace Name** (required, focused on open). Typing updates the path live.
- **Workspace Path** (read-only) - computed from Settings root path + name.
- Yellow warning if that directory already exists: "The workspace directory exists with N repository/repositories."
- Red error if Worker is offline ("Worker is not available. Please start the GrayMoon Worker to add workspaces.") or root path is missing ("Workspace root path is not configured. Go to Settings...").
- Save is disabled while the Worker is disconnected (create only), while saving, or while the directory check is in flight.
- Escape cancels, Enter saves.
- After save, if matching clone URLs already exist in the catalog, **Import Repositories** modal: "Found N repositories in this workspace that match your existing repositories by URL." **No** / **Yes, import**.

## Select repositories modal

Opened from the row **Repositories** button, or from the nested workspace Repositories subtitle count.

- Header: selected count "N selected".
- Switch: **Selected only** - hide unselected rows.
- [Filter search](Shared-Chrome#filter-search-shared) - "Search repositories…" (same fields as the catalog: name, owner, topics, connector; `topic:` prefix).
- **Fetch** - refreshes from GitHub connectors. Shows the [loading overlay](Shared-Chrome#loading-overlay) ("Fetching repositories..." / "Fetched N repositories") with Abort. Requires at least one connector.
- Grid: checkbox (including header select-all of the filtered set), Repository, Owner, Topics (topic badges), Connector.
- Empty states: no connectors, nothing fetched yet, or no search matches.
- Rename warnings if GitHub renamed repos during fetch.
- Save requires at least one selected repository.
- Escape closes.

## Opening a workspace

Clicking the workspace **name** (not the Repositories action button) goes to `/workspaces/{id}` and swaps the sidebar to Home / Repositories / Changes / Projects / Packages / Files / Deps / Actions. The top bar then shows the workspace name. See [workspace/repositories.md](Workspace-Repositories).

## Workspace type

**Add Workspace** asks for a type. **.NET Dependency** discovers projects, calculates levels, and shows version, Update, and Push Updated. **Basic** is git only. **Calculate versions with GitVersion** applies to a .NET Dependency workspace. **GitHub Actions** turns the Actions page on or off.

The workspace name stays on this computer. A different name alone does not rewrite `graymoon.json`.

When the workspace has Features, **Remove** says that removing the workspace loses track of its Features, and stays disabled until that acknowledgement is ticked.

## Workspace repository

The workspace folder can itself be a Git repository. On Repositories its row is in the **Workspace** group. `graymoon.json` in that folder is the definition: repositories, profile, and version files. When the file and the database differ, the page offers **Write Workspace definition to disk** or **Dismiss**. Adopting an existing folder keeps `graymoon.json` and imports its `versionFiles`.
