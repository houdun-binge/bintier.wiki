# BinTier

EasyTier 2.6.4 的 Windows 桌面管理器。用图形界面替代手写 TOML 配置和命令行参数，在 V3「网络现场」中完成「连接网络 → 配置实例 → 启动组网 → 实时查看」。

> 内核默认 **EasyTier 2.6.4 Stable**（不跟随 2.7.x 预发布版）。内核随安装包自带（`kernel/` 目录），首次启动自动导入。

## 一分钟了解

| 你想要 | 去哪 |
|---|---|
| 装上就用 | [快速开始](快速开始) |
| 从源码构建 | [构建指南](构建指南) |
| 想知道它怎么工作 | [架构说明](架构说明) |
| 高级设置每个开关到底改了什么 | [高级设置对照](高级设置对照) |
| 遇到报错 / 行为不对 | [常见问题](常见问题) |

## 界面一览

<p align="center">
  <a href="images/v3-field.png"><img src="images/v3-field.png" alt="网络现场：hub、设备卡与实时连接状态" width="720"></a>
  <br>
  <sub><b>网络现场</b> —— hub + 设备卡 + 实时吞吐/延迟；支持浅色/深色主题、命令面板（Ctrl+K）与通知</sub>
</p>

<p align="center">
  <table>
    <tr>
      <td width="50%"><a href="images/v3-network-workspace.png"><img src="images/v3-network-workspace.png" alt="网络工作台：概览、成员、服务、安全、路由与日志" width="340"></a></td>
      <td width="50%"><a href="images/v3-instance-workspace.png"><img src="images/v3-instance-workspace.png" alt="实例工作台：流量、路由、日志、配置与实例编辑" width="340"></a></td>
    </tr>
    <tr>
      <td align="center"><sub><b>网络工作台</b> —— 概览 / 成员 / 服务 / 安全（ACL）/ 路由 / 日志 / 网络档案</sub></td>
      <td align="center"><sub><b>实例工作台</b> —— 流量 / 路由 / 日志 / 配置；支持编辑与删除实例</sub></td>
    </tr>
    <tr>
      <td width="50%"><a href="images/v3-kernel-center.png"><img src="images/v3-kernel-center.png" alt="内核中心：已安装内核、在线下载、校验与本地导入" width="340"></a></td>
      <td width="50%"><a href="images/v3-connect-network.png"><img src="images/v3-connect-network.png" alt="连接一张网络：创建新网络或加入已有网络" width="340"></a></td>
    </tr>
    <tr>
      <td align="center"><sub><b>内核中心</b> —— 管理已安装版本，支持在线下载、校验、设默认与本地导入</sub></td>
      <td align="center"><sub><b>连接网络</b> —— 创建新网络或加入已有网络，支持地址簿与高级参数</sub></td>
    </tr>
  </table>
</p>

## 能做什么

- **网络现场**：默认入口 `#/`，hub、设备卡、Inspector、设备列表、命令面板（`Ctrl+K`）、通知面板、浅色/深色主题与首次启动空态
- **连接网络**：新建或加入网络；支持 TUN / 无 TUN 代理 / 仅中转、DHCP / 静态 IP、SOCKS5、服务器地址簿、内核版本与高级参数
- **网络工作台**：概览、成员、服务、安全（ACL）、路由、日志与网络档案
- **实例工作台**：流量、路由、日志、配置；支持编辑与删除实例；密钥留空不轮换、页面不回显
- **内核中心**：随包自带 EasyTier 2.6.4 并自动导入；在线下载、校验、设默认、卸载与本地导入；实例可单独选择内核版本
- **地址簿 / 成员 / 服务**：地址簿可在新建或编辑实例时直接插入；本地成员簿与角色；服务书签调用系统客户端
- **安全（ACL）**：把允许/阻止规则翻译成本机 Windows 防火墙规则，支持命令预览，应用需管理员
- **启动与退出**：启动失败弹窗给出故障类型和修复入口；点 X 可选择取消、最小化到托盘或退出并关闭所有实例
- **分享与体验**：`bin://` 分享链接由后端拼接，邀请默认不含密钥；Manrope Variable 随包；720px 以下布局已在浏览器 demo 验证

## 下载

从 [Releases](https://github.com/houdun-binge/bintier/releases/latest) 下载 Windows x64 安装包：

- `BinTier_<version>_x64-setup.exe`（推荐，NSIS）
- `BinTier_<version>_x64_en-US.msi`（MSI）

安装包自带 EasyTier 2.6.4 内核，首次启动自动导入；TUN 组网需要管理员权限。从源码构建的可执行文件名为 `BinTier.exe`。

## 许可

BinTier 代码以 Apache-2.0 许可发布（含显式专利授权条款）。随包分发的 EasyTier 内核（LGPL-3.0）、Wintun、WinDivert 等第三方组件适用其各自上游许可证，详见仓库 `THIRD-PARTY-NOTICES.md`。
