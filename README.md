<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/NatLee/ssh-reverse-tunnel-using-docker/main/docs/images/hero-dark.png">
    <img src="https://raw.githubusercontent.com/NatLee/ssh-reverse-tunnel-using-docker/main/docs/images/hero-light.png" alt="SSH Reverse Tunnel using Docker: the inside machine behind NAT (container reverse-inside-tunnel) dials out to the outside server (container reverse-outside-server, SSH on port 22222) with autossh ssh -R *:22224:localhost:2222. Your computer then runs ssh -p 22224 against the outside server and lands on the inside machine's sshd. Set up with ./tunnel.sh install server and ./tunnel.sh install client, remove with ./tunnel.sh uninstall.">
  </picture>
</p>

<p align="center">
  <a href="https://github.com/NatLee/ssh-reverse-tunnel-using-docker/actions/workflows/ci.yml"><img src="https://github.com/NatLee/ssh-reverse-tunnel-using-docker/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/Docker%20Compose-2.24%2B-2496ED?logo=docker&logoColor=white" alt="Docker Compose 2.24+">
  <img src="https://img.shields.io/badge/image-linuxserver%2Fopenssh--server-555" alt="Image: linuxserver/openssh-server">
  <a href="https://github.com/NatLee/ssh-reverse-tunnel-using-docker/blob/main/LICENSE"><img src="https://img.shields.io/github/license/NatLee/ssh-reverse-tunnel-using-docker" alt="License: MIT"></a>
</p>

> You can explore a more convenient option on [Telepy](https://github.com/NatLee/telepy).

Reach a machine that sits behind NAT or a firewall, over plain SSH. The inside machine runs a small SSH server in Docker and keeps an outgoing connection open to an outside server you control, for example any VPS with a public address. The outside server opens a port that leads back through that connection, so `ssh -p 22224 user@your-server` lands on the inside machine.

Nothing on the inside network has to accept a connection from the internet.

## Why this one

- **One command per end.** The installer asks a few questions, makes the keys, starts the container and proves the tunnel works.
- **Comes back by itself.** autossh starts the connection again whenever it drops.
- **A stolen key opens one port, nothing else.** On the outside server the tunnel key gets no shell, no `sudo` and no hop to other hosts.
- **Keys only.** Password login and root login are off on both ends.
- **Works without questions too.** Every question has an option and an environment variable, for scripts and automation.
- **Leaves cleanly.** Uninstall can put the folder back exactly as you cloned it.

## How it works

```mermaid
flowchart LR
    you["Your computer"]
    subgraph outsidenet["Outside server: public address, e.g. 203.0.113.10"]
        server["reverse-outside-server<br/>:22222 SSH for the inside machine<br/>:22224 tunnel port"]
    end
    subgraph insidenet["Inside network, behind NAT"]
        client["reverse-inside-tunnel<br/>sshd :2222 + autossh"]
        other["other machines<br/>e.g. 192.168.50.20"]
    end
    client -->|"1: dials out, ssh -R *:22224:localhost:2222"| server
    you -->|"2: ssh -p 22224"| server
    server -.->|"3: back through the tunnel"| client
    client -.->|"4: hop on, ssh -L"| other
```

1. The inside container logs in to the outside server on port 22222 with its
   tunnel key and asks it to open port 22224 (`ssh -R`). autossh starts that
   connection again whenever it drops.
2. You connect to port 22224 on the outside server.
3. The outside server hands the connection back through the tunnel to the
   inside container's sshd. You log in there with the login key.
4. From the inside container you can reach the other machines on the inside
   network, for example with `ssh -L`.

Both ends run the [linuxserver/openssh-server](https://docs.linuxserver.io/images/docker-openssh-server)
image. `tunnel.sh` keeps the settings in `.env` and the keys under `src/`.

## Quick start

You need Docker with Compose 2.24 or newer, bash and the OpenSSH client on both machines, and TCP ports 22222 and 22224 open on the outside server.

Get the repo on both machines:

```bash
git clone https://github.com/NatLee/ssh-reverse-tunnel-using-docker.git
cd ssh-reverse-tunnel-using-docker
```

Then one command on each end. The client install shows you a key and the `./tunnel.sh authorize` command to run on the server with it:

```bash
./tunnel.sh install server   # on the outside server
./tunnel.sh install client   # on the inside machine
```

Copy the login key `src/user_ssh_key/id_rsa` from the inside machine to your computer as `~/.ssh/inside-tunnel_id_rsa` (`chmod 600`), and connect:

```bash
ssh -p 22224 -i ~/.ssh/inside-tunnel_id_rsa user@203.0.113.10
```

The [install guide](docs/install.md#install) walks through every question. When you are done, `./tunnel.sh uninstall` removes either end.

> [!NOTE]
> Port 22224 on the outside server is open to the internet and leads to the inside machine's SSH server. Anyone can knock, but only your login keys get in. Read the [security notes](docs/security-and-troubleshooting.md#security-notes) before you rely on it.

## Documentation

| Document | What's in it |
| --- | --- |
| [Install guide](docs/install.md) | Requirements, each step, a plain SSH server as the outside end, automation, uninstall, Windows |
| [Commands and settings](docs/commands.md) | Every `tunnel.sh` command, `.env`, several tunnels, coming from the old scripts |
| [Security and troubleshooting](docs/security-and-troubleshooting.md) | What each key can do, and what the scary-looking messages mean |
| [Tests](docs/tests.md) | What the end-to-end test builds and checks |

## License

[MIT](LICENSE) © 2023 Nat Lee
