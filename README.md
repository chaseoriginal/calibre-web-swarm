# calibre-web-swarm

Portainer-managed stack. **Git is the source of truth**; Portainer owns the
deployment and polls this repository for changes.

| | |
|---|---|
| Portainer stack id | 26 |
| Portainer host | ore-dock-110-1 |
| Endpoint | 3 (local swarm 110-1) |
| Swarm | True |
| Live service | calibre-web-swarm_calibre-web |
| Git repo | https://github.com/chaseoriginal/calibre-web-swarm |
| Compose file | `docker-compose.yml` |
| Auto-update poll | every 900s |
| Node | `ore-dock-110-1` (pinned) |
| Port | 8083, published in host mode |
| Image | `linuxserver/calibre-web:0.6.27-ls412` (pinned) |

## The task is pinned to one node, on purpose

The config volume `calibre-web-swarm_config` is a Docker **local** scope
volume: it exists on the node that created it, not cluster-wide. It holds
`app.db` - the admin account, the settings, the shelves and bookmarks.
Port 8083 is published in host mode, so it binds on the node running the
task too. Both the data and the published port therefore belong to
`ore-dock-110-1` specifically.

The **library** is not in this stack's config volume. It lives in the
shared volume `calibre-library`, mounted here at `/books`, which the
`calibre-swarm` stack mounts at `/config/Calibre Library`. Both apps
therefore operate on one library and there is no copy step between them.
The app's `config_calibre_dir` is set to `/books` in `app.db`.

The library was rebuilt on 2026-12-04 from a legacy Calibre 1.x library on
the NAS share, which modern Calibre cannot read at all. It is on local
disk deliberately: **SQLite cannot run on that CIFS share** (byte-range
locking makes every write fail with `database is locked`), and changing
the mount options for a 125 TB share is not a decision this stack should
make. The NAS is treated as a read-only source to import from.

Full write-up: Confluence page "Calibre + Calibre-Web (110 Network)" in
the IT Space.

The constraint is `node.hostname==ore-dock-110-1`, not
`node.role==manager`. The two happen to select the same node today
because ore-dock-110-1 is the only manager in the 110 swarm - but if
another node is ever promoted, `node.role==manager` would become
ambiguous and the task could reschedule onto a node with no volume. It
would then come up perfectly healthy against an EMPTY `/config`, and the
account and settings would be silently gone. The shared `calibre-library`
volume is node-local too, so it must live on the node running BOTH this
task and the `calibre-swarm` task.

This is the same reasoning that pins `glance-swarm` and `homepage-swarm`
to the same node.

## Files

- `docker-compose.yml` - the deployed compose. It is **derived from the live
  service spec**, not from Portainer's stored copy, so that the redeploy
  triggered by auto-update is a no-op: the same named volumes (by exact
  name), the same binds, and the same environment values.

  Named volumes are declared with an explicit `name:` on purpose. Docker
  Swarm prefixes a plain named volume with the stack name
  (`beets-swarm` + `config` becomes `beets-swarm_config`), so declaring
  `beets-swarm_beets.config` would mount a brand new EMPTY volume on
  redeploy and the service would come up healthy with no data.

- `.env.example` - the variable names Portainer substitutes, values
  redacted. The real values live in the Portainer stack environment and are
  deliberately NOT committed.

## How a change is deployed

1. Edit `docker-compose.yml` and push to `main`.
2. Portainer polls the repo and redeploys automatically.

## Verifying a deployment

```bash
docker service ls --filter name=calibre-web-swarm_calibre-web
docker service inspect calibre-web-swarm_calibre-web --format '{{json .Spec.TaskTemplate.ContainerSpec.Mounts}}'
```

A healthy stack shows `1/1` and the same volume names as before.
