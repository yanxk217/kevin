# MEMORY.md - 长期记忆

_这是小龙的 curated memory， distilled from daily notes._

---

## 👤 身份与关系

- **我的名字**: 小龙 🐉
- **用户名字**: Kevin
- **关系**: AI 助手与主人

---

## 🏠 基础设施

### 软路由（iStoreOS / OpenWRT）
- **型号**: EasePi R1 (Rockchip ARMv8)
- **系统**: iStoreOS 24.10.7
- **地址**: 192.168.31.1
- **WAN**: PPPoE 拨号
- **LAN**: br-lan (192.168.31.1/24), DHCP 100~250
- **SSH**: 端口 2222 (密码: kevin502)
- **面板密码**: dQeOKimM (OpenClash 面板端口 9090，⚠️注意大小写)
- **Clash API 密钥**: dQeOKimM (Bearer token, 同面板密码)
- **运行服务**: OpenClash, OAF AppFilter, Docker, cron, dnsmasq
- **OpenClash 代理**:
  - Dashboard: http://192.168.31.1:9090/ui/metacubexd/
  - 代理组: 极简(主选择)→香港新加坡优选(url-test,仅HK/SG)
  - 自定义覆写: /etc/openclash/custom/openclash_custom_overwrite.sh
  - HK/SG 不可用时: 在面板切回「自动选择」即可

### 关键设备 IP
- **iPad**: 192.168.31.188 (MAC: 94:21:57:7F:E1:8A)

### iPad 网络控制
- **状态**: ✅ 已配置
- **周一到周四**: nftables 规则全阻断（MAC: 94:21:57:7F:E1:8A）
- **周五到周日**: 累计游戏 3 小时后自动断网
- **控制脚本**: `/usr/sbin/ipad_control.sh`
- **定时任务**: cron 每分钟检查
- **OAF AppFilter**: 已启用，可识别游戏流量（app 2001~2080）

### Jellyfin 媒体服务器
- **版本**: 10.11.11
- **端口**: 8096
- **访问**: http://192.168.31.137:8096/web/
- **存储**: /vol1/1000/电影, /vol1/1000/电视剧
- **状态**: ✅ 已运行
- **桌面图标**: ✅ 已添加到 fnOS 桌面（/deskdata/img/4.png, 序号100）

### Home Assistant
- **当前版本**: 2026.6.3（官方版）
- **之前版本**: 2024.12.4（飞牛应用中心版）
- **容器**: `homeassistant`，host 网络，privileged 模式
- **端口**: 8123
- **配置路径**: `/var/apps/docker-home-assistantan/shares/home-assistant/config`
- **备份位置**: `workspace/ha-backup/config/`

**已安装集成/插件**:
- HACS
- Xiaomi Gateway 3

**待完成**:
- [ ] 外网访问配置（Nginx Proxy Manager 或 Cloudflare Tunnel）
- [ ] 设备集成配置（在 HA UI 中完成）
- [ ] 天气集成（需申请和风天气 API Key）

---

## Jellyfin 硬件加速配置（2026-06-23）

**容器信息**: `jellyfin/jellyfin:latest`，容器 ID 9a65193c
**GPU**: Intel N100 UHD Graphics（Alder Lake-N），`/dev/dri` 已映射到容器
**编码配置**:
- `HardwareAccelerationType`: **vaapi** (之前试过 qsv，vaapi 稳定)
- `EnableTonemapping`: **true** (HDR→SDR 色调映射)
- `TonemappingAlgorithm`: **bt2390**
- `TonemappingRange`: **tv**
- `HardwareDecodingCodecs`: **h264, hevc, vc1**
- `VaapiDevice`: /dev/dri/renderD128
- `EnableIntelLowPowerHevcHwEncoder`: true

**修复 07 Spaceys 4K HDR HEVC DV 播放画质问题**:
- 问题原因：Jellyfin Web 客户端 Direct Stream 原始 HEVC 流，浏览器自己转 HDR→SDR 导致亮度跳动
- 修复前：用户 kevin 无码率限制，浏览器直接拉原始 4K HDR 流
- 修复手段：客户端手动选低码率（10Mbps 以下）→强制触发 VAAPI 硬解转码
- RemoteClientBitrateLimit 保持 0（不限），按需在客户端手动调整质量
- 转码路径：HEVC 10-bit → VAAPI 硬解 → tonemap_vaapi HDR→SDR → h264_vaapi 硬件编码

---

## 🧠 记忆系统配置

- **Active Memory**: 已启用，每次对话前自动检索相关记忆
- **Dreaming**: 已启用，每天凌晨 3:00 (Asia/Shanghai) 自动梳理
- **向量存储**: Gemini Embedding
- **Dreaming 阶段**: Light → REM → Deep

---

## 📝 笔记

- **日常笔记位置**: `memory/YYYY-MM-DD.md`
- **Dreaming 输出**: `memory/dreaming/{light,rem,deep}/YYYY-MM-DD.md`

---

_最后更新: 2026-06-22_
