# Tunnel ops notes (VPS reverse SSH for dell)

These notes capture the working setup and pitfalls from the last successful run so a new Codex session can reuse the same channel without breaking it.

## Working setup (current state)
- SSHD listens on ports 22 and 443 (socket-activated), and includes drop-ins from `/etc/ssh/sshd_config.d/*.conf`.
- A dedicated `tunnel` user exists for reverse SSH only.
- Drop-in file used: `/etc/ssh/sshd_config.d/00-tunnel-forwarding.conf`.
- Only allow reverse forwarding to localhost: `PermitListen 127.0.0.1:2222` and `GatewayPorts no`.
- Hardening for `tunnel` user: no X11, no agent, no TTY, no stream local forwarding.

Expected contents for `/etc/ssh/sshd_config.d/00-tunnel-forwarding.conf`:
```
GatewayPorts no

Match User tunnel
    AllowTcpForwarding remote
    PermitListen 127.0.0.1:2222
    X11Forwarding no
    AllowAgentForwarding no
    PermitTTY no
    AllowStreamLocalForwarding no
```

## Dell reverse tunnel command (from dell)
Prefer port 443 (fallback 22):
```
ssh -p 443 -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:2222:localhost:22 tunnel@<VPS_IP_or_domain>
```

## Surface access pattern
Use ProxyJump to VPS, then hop to the reverse tunnel endpoint:
```
ssh -J <user>@<VPS_IP_or_domain> -p 2222 localhost
```

## Safety rules (do not skip)
1) "Probe before change": capture current sshd ports, include paths, and tunnel user status.
   - `sudo ss -ltnp | grep -E 'sshd|:22|:443' || true`
   - `sudo sshd -T | head -n 30`
   - `sudo grep -R "^[[:space:]]*Include" -n /etc/ssh/sshd_config || true`
   - `ls -la /etc/ssh/sshd_config.d 2>/dev/null || true`
   - `sudo ss -ltnp | grep ':2222' || true`
   - `id tunnel || true`
2) Always back up files before editing, and show a diff after:
   - `cp -a <file> <file>.bak.$(date +%Y%m%d_%H%M%S)`
   - `diff -u <bak> <file>`
3) Avoid breaking existing services (HTTPS/PG). Keep changes limited to sshd drop-in and tunnel user only.

## Authorized_keys handling (important pitfall)
- Do NOT use a non-sudo `test -f` on `/home/tunnel/.ssh/authorized_keys` because the directory is 700 and will return false.
- This can cause the file to be re-created as empty, wiping keys.
- Correct pattern:
  - `sudo install -d -m 700 -o tunnel -g tunnel /home/tunnel/.ssh`
  - `if ! sudo test -f /home/tunnel/.ssh/authorized_keys; then sudo install -m 600 -o tunnel -g tunnel /dev/null /home/tunnel/.ssh/authorized_keys; fi`
  - Always back up first: `sudo cp -a /home/tunnel/.ssh/authorized_keys /home/tunnel/.ssh/authorized_keys.bak.$(date +%Y%m%d_%H%M%S)`
  - Show only limited output: `sudo wc -l` and `sudo head -n 3`.

## Validation steps
- `sudo sshd -t`
- `sudo systemctl restart ssh || sudo systemctl restart sshd`
- `sudo systemctl --no-pager --full status ssh || sudo systemctl --no-pager --full status sshd`
- If systemd warns about drop-ins changing, run `sudo systemctl daemon-reload`.

## Non-goals / do-not-change
- Do not open reverse tunnel ports to public (`GatewayPorts no` is required).
- Do not expand `PermitListen` beyond `127.0.0.1:2222` unless explicitly requested.
