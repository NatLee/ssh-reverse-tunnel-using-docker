[Back to the README](../README.md)

# Security and troubleshooting

## Security notes

- Login is by key only. Password login and root login are off on both ends;
  check with the `sshd -T` command at the top of `src/sshd_config.d/tunnel.conf`.
- The keys never leave your machines: `.gitignore` covers every key folder,
  `.env` and `logs/`. Private keys are created with mode 600.
- autossh remembers the outside server's host key the first time (after you
  confirmed it during install) and refuses a different one later. The old
  setup accepted any host key.
- Port 22224 on the outside server is open to the internet and leads to the
  inside container's sshd. Anyone can knock, but only your login keys get in.
- On the outside server, a tunnel key can open its own tunnel port and nothing
  else. If an inside machine and its key get stolen, the thief still gets no
  shell, no `sudo`, no other port and no hop to other hosts from there.
  - `authorize` writes each key with `restrict,port-forwarding,permitlisten="*:<port>"`
    and a command that only prints a refusal.
  - The server's sshd backs this up for every key, also one added by hand:
    `ForceCommand` (no shell, no command), `AllowTcpForwarding remote` (only
    `ssh -R`), no agent, X11 or terminal. See
    `src/server-config/sshd_config.d/tunnel.conf`.
  - The server container gives its user no `sudo` (`SUDO_ACCESS=false`).
- The outside server uses `GatewayPorts clientspecified`, so a tunnel only
  listens where the client asks for it.
- Inside, the container user has `sudo`, and it asks for `USER_PASSWORD`
  (random, in `.env`).

## Troubleshooting

- **The tunnel check failed.** Is the tunnel key accepted on the outside
  server (`./tunnel.sh connect-outside` tells you)? Is port 22224 open in
  its firewall? `./tunnel.sh logs -f` shows what autossh says. autossh keeps
  trying, so the tunnel comes up as soon as the problem is fixed.
- **"REMOTE HOST IDENTIFICATION HAS CHANGED" in the logs** after you rebuilt
  the outside server: if you expected that, forget the old key with
  `ssh-keygen -R "[203.0.113.10]:22222" -f src/root_ssh_key/known_hosts`, then
  `./tunnel.sh start`.
- **"Permissions could not be set ... read-only"** in the container logs is
  expected. The sshd settings are mounted read-only, so the image cannot change
  them.
- **A banner says the custom scripts are not owned by root.** Also expected:
  the inside container runs `src/custom_scripts` from your checkout, which
  belongs to you.
- **sudo inside the inside container asks for a password.** It is
  `USER_PASSWORD` in `.env`.
- **"This server only opens reverse tunnels" when you ssh to the outside
  server.** That is the tunnel key doing its job. Manage the outside server
  from its own console, or with `docker exec` there.
