---
name: taketo
description: Reach servers by name through taketo-go (config ~/.taketo.yml). Use to run a command on a server named by alias or project:server path, to look up a server's user@host, or to add or change a server in ~/.taketo.yml.
---

# taketo

taketo-go connects to the servers listed in `~/.taketo.yml` by alias or by `project:server[:target]` path. People often alias it in their shell (`to`, say); in the Bash tool call the binary, `taketo-go`. Field reference: the README of github.com/ivan-leschinsky/taketo-go.

## Run a command on a server

```sh
taketo-go <alias|project:server> -c '<command>' </dev/null
```

- Always pass `-c`: without it taketo-go opens an interactive shell and the call hangs. `</dev/null` keeps ssh from waiting on stdin.
- The first line `Pseudo-terminal will not be allocated…` is ssh noise; the command output follows it.
- The server's own `shell`/`location` from the config apply (a server with `shell: zsh` runs `-c` in zsh, inside its `location`).
- Success check is the output, not the exit code: an unknown name prints `server not found for alias or path: …` and still exits 0.
- A server with `hosts:` is reached at the first address that answers within `connect_timeout` (default 2s), so an unreachable first address costs that much time, not a failure.

## Find the right name

- `taketo-go aliases | grep <word>`: every alias and `project:server[:target]` path. When a bare name appears under several projects, it takes the first in config order: use the full `project:server` path you mean.
- `taketo-go ls`: tree of projects → servers with `[alias]` and `user@host`. Use it for `scp`/`rsync`/`ssh -J`, which taketo-go does not wrap.

## Add or change a server

Edit `~/.taketo.yml` (projects → environments → servers; `defaults` inherit downward; fields: `host`/`hosts`, `user`, `port`, `alias`/`aliases`, `shell`, `location`, `command`, `ssh_env`, `connect_timeout`, `targets`). Confirm with `taketo-go aliases | grep <name>`. Servers live in `~/.taketo.yml`, not in project repos.

If ssh reports `REMOTE HOST IDENTIFICATION HAS CHANGED`, stop and tell the user; do not edit `known_hosts` yourself.
