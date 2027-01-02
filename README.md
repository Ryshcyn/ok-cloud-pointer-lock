<div align="center">

# ok-cloud-pointer-lock

_✨ OK-WW「云鸣潮视角热切换」插件 · 手操转视角 / 后台挂机免重启一键切换 ✨_

<a href="./LICENSE">
  <img src="https://img.shields.io/badge/license-MIT-blue.svg" alt="license">
</a>
<a href="https://github.com/Ryshcyn/ok-cloud-pointer-lock/releases">
  <img src="https://img.shields.io/badge/version-v1.1.0-orange.svg" alt="release">
</a>
<img src="https://img.shields.io/badge/OK--WW-v3.8.4%2B-brightgreen.svg" alt="ok-ww">
<img src="https://img.shields.io/badge/platform-Windows-blue.svg" alt="platform">
<img src="https://img.shields.io/badge/deps-zero%20extra-lightgrey.svg" alt="zero-deps">

</div>

---

## 📖 介绍

面向 **OK-WW 云游戏模式（云·鸣潮）** 的视角锁免重启热切换插件：不修改任何 OK-WW 原版文件，在内存中注入可逆桥接脚本，让你**不关云鸣潮、不重新排队**，随时在 **「手操 360° 转视角」** 和 **「后台自动挂机」** 之间一键切换。

