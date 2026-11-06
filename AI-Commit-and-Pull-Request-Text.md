# AI commit and pull request text

Claude, Codex, or Cursor Agent, installed on the host, can write the commit message and the pull request text. A provider that is not installed is omitted from the control. The pinned provider is a gray pin, remembered for this workspace on this machine.

## Commit message

On Changes the control is **Commit Staged** or **Commit All**, then the provider, then a chevron. **Generate commit message** starts ticked, so Commit All writes the message first when the box is empty. **Push committed** starts unticked. Clicking the provider name only fills the box.

## Pull request text

**New Pull Request** has **Write the title and description** for the same provider. One title and one Markdown description are used for every pull request in the dialog. The text is built from the branch's commit subjects.

## When it fails

A failure stays in the AI control. Commit and Create still work. If Cursor returns a valid result and the CLI then exits nonzero, the text is kept and an amber warning is shown.

## What is stored

The provider list and optional model live in `graymoon.json` under `ai`. The pinned provider stays in the local database, not in that file.
