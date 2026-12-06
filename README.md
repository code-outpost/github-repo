# NetScan Pro · 局域网设备扫描工具

一个**离线可用、绿色免安装**的局域网 IP / 设备扫描工具：扫出网段里所有在线设备，
识别类型（摄像头 / 路由器 / 打印机 / NAS / 交换机 / PC）、MAC 与厂商、开放端口、
主机名与工作组，并支持收藏、导出、网段网格可视化、WoL 网络唤醒、路由追踪。

> 官网落地页：<https://code-outpost.github.io/github-repo/>
> 仓库：<https://github.com/code-outpost/github-repo>
> 作者：BY 小阿健

---

## 下载

最新版本：**[Releases → v5.1.18](https://github.com/code-outpost/github-repo/releases/tag/v5.1.18)**
（点击下面的文件名即可直接下载，无需安装、解压即用）

| 形态 | 文件（点击下载） | 体积 | 适用场景 |
|------|------------------|------|----------|
| **Go 独立版 ★推荐** | [NetScan-Pro-Go.exe](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Go.exe) | 9.8 MB | 内网 / 离线 / U 盘。纯原生 Go 界面，**不依赖浏览器、Electron、WebView2、任何运行时** |
| Go 独立版（32 位） | [NetScan-Pro-Go-x86.exe](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Go-x86.exe) | 9.2 MB | 老机器 / 32 位 Windows |
| Go 独立版（ARM64） | [NetScan-Pro-Go-arm64.exe](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Go-arm64.exe) | 9.3 MB | Windows on ARM |
| 完整版 | [NetScan-Pro-Full-4.0.21.exe](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Full-4.0.21.exe) | 60 MB | 自带 Chromium，界面最丰富 |
| Lite 版 | [NetScan-Pro-Lite-4.0.21-Offline.zip](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Lite-4.0.21-Offline.zip) | 1.2 MB | Neutralino 轻量壳，解压后 exe + resources.neu **必须同目录** |
| 单文件网页版 | [NetScan-Pro-Standalone-4.0.21.html](https://github.com/code-outpost/github-repo/releases/download/v5.1.18/NetScan-Pro-Standalone-4.0.21.html) | 295 KB | 单个 HTML，双击用浏览器打开即用，方便发给同事 |

**直接双击即可运行**，所有数据（收藏 / 历史 / 设置）保存在 exe 同目录，换版本不丢失。

---

## 主要功能

- **扫描**：ICMP + TCP 端口探测，结合系统 ARP / 邻居表补「弱在线」设备（静默设备也能扫出）
- **网段网格**：彩色格子可视化每个地址的占用情况，点击定位设备
- **设备识别**：综合端口 / HTTP 标题 / MAC OUI / NetBIOS 推断设备类型与操作系统
- **深度查询**：WMI（型号 / 系统）+ SNMP（sysDescr）
- **原生运维**：打开共享文件夹、远程桌面、远程关机
- **定时扫描 / 持续监控**：设备上下线变动提醒
- **导出**：CSV / HTML / XML
- **WoL 网络唤醒**、**路由追踪**、**子网计算器**

## 隐私

- 仅向**你指定的目标网段**发起探测，不联网、不上报、不上传任何数据
- 意见反馈功能只在你**主动点击提交**时才发送（内容 + 你选择的截图）

## 意见反馈

软件内「设置 → 意见反馈」填写内容并附加截图即可提交，会发送到作者邮箱。

## 版本

- Go 独立版：**v5.1.18**
- 网页版（Full / Lite / Standalone）：**v4.0.21**

**v5.1.18 / v4.0.21 要点（2026-12-06）**：修复禁 ping + 自定义端口设备扫不出、自定义端口误判弱在线、netsh 中文 GBK 解码 / 四种 MAC 格式 / 陈旧 ARP 条目误报等扫描缺陷；新增网络体检（CLI `--diagnose`）与测试帮助 / 交换机配置组网指引。上一版 v5.1.17 / v4.0.20 修复了 GDI 句柄泄漏、IPv6 闪退、定时扫描失效、前后台扫描互污染、NetBIOS XSS 等。完整列表见软件内「关于 / 更新」页。
