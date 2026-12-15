# BinTier

EasyTier 2.6.4 的 Windows 桌面管理器。用图形界面替代手写 TOML 配置和命令行参数，把「新建实例 → 导入内核 → 启动组网 → 看拓扑」串成一条可视化流程。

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

- **总览**：一条状态带（运行中 / 在线节点 / 直连·中转 / 总吞吐 / 平均延迟）+ 实例卡片网格，每张卡带 2 分钟迷你流量曲线
- **网络侧栏**：实例按网络名分组过滤；每个网络可写备注和规划网段（只存本机，不进内核参数）
- **实例**：新建走四步向导（基础 → 网络 → 传输 → 确认），编辑为单页；启动 / 停止 / 重启 / 前台观察
- **服务器节点**：顶栏「服务器」维护常用的对端地址（公共节点 / 自建中继 / 家里服务器），实例创建与编辑时下拉快选，免手敲地址
- **内核**：随包自带 2.6.4 自动导入；在线下载其他版本（GitHub Releases）；多内核共存，实例可切换；本地导入 + 版本探测 + SHA256 校验
- **拓扑 / 流量**：实时节点图（本机 / 其他用户 / 服务器，虚拟 IP 与延迟）；1Hz 采样曲线
- **高级设置**：传输协议、P2P、性能与系统、网络服务、安全模式 5 组，逐键映射内核真实键位
- **事件流**：新建 / 启停 / 故障 / 删除都留痕，CLI 触发的事件也看得见
- **分享**：`bin://` 配置串导出，粘贴即可在另一台机器导入
- **托盘常驻**：点 X 收进托盘，组网不中断；右键托盘 →「退出 BinTier」才真退出

## 下载

便携包见 [Releases](https://github.com/houdun-binge/bintier/releases) 或仓库 `dist/` 目录：解压后双击 `bintier-desktop.exe`。TUN 组网需要以管理员身份运行。

## 许可

BinTier 代码以 Apache-2.0 许可发布（含显式专利授权条款）。随包分发的 EasyTier 内核（LGPL-3.0）、Wintun、WinDivert 等第三方组件适用其各自上游许可证，详见仓库 `THIRD-PARTY-NOTICES.md`。
