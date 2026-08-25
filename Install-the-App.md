# Install the App

The GrayMoon App runs in Docker. It serves the web UI and orchestration API. It does **not** run git or touch your repository folders - that is the [Agent](Getting-Started/Install-the-Agent.md)'s job.

## Run with Docker

Default port is `8384`. Mount a volume if you want the SQLite database to survive container recreation:

```bash
docker run -d --restart unless-stopped --name graymoon -p 8384:8384 -v graymoon:/app/db jandini/graymoon:latest
```

Open http://localhost:8384 in your browser.

### Token encryption key (recommended outside local play)

Connector tokens are encrypted at rest. To set your own key, pass `TokenKey` as any password-like value (it is hashed into a key automatically). Advanced users can pass a Base64-encoded key instead:

```bash
docker run -d --restart unless-stopped --name graymoon -p 8384:8384 -v graymoon:/app/db -e TokenKey="my strong password here" jandini/graymoon:latest
```

## Update a running container

```sh
docker pull jandini/graymoon:latest && docker stop graymoon && docker rm graymoon && docker run -d --restart unless-stopped --name graymoon -p 8384:8384 -v graymoon:/app/db jandini/graymoon:latest
```

With a token key:

```sh
docker pull jandini/graymoon:latest && docker stop graymoon || true && docker rm graymoon || true && docker run -d --restart unless-stopped --name graymoon -p 8384:8384 -v graymoon:/app/db -e TokenKey="my strong password here" jandini/graymoon:latest
```

## After the App is up

1. [Install the Agent](Getting-Started/Install-the-Agent.md) on the machine where your repositories live.
2. [Add connectors](Getting-Started/Add-Connectors.md) and confirm each is **Active** with status **OK**.
3. Continue with the full [Getting started](Getting-Started.md) walkthrough.

GrayMoon Desktop (optional) is a native window around the same web UI. It adds a tray icon and a toggle to hide the top bar for more grid space. See [Layout](Layout.md#graymoon-desktop).