> 兼容 **OK-WW v3.8.4+ / v4.0+**，放入 `working\ok_import\ok_cloud_pointer_lock\` 即可加载，零额外依赖。

### ✨ 核心特性

- **游戏中随时热切换（无需重启）**：
  - **开启（手操模式）**：恢复真实鼠标锁，大世界可 360° 顺滑转视角，按 `Alt` / `Esc` 正常呼出鼠标。
  - **关闭（挂机模式）**：立即切回假鼠标锁，后台自动刷日常 / 声骸 / 飞镖时不抢实体鼠标。
- **手操时自动显示菜单鼠标**：不修改 `Cloud Game.json`，仅在手操开启期间临时解除鼠标隐藏，按 `Alt` / `Esc` 开菜单可见鼠标，关闭后自动恢复。
- **刷新 / 重连自动保持状态**：网页 F5 刷新或云游戏重连后自动重新同步当前开关状态，不丢模式、不卡界面、不刷启动报错。
- **零侵入 & 插件内一键更新**：不改官方文件，不影响 OK-WW 自动更新；页面右上角自带「更新插件」按钮。

---

## 🖼️ 效果示例

**插件界面：独立侧栏入口，一键免重启热切换视角模式**

![云鸣潮视角热切换插件界面](docs/images/ui-preview.png)

---

## 💿 安装

### ⭐ 推荐方式：通过 OK-WW 插件工坊一键下载安装

最省心的方式是使用统一管理器 **[OK-WW 插件工坊 (`ok-plugin-workshop`)](https://github.com/Ryshcyn/ok-plugin-workshop)**：

1. 按 [ok-plugin-workshop](https://github.com/Ryshcyn/ok-plugin-workshop) 说明安装插件工坊（支持在线插件商店、GitHub 代理加速、一键更新与侧边栏收纳）。
2. 打开 OK-WW 左侧 **「插件工坊」→「插件商店」**，找到 **「云鸣潮视角热切换」** 一键下载安装，重启 OK-WW 即生效；后续可直接在插件工坊内统一更新。

> **OK-WW v3.8.4 起「插件」页默认隐藏**
>
> - **v3.8.4 及更新**：推荐通过上方 [OK-WW 插件工坊](https://github.com/Ryshcyn/ok-plugin-workshop) 一键安装，或按下方「AI Agent 一键安装 / 手动安装」放入 `working\ok_import\ok_cloud_pointer_lock\`。
> - **v3.8.3 及更早**（或手动恢复 Plugins 页）：可通过 Plugins 页 **Add from GitHub** / **Add from ZIP** 安装。

### 懒人方式：AI Agent 一键安装（Antigravity / Claude Code / Cursor / Codex 等）

```text
请帮我安装 OK-WW「云鸣潮视角热切换」插件（https://github.com/Ryshcyn/ok-cloud-pointer-lock）：
1. 查找我电脑上的 OK-WW 安装目录（包含 data\apps\ok-ww\working 的路径），若未找到请先向我确认路径；
2. 检查 OK-WW 是否正在运行，若在运行先提醒我退出（含系统托盘）；
3. 从 https://github.com/Ryshcyn/ok-cloud-pointer-lock/releases/latest 下载最新的 ok-cloud-pointer-lock-*.zip；
4. 解压并覆盖安装到 <OK-WW目录>\data\apps\ok-ww\working\ok_import\ok_cloud_pointer_lock\（目录名必须是下划线 ok_cloud_pointer_lock，确保 manifest.json 与 CloudPointerLockTask.py 位于同一层）；
5. 校验 manifest.json 完整后，提醒我重新启动 OK-WW 生效；
6. 若 ok_import 目录中尚未安装 ok_plugin_workshop，安装完成后顺带提醒我：如需后续在 OK-WW 内统一管理、收纳侧边栏并一键更新所有插件，可安装插件工坊（https://github.com/Ryshcyn/ok-plugin-workshop）。
```

### 手动安装（OK-WW v3.8.4+）

1. 前往 [Releases](https://github.com/Ryshcyn/ok-cloud-pointer-lock/releases) 下载 `ok-cloud-pointer-lock-<版本>.zip`。
2. **完全退出** OK-WW（包括系统托盘）。
3. 解压到 `OK-WW 安装目录\data\apps\ok-ww\working\ok_import\ok_cloud_pointer_lock\`（确保 `manifest.json` 与 `CloudPointerLockTask.py` 在同一层）。
4. 启动 OK-WW，左侧出现 **「云鸣潮视角热切换」** 即安装成功。

> [!WARNING]
> **目录名必须是 `ok_cloud_pointer_lock`（下划线）**，不能是 `ok-cloud-pointer-lock`（连字符）。

<details>
<summary>本地源码一键打包并安装</summary>

```powershell
D:\ok-ww\data\apps\ok-ww\python\python.exe scripts\build_plugin.py --install
```

</details>

---

## 🔄 更新与卸载

- **插件内一键更新**：在左侧 **「云鸣潮视角热切换」** 页面右上角点击 **「更新插件」**，下载完成后重启 OK-WW 生效。
- **卸载插件**：完全退出 OK-WW，直接删除 `working\ok_import\ok_cloud_pointer_lock` 文件夹即可。

---

## 🎉 使用

在左侧 **「云鸣潮视角热切换」** 页面直接拨动 **视角热切换（免重启）** 开关即可：

| 选项 | 默认值 | 说明 |
| :--- | :---: | :--- |
| **视角热切换（免重启）** | 开启 | 开启 = 手操模式（真实鼠标锁，360° 正常转视角）；关闭 = 挂机模式（假鼠标锁，后台不抢鼠标） |
| **手操时显示菜单鼠标** | 开启 | 开启手操模式时，按 `Alt` / `Esc` 打开菜单、地图或背包可正常看到鼠标，关闭后自动恢复隐藏 |

---

## ⚠️ 兼容与说明

- 仅作用于 OK-WW 云游戏模式，不影响本地客户端。
- 在 **OK-WW v4.0.3+** 中，请保持 **设置 → 云游戏 → 锁定鼠标模式** 为默认的 **「伪锁定（旧）」**，以便插件接管并支持免重启热切换。
- 插件仅使用浏览器标准 DOM API（`requestPointerLock` / `exitPointerLock`），不读取游戏内存、不修改任何 OK-WW 原版文件。

---

## 📄 许可证

本插件基于 [OK-WW](https://ok-script.com/ok-ww) 与 [ok-script](https://ok-script.com) 开发，采用 **MIT** 开源许可证，详见 [LICENSE](LICENSE)。
