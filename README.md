# luci-app-cf-optimize

旁路由（ImmortalWrt 25.12+）上的 Cloudflare 节点优选插件：在路由器上运行 CloudflareST 测速，测速状态在 LuCI「服务 → CF 节点优选」页面统一展示，可选推送到 Telegram。

> 本插件只做**测速与状态展示**。它不修改任何代理（Open-Box / mihomo）的配置、文件、节点或分流，也不重启代理。

## 功能

- 定时 / 手动运行 CloudflareST 延迟测速。
- 手动测速防误触开关：`manual_enabled` 默认 `0`（关闭），需在页面打开「允许手动测速」后才能手动触发测速；定时测速与 CLI 应急不受影响。
- 仅保留 LuCI「服务 → CF 节点优选」入口：配置、状态、历史与候选结果都在该页面查看（不再生成独立的静态状态页）。
- 可选把测速结果推送到 Telegram Bot。
- 可选把优选 IP 写入 `/etc/hosts`（默认关闭）。
- 直连测速：通过独立网络命名空间 + 虚拟网线接 `br-lan`，绕开代理，保证测的是真实链路。

## 目录结构

```
root/     → 对应路由器 /
htdocs/   → 对应路由器 /www/
```

## 安装

把 `root/` 与 `htdocs/` 下的文件按对应路径放到路由器上（例如 `scp`），然后：

```sh
# 注册 rpcd 插件（新增 ucode 插件必须重启 rpcd）
/etc/init.d/rpcd restart
# 刷新 LuCI 缓存
rm -rf /tmp/luci-modulecache /tmp/luci-indexcache*
# 重启 uhttpd（让 LuCI 菜单生效）
/etc/init.d/uhttpd restart
```

首次使用请在 LuCI「服务 → CF 节点优选」里配置。

## 卸载

删除以下文件即可（按需先备份配置）：

```sh
rm -f /etc/config/cf_optimize
rm -rf /root/cf_optimize /usr/share/cf_optimize
rm -f /usr/share/rpcd/ucode/cf_optimize
rm -f /usr/share/rpcd/acl.d/luci-app-cf_optimize.json
rm -f /usr/share/luci/menu.d/luci-app-cf_optimize.json
rm -f /www/luci-static/resources/view/services/cf_optimize.js
/etc/init.d/rpcd restart && /etc/init.d/uhttpd restart
```

## 安全红线（务必遵守）

- **默认只测速**：定时测速默认关闭（`enabled='0'`），手动测速开关默认关闭（`manual_enabled='0'`），默认不写 hosts（`write_hosts='0'`）。
- **不碰代理**：本插件绝不修改、不重启 Open-Box / mihomo 的任何配置、文件、节点与分流。
- **Token 只在本机**：Telegram Bot Token 只保存在 `/etc/cf_optimize.secret`（权限 0600），任何接口不回显明文、不写入 UCI、日志、状态文件或仓库。本仓库绝不含任何 Token、密码、UUID。
- **拒绝 argotunnel.com**：`hosts_domain` 硬性拒绝 `argotunnel.com` / `trycloudflare.com`，防止中断 Cloudflare Tunnel。
