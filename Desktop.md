# Desktop

Desktop is the Windows shell. It starts GrayMoon.App as a child process on `http://127.0.0.1:8384` and shows the UI in its own window. It does not connect to a Docker App. The browser App is the same product without the shell actions below.

## Window and tray

Closing the window hides Desktop to the tray. **Exit** on the tray or the title-bar system menu stops Desktop and the App. One Desktop runs per Windows user.

## Check for updates

Desktop checks at startup and from **Check for updates...** in the title-bar system menu and the tray. You see **Checking for updates...**, then **No updates available.** or **The update server did not respond. Try again later.** An update asks **Update now** or **Not now**, then **Stopping GrayMoon...** and **Applying update...**. An installed app stays on the channel it was built for.

## About

**About** shows **All repos moving together.**, **Free for personal use.**, and **Commercial use requires a license.** The first run opens About.

## Worker update

When the Worker does not match the App, Desktop can show **The GrayMoon Worker needs an update.** with **Not now**, **Update now**, and **Always update the Worker automatically**.

## Open in

**Open in** starts Cursor, VS Code, Visual Studio, Claude CLI, Codex CLI, Terminal, or Explorer. A toast such as **Starting Cursor...** is shown and that tool's button stays disabled until the toast closes. The menu is hidden in a browser tab. A pin on the bar beside the selector remembers a tool. Using a tool does not pin it.

## Install All and Restart

**Install All** installs the .NET SDK, Git, GitVersion, Claude, Codex, and Cursor Agent, then restarts the Worker. **Restart** on the Worker Host tab restarts the Worker so it can find an AI agent that was just installed.
