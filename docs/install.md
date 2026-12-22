[Back to the README](../README.md)

# Install guide

## What you need

- Docker with Compose 2.24 or newer (`docker compose version`), usable by your
  user (the `docker` group) or with `sudo`.
- bash and the OpenSSH client (`ssh`, `ssh-keygen`). Linux and macOS have them;
  on Windows use [WSL 2](#windows).
- An outside server with a public address and two open TCP ports: 22222 (the
  inside machine connects) and 22224 (you connect). Both can be changed.

CI tests everything on Linux. The script also avoids anything newer than the
bash 3.2 of macOS, but nobody has tried it on a Mac yet.

## Install

Get the repo on both machines:

```bash
git clone https://github.com/NatLee/ssh-reverse-tunnel-using-docker.git
cd ssh-reverse-tunnel-using-docker
```

No git? `curl -fsSL https://github.com/NatLee/ssh-reverse-tunnel-using-docker/archive/refs/heads/main.tar.gz | tar xz`
gives you the same files in `ssh-reverse-tunnel-using-docker-main/`. There is
no `curl ... | bash` installer on purpose: `tunnel.sh` needs the compose files
and the sshd settings next to it anyway, and piping a download into bash runs
code you have not seen (half of it, if the download breaks).

```mermaid
sequenceDiagram
    actor You
    participant S as Outside server
    participant I as Inside machine
    You->>S: ./tunnel.sh install server
    Note over S: asks ports and user, makes host keys,<br/>starts reverse-outside-server
    You->>I: ./tunnel.sh install client
    Note over I: asks server address, ports, users,<br/>makes the tunnel and login keys
    I-->>You: tunnel key + the authorize command
    You->>S: ./tunnel.sh authorize 'ssh-rsa AAAA... reverse-tunnel@inside'
    You->>I: press Enter
    I->>S: check that the tunnel key is accepted (no shell, you confirm the host key)
    Note over I: starts reverse-inside-tunnel (autossh)
    I->>S: logs in to itself through port 22224
    I-->>You: ssh command, ~/.ssh/config entry, known_hosts lines
```

### 1. On the outside server

```bash
./tunnel.sh install server
```

It checks Docker, then asks three things. Enter keeps the value in brackets:

```text
  SSH port of this server (the inside machines connect to it) [22222]:
  Tunnel port (you connect to it to reach the inside machine) [22224]:
  User name the inside machines log in as [user]:
```

It makes the host keys, starts the container `reverse-outside-server`, and
prints the host key fingerprints plus the command to run on the inside machine.
It also offers to take the inside machine's tunnel key right away; press Enter
to add it later. Open both ports in the server's firewall.

### 2. On the inside machine

```bash
./tunnel.sh install client
```

It asks for the outside server's address, its two ports and the user names,
makes the keys and shows the tunnel key together with the command for the
outside server:

```bash
./tunnel.sh authorize 'ssh-rsa AAAA... reverse-tunnel@inside'
```

Run that on the outside server, then press Enter on the inside machine.
`authorize` lets the key open port 22224 and nothing else: no shell, no other
port (see [Security notes](security-and-troubleshooting.md#security-notes)). The installer then checks that
the outside server accepts the key. The key has no shell there, so this check
runs nothing on the server. The first time, ssh shows the server's host key, so
compare it with the fingerprints from step 1 and type `yes`. Then it starts
`reverse-inside-tunnel`, logs in to itself through port 22224 to prove the
tunnel works, and prints what you need on your computer.

#### A plain SSH server

If your outside server is a plain SSH server instead of this repo, install
prints the line to add to `~/.ssh/authorized_keys` there. The options in front
of the key limit it to the tunnel, the same way `authorize` does:

```text
restrict,port-forwarding,permitlisten="*:22224",command="echo 'This key only opens a reverse tunnel. There is no shell on this server.' >&2; exit 1" ssh-rsa AAAA... reverse-tunnel@inside
```

"copy it now with ssh-copy-id" in the install menu adds the same line for you,
if you can log in there with a password or another key. That server's sshd
needs `GatewayPorts clientspecified` (or `yes`), otherwise the tunnel port
only listens on its localhost, and `AllowTcpForwarding` set to `remote` or
`yes`.

### 3. On your computer

Copy the login key `src/user_ssh_key/id_rsa` from the inside machine to your
computer, for example as `~/.ssh/inside-tunnel_id_rsa`, and keep it private
(`chmod 600`). Then:

```bash
ssh -p 22224 -i ~/.ssh/inside-tunnel_id_rsa user@203.0.113.10
```

Or put the entry that install printed into `~/.ssh/config` and just run
`ssh inside-tunnel`:

```text
Host inside-tunnel
    HostName 203.0.113.10
    Port 22224
    User user
    IdentityFile ~/.ssh/inside-tunnel_id_rsa
```

Install also prints `known_hosts` lines for the inside container's host keys.
Add them to `~/.ssh/known_hosts` on your computer, and ssh can tell that it
really reached your inside machine, even the first time.

To reach another machine on the inside network, forward a port through the
inside container. This opens the web page of `192.168.50.20` at
http://localhost:8080 on your computer:

```bash
ssh -f -N -L 8080:192.168.50.20:80 inside-tunnel
```

## Without questions (automation)

Every question has an option and an environment variable with the same name as
the `.env` setting. `--yes` (or running without a terminal) turns the questions
off; then options win over environment variables, which win over `.env`, which
wins over the defaults in `.env.example`.

| Option | Setting | Default |
| --- | --- | --- |
| `--server-host` | `REVERSE_SERVER_HOST` | none, the client needs it |
| `--server-port` | `REVERSE_SERVER_SSH_PORT` | `22222` |
| `--server-user` | `REVERSE_SERVER_USER_NAME` | `user` |
| `--tunnel-port` | `REVERSE_TUNNEL_SSH_PORT` | `22224` |
| `--user` | `USER_NAME` | `user` |
| `--authorize-key KEY_OR_FILE` | server: accept this tunnel key (repeatable) | |
| `--copy-key` | client: run ssh-copy-id instead of asking | |

When nobody is there to press Enter, make the tunnel key first, so the server
can accept it before the client starts:

```bash
# inside machine: make the keys, then copy ~/tunnel.pub to the outside server
./tunnel.sh keygen client
./tunnel.sh pubkey > ~/tunnel.pub

# outside server
./tunnel.sh install server --yes --authorize-key ~/tunnel.pub

# inside machine
./tunnel.sh install client --yes --server-host 203.0.113.10
```

Running install again is safe. It keeps the keys, shows the current settings as
the defaults and restarts the container only if something changed.

## Uninstall

```bash
./tunnel.sh uninstall
```

This always stops and removes the containers and their network. On a terminal
it then asks whether to remove more, lists everything it is about to remove,
and waits for a yes. You can also say it up front:

| Option | Also removes | Can be undone? |
| --- | --- | --- |
| (none) | only the containers and the network | yes: `./tunnel.sh start` |
| `--images` | the openssh-server image | yes: it is pulled again |
| `--keys` | the keys in `src/` (tunnel, login, host keys, `known_hosts`, `authorized_keys`) | no |
| `--env` | `.env` | no |
| `--logs` | `logs/` | no |
| `--all` | all of the above | no |

Without a terminal, uninstall refuses to delete files unless you add `--yes`:

```bash
./tunnel.sh uninstall --all --yes
```

After `--all`, the folder is exactly as you cloned it; delete it when you like.
If you delete an inside machine's keys, the outside server still accepts the
old tunnel key. Uninstall reminds you to remove its line from
`src/server-config/root_ssh_key/authorized_keys` on the server.

## Windows

Use WSL 2:

1. Install WSL with Ubuntu (`wsl --install` in PowerShell) and Docker Desktop
   with "Use the WSL 2 based engine" and WSL integration for Ubuntu turned on,
   or Docker Engine inside Ubuntu.
2. Open Ubuntu and clone the repo into your Linux home (`~`), not under
   `/mnt/c`. Windows folders cannot hold the 600 permissions ssh insists on.
3. Run `./tunnel.sh install client` (or `server`) there, as above.

The repo keeps LF line endings (`.gitattributes`), so a clone made with Git for
Windows does not break the scripts. To connect from Windows itself, the
built-in OpenSSH client works in PowerShell:
`ssh -p 22224 -i $HOME\.ssh\inside-tunnel_id_rsa user@203.0.113.10`.
If it complains that the key file's permissions are too open, remove every
other user from the file's security settings.
