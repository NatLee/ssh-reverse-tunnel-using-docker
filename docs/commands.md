[Back to the README](../README.md)

# Commands and settings

## Commands

The role (`client` or `server`) can be left out after install, which saves it
in `.env`.

| Command | What it does |
| --- | --- |
| `./tunnel.sh install client\|server` | Set up this end (see the [install guide](install.md#install)). |
| `./tunnel.sh uninstall [client\|server]` | Remove this end (see [uninstall](install.md#uninstall)). |
| `./tunnel.sh start [role] [--foreground]` | Start in the background, or attached like the old `run-*.sh`. |
| `./tunnel.sh stop [role]` | Stop the container. |
| `./tunnel.sh status [role]` | Show the containers and how to connect. |
| `./tunnel.sh logs [role] [-f ...]` | `docker compose logs` for this end. |
| `./tunnel.sh keygen [role]` | Make new keys. Asks first if keys exist (`--yes` skips). |
| `./tunnel.sh pubkey` | Print the tunnel public key of this inside machine. |
| `./tunnel.sh authorize [--tunnel-port P] KEY\|FILE\|-` | Outside server: accept an inside machine's tunnel key, for its tunnel port only (default from `.env`). |
| `./tunnel.sh copy-key` | Put the tunnel key on a [plain SSH server](install.md#a-plain-ssh-server) with ssh-copy-id. |
| `./tunnel.sh connect-outside` | Check that the outside server accepts the tunnel key. |
| `./tunnel.sh shell` | Open a shell in the inside container. |

## Settings (.env)

`install` writes `.env` for you. `.env.example` lists every setting with its
default.

| Setting | Used by | What it is |
| --- | --- | --- |
| `TUNNEL_ROLE` | tunnel.sh | `client` or `server`, set by install |
| `REVERSE_SERVER_HOST` | client | address of the outside server (domain or IP) |
| `REVERSE_SERVER_SSH_PORT` | both | SSH port of the outside server |
| `REVERSE_SERVER_USER_NAME` | client | user name on the outside server |
| `REVERSE_TUNNEL_SSH_PORT` | both | port on the outside server that leads back |
| `USER_NAME` | both | server: who the inside machines log in as; client: who you log in as |
| `USER_PASSWORD` | client | sudo password inside the inside container, random by default |
| `PUID`, `PGID` | both | uid/gid of the container user, your own by default |
| `TZ` | both | time zone of the containers |
| `OPENSSH_IMAGE` | both | the image, e.g. pin a version tag here |

To run several tunnels through one outside server, give each inside machine its
own tunnel port, add a `ports:` line for it in `docker-compose.server.yml`, and
accept its key for that port:

```bash
./tunnel.sh authorize --tunnel-port 23000 'ssh-rsa AAAA... reverse-tunnel@second-machine'
```

## Coming from the old scripts

The five scripts still work and print the new command. They only call
`tunnel.sh` and will go away in a later release.

| Old | New |
| --- | --- |
| `bash ./keygen.sh` | `./tunnel.sh keygen client` |
| `bash ./keygen-server.sh` | `./tunnel.sh keygen server` |
| `bash ./run-client.sh` | `./tunnel.sh start client --foreground` |
| `bash ./run-server.sh` | `./tunnel.sh start server --foreground` |
| `bash ./connect-outside-use-client-key.sh` | `./tunnel.sh connect-outside` |
| `echo $(cat ./src/root_ssh_key/id_rsa.pub)` | `./tunnel.sh pubkey` |
| `ssh-copy-id ... -i ./src/root_ssh_key/id_rsa` | `./tunnel.sh copy-key` |
| `docker exec -it reverse-inside-tunnel /bin/bash` | `./tunnel.sh shell` |

Your keys stay where they were, so the outside server keeps accepting them.
`./tunnel.sh start` adds the new settings to an old `.env` (a random
`USER_PASSWORD` instead of the old fixed `1234`, your uid/gid, `TZ`,
`OPENSSH_IMAGE`). A container started by the old scripts is replaced the first
time you start the new one.

On the outside server, two things changed in November 2026:

- Tunnel keys only open their tunnel now. Keys accepted by an older version sit
  in `src/server-config/root_ssh_key/authorized_keys` without limits. The next
  `./tunnel.sh start server`, `install server` or `authorize` (and so also
  `bash ./run-server.sh`) adds the limits for `REVERSE_TUNNEL_SSH_PORT` and
  lists each key it changed. Run one of them once after updating. Running
  tunnels keep working. If another inside machine uses a different port, accept
  its key again with `authorize --tunnel-port`.
- Nobody gets a shell or `sudo` on the outside server any more, so
  `./tunnel.sh connect-outside` (the old `connect-outside-use-client-key.sh`)
  only checks that the key is accepted. To look inside the server container,
  use `docker exec -it reverse-outside-server bash` on the server itself.
