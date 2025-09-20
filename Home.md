# Touitomamout wiki

Welcome to the Touitomamout wiki!

## Get started

### Installation

Run with docker (recommended):
```yml
services:
  touitomamout:
    container_name: "touitomamout"
    image: ghcr.io/yamada-sexta/touitomamout-next:latest
    restart: unless-stopped
    env_file: ".env"
    environment:
      - STORAGE_DIR=/data
    volumes:
      - ./data:/data
```


Install on the system
```bash
bun ci
```

### Local Development

```bash
bun --watch ./src/index.ts
```

This command starts a local development server and opens up a browser window. Most changes are reflected live without having to restart the server.
