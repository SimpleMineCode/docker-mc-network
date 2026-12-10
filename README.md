# Minecraft Network (Velocity + Paper)

Docker Compose setup with a Velocity proxy and one or more Paper servers.

## Prerequisites

Copy the `.env.example` file to `.env`. On linux systems you can do that with the following command:

```BASH
cp .env.example .env
```

Open the `.env` and adjust settings if you wish.

## Adding a new server

Example: a server called `tower-defense`.

### 1. Add the service to `compose.yaml`

Copy an existing server block and change the name, memory and volume path:

```yaml
  tower-defense:
    <<: *paper
    environment:
      <<: *paper-env
      MEMORY: 6G
    volumes:
      - ./servers/tower-defense:/data
```

Make sure it sits under `services:` and is indented like the other servers.

### 2. Start it once

```bash
docker compose up -d tower-defense
docker compose logs -f tower-defense
```

Wait until you see `Done`, then stop following the logs with `Ctrl+C`.
This generates the config files.

### 3. Connect it to Velocity

Print the forwarding secret:

```bash
cat velocity/forwarding.secret
```

Open `servers/tower-defense/config/paper-global.yml`, find the `proxies` section
and set:

```yaml
proxies:
  velocity:
    enabled: true
    online-mode: true
    secret: "<paste the secret here>"
```

### 4. Register it in Velocity

Open `velocity/velocity.toml` and add the server under `[servers]`.
The hostname is the service name from `compose.yaml`:

```toml
[servers]
lobby = "lobby:25565"
tower-defense = "tower-defense:25565"

try = ["lobby"]
```

### 5. Restart

```bash
docker compose restart tower-defense velocity
```

Players can now switch with `/server tower-defense`.
