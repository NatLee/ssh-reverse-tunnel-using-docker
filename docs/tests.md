[Back to the README](../README.md)

# Tests

```bash
tests/e2e.sh
```

builds two "machines" with their own Docker (outside server and inside
machine), a NAT router, a laptop and another inside host, all on separate
Docker networks with the addresses used in these docs. It installs both ends,
logs in from the laptop through the tunnel, and reaches the other inside host.
It checks that the tunnel key gets no shell, no `sudo`, no other port and no
`ssh -W` hop on the outside server, and that a key added by an older version
gets its limits. It recreates and restarts the containers, runs both installs
again on a terminal, then uninstalls both ends and checks that no container,
network, image or file is left. CI runs it, plus ShellCheck, on every pull
request and on main.
