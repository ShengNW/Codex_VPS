# Surface → VPS → Dell 反向隧道操作手册

本文件总结当前可用方案与注意事项，便于新开的 Codex 或人工操作时快速上手、少走弯路。

## 背景与目标
- VPS 作为中转，提供公网入口 `22/443`（socket activation）。
- `tunnel` 用户已用于 Dell 现网隧道，监听 `127.0.0.1:2222`。
- 新增 `tunnel_surface` 用户，用于 Surface 反向隧道，监听 `127.0.0.1:2223`。
- **原则**：最小改动、可回滚、不影响现网（网站/PG/现有隧道）。

## 拓扑结构
```mermaid
flowchart LR
  Surface((Surface)) -- "SSH -R 127.0.0.1:2223:localhost:22" --> VPS[(VPS)]
  Dell((Dell)) -- "SSH -R 127.0.0.1:2222:localhost:22" --> VPS

  VPS -- "ProxyJump" --> Local2222[(127.0.0.1:2222)]
  VPS -- "ProxyJump" --> Local2223[(127.0.0.1:2223)]

  Local2222 --> Dell
  Local2223 --> Surface
```

## 核心配置要点
- SSHD 监听 `22/443`（systemd socket activation）。
- `GatewayPorts no`（禁止公网暴露反向端口）。
- `PermitListen` 只允许回环地址。

**新增 drop-in**：`/etc/ssh/sshd_config.d/02-tunnel-surface.conf`
```
Match User tunnel_surface
    AllowTcpForwarding remote
    PermitListen 127.0.0.1:2223
    X11Forwarding no
    AllowAgentForwarding no
    AllowStreamLocalForwarding no
```

## Key 管理与坑点
- `authorized_keys` 目录权限严格，**不能用非 sudo 的 `test -f` 检查**。
- 备份必须先行，再写入。
- 不输出 key 全文，只输出 **条数 + 指纹**。

示例（安全写法）：
```bash
sudo install -d -m 700 -o tunnel_surface -g tunnel_surface /home/tunnel_surface/.ssh
if ! sudo test -f /home/tunnel_surface/.ssh/authorized_keys; then
  sudo install -m 600 -o tunnel_surface -g tunnel_surface /dev/null /home/tunnel_surface/.ssh/authorized_keys
fi
sudo cp -a /home/tunnel_surface/.ssh/authorized_keys \
  /home/tunnel_surface/.ssh/authorized_keys.bak.$(date +%Y%m%d_%H%M%S)

# 追加公钥（去重）
if ! sudo grep -Fq "$PUB" /home/tunnel_surface/.ssh/authorized_keys; then
  echo "$PUB" | sudo tee -a /home/tunnel_surface/.ssh/authorized_keys >/dev/null
fi

sudo chown tunnel_surface:tunnel_surface /home/tunnel_surface/.ssh/authorized_keys
sudo chmod 600 /home/tunnel_surface/.ssh/authorized_keys

sudo wc -l /home/tunnel_surface/.ssh/authorized_keys
sudo ssh-keygen -lf /home/tunnel_surface/.ssh/authorized_keys | tail -n 3
```

## 连接命令
### Surface → VPS（新隧道）
```bash
ssh -p 443 -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:2223:localhost:22 tunnel_surface@<VPS_IP_or_domain>
```

### Dell → VPS（现有隧道）
```bash
ssh -p 443 -N -o ExitOnForwardFailure=yes -o ServerAliveInterval=30 -o ServerAliveCountMax=3 \
  -R 127.0.0.1:2222:localhost:22 tunnel@<VPS_IP_or_domain>
```

### 访问路径（从本地跳转）
```bash
ssh -J <user>@<VPS_IP_or_domain> -p 2222 localhost   # 进 Dell
ssh -J <user>@<VPS_IP_or_domain> -p 2223 localhost   # 进 Surface
```

## 验证清单（只读）
```bash
sudo sshd -t
sudo sshd -T -C user=tunnel_surface,host=localhost,addr=127.0.0.1 | \
  grep -E 'allowtcpforwarding|permitlisten|x11forwarding|allowagentforwarding|permittty|allowstreamlocalforwarding'

sudo ss -ltnp | grep -E ':22|:443|:80|:5432|:2222|:2223' || true
sudo wc -l /home/tunnel_surface/.ssh/authorized_keys
sudo ssh-keygen -lf /home/tunnel_surface/.ssh/authorized_keys | tail -n 3
```

## 回滚策略（最小化）
- 删除或恢复 ` /etc/ssh/sshd_config.d/02-tunnel-surface.conf` 备份。
- 恢复 ` /home/tunnel_surface/.ssh/authorized_keys` 备份。
- 若用户是新增：`sudo userdel -r tunnel_surface`。
- 之后 `sudo sshd -t` 并 `sudo systemctl reload ssh`。

## 常见问题
1. **为何不开放公网 2223？**
   - 反向隧道出口应绑定回环避免暴露。
2. **为何要专用用户？**
   - 隧道隔离，便于独立控制与审计。
3. **为什么用 443？**
   - 兼容受限网络环境，常规放行。

## 快速状态检查
```bash
sudo ss -ltnp | grep -E ':2222|:2223' || true
sudo ss -tnp | grep ssh || true
ps -ef | grep -E 'ssh.*-R|autossh' | grep -v grep || true
```
