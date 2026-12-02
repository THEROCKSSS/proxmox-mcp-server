# Proxmox MCP server for Hermes

A [Portable Agent Plugin](https://hermes-agent.nousresearch.com/docs) (Agent Plugins v1) package.
It contains no code: `plugin.json` describes the plugin, `mcp.json` starts the published container
over stdio, and Hermes exposes its tools as `mcp__proxmox__<tool>`.

## Install

```bash
hermes plugins install ry-ops/proxmox-mcp-server/integrations/hermes
hermes plugins enable proxmox
```

Portable packages install disabled, so the second line is required. `hermes plugins list` shows the
server and the tools it registered.

## Credentials

The package reads the same variables as the rest of this repo, from your shell or your Hermes
profile `.env`. Nothing secret is stored in the package.

```bash
export PROXMOX_HOST="192.168.1.100"      # no scheme, no port
export PROXMOX_USER="root@pam"
export PROXMOX_TOKEN_NAME="automation"
export PROXMOX_TOKEN_VALUE="your-token-value-here"
```

Optional, forwarded when set: `PROXMOX_PORT`, `PROXMOX_VERIFY_SSL`, `PROXMOX_READ_ONLY`,
`PROXMOX_NO_DESTRUCTIVE`, `PROXMOX_PROTECTED_VMIDS`, `PROXMOX_TOOLSETS`, `PROXMOX_WAIT_TIMEOUT`.
See [`.env.example`](../../.env.example) for what each one does.

## Safe by default

- `PROXMOX_READ_ONLY=true` is set by the package, so every write, power action and delete is refused
  by the server until you opt out.
- The plugin declares `trust: untrusted`, so Hermes asks before each write-capable call (tools the
  server annotates `readOnlyHint` run without a prompt) and fails closed in cron or unattended runs.
- `PROXMOX_TOOLSETS=nodes,qemu,lxc,storage` keeps the tool list — and the context it costs — small.
  The full set is 159 tools.
- The image is pinned to a version tag (`2.18.1`), not `latest`, so an install does not change under
  you.

## Enabling writes

Put your own `mcp_servers` entry in `~/.hermes/config.yaml`. A `config.yaml` server with the same
name replaces the package entry, including its read-only default and its approval gate:

```yaml
mcp_servers:
  proxmox:
    command: docker
    args:
      - run
      - -i
      - --rm
      - -e
      - PROXMOX_HOST
      - -e
      - PROXMOX_USER
      - -e
      - PROXMOX_TOKEN_NAME
      - -e
      - PROXMOX_TOKEN_VALUE
      - -e
      - PROXMOX_READ_ONLY
      - -e
      - PROXMOX_PROTECTED_VMIDS
      - ghcr.io/ry-ops/proxmox-mcp-server:2.18.1
    env:
      PROXMOX_HOST: "192.168.1.100"
      PROXMOX_USER: "root@pam"
      PROXMOX_TOKEN_NAME: "automation"
      PROXMOX_TOKEN_VALUE: "${PROXMOX_TOKEN_VALUE}"
      PROXMOX_READ_ONLY: "false"
      PROXMOX_PROTECTED_VMIDS: "100,101,9000-9010"
```

Read [`SETUP.md`](../../SETUP.md) first, and keep a token that only has the privileges you want the
agent to use.

## Running from a clone instead of the container

```yaml
mcp_servers:
  proxmox:
    command: uv
    args: ["--directory", "/absolute/path/to/proxmox-mcp-server", "run", "proxmox-mcp-server"]
    env:
      PROXMOX_HOST: "192.168.1.100"
      PROXMOX_USER: "root@pam"
      PROXMOX_TOKEN_NAME: "automation"
      PROXMOX_TOKEN_VALUE: "${PROXMOX_TOKEN_VALUE}"
```

## Requirements

- Docker, or Podman with the `docker` compatibility shim, and network access to `ghcr.io`.
- Hermes Agent with portable plugin support. Validated with Hermes Agent v0.23.5
  (`hermes plugins validate integrations/hermes`, `hermes plugins doctor integrations/hermes`).

### Running Docker or Podman somewhere other than the default socket

Hermes gives an MCP server a filtered environment, so the package forwards two optional variables to
the `docker` client when you set them: `DOCKER_HOST` and `DOCKER_CONTEXT`. With Podman on Windows,
for example:

```bash
export DOCKER_HOST="npipe:////./pipe/podman-machine-default"
```

Without either variable, `docker` uses its own default context — Docker Desktop on macOS/Windows,
`/var/run/docker.sock` on Linux.
