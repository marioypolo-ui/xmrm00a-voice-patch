# 小米一代蓝牙语音遥控器 XMRM-00A · Windows 语音输入

> 非官方社区修改版。按住小米一代遥控器语音键 → 豆包输入法语音转文字 → 松开后自动切回原打字输入法。免编译、解压即用。

把本页链接发给朋友或另一台机器上的 AI，即可实现整套配置。提供两种方式：**交给 AI 自动完成**（推荐，无需按步骤操作），或**自己动手逐项可控**。

## 目标状态

按住遥控器语音键说话 → 豆包语音浮层出字 → 松开后文字保留在输入框 → 自动切回原来的打字输入法（如 QQ拼音）。日常打字输入法保持不变，拿起遥控器就能说话。

## 方式 A：交给 AI 自动完成（推荐）

直接把下面这段发给 AI：

```text
请按 https://github.com/marioypolo-ui/xmrm00a-voice-patch 的说明，在这台 Windows 电脑上完成小米一代遥控器 XMRM-00A 的语音输入配置：免编译使用 Release 里的 xmrm00a-voice-kit.zip，F9 按住说话，语音走豆包输入法、打字保持原输入法。完成后我拿起遥控器说话即可；只在需要我插拔硬件、点一次管理员授权或手持遥控器按实体键学键时再叫我。
```

### 硬件前提（缺一不可）

- 小米一代蓝牙触控语音遥控器，背标 `Model: XMRM-00A`，VID/PID `2717:32B8`
- 一根 **USB 蓝牙棒 `0A12:0001`**（CSR8510，十几元）。电脑内置蓝牙不可用，必须走 WinUSB 直连
- Windows 10/11 x64；已安装豆包输入法与任一打字输入法（如 QQ拼音）

### 关键约束（AI 应自行遵守，避免重走弯路）

- **免编译**：直接取 Release 的 `xmrm00a-voice-kit.zip`，用其中已打补丁的 `10RemoteHub.exe` 覆盖官方 v1.1.5 安装目录的同名文件。不要重新编译；若确需自行编译，必须带 `--features tauri/custom-protocol`，否则 WebView 会去加载 `localhost:1420` 报拒绝连接。
- **触发键固定 F9，按住说话、松开即停**。不要用鼠标中键（用户日常常用）、单右 Alt（被 QQ拼音抢占）、`Alt+空格`（Windows 窗口系统菜单）、`Ctrl+Win`（会唤起微信全局语音浮窗）；F10/F11/F12 也有系统或浏览器默认功能，不要选。
- **语音桥用本包修正版脚本与便携 AutoHotkey v2.0.19**：`语音桥/` 目录需解压到固定路径（不要放临时目录），预置配置为 `F9 / hold / CorrectionDelay=2500 / SwitchSettleDelay=600`，可通过 `启动语音桥.cmd` 拉起、`设置开机自启.cmd` 配自启。
- **豆包输入法**：全局唤起语音开启、临时模式、状态栏开启、麦克风自动检测；打字仍用原输入法，不切换默认输入法。
- **10RemoteHub 目标配置**：`mic_source=remote`、`preset=doubao`、`trigger_keys=["f9"]`、`trigger_mode=hold`、`record_mode=hold`、`gain_db=0.0`、`settings.show_voice_hud=false`。可通过官方 CLI `config export-backup` / `config import-backup --replace` 精确写入，无需在界面里逐项点选。
- **开机自启与静默托盘**：使用 App 原生开关（「登录后自动启动」），等价于写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\10RemoteHub`，值为 `"C:\Program Files\10RemoteHub\10RemoteHub.exe" --start-hidden`（路径按实际安装目录）。`--start-hidden` 是 10RemoteHub 内置参数，登录后直接驻留托盘、不弹主窗口；需要界面时点托盘图标。
- **安全边界**：不替换系统驱动、不关闭实时防护、不读取或代用系统保存的账号凭据；360 等主动防御若拦截，仅把安装目录加入信任即可。
- **唯一需要真人配合的动作**：官方软件安装确认、切换直连时的一次管理员授权、以及手持遥控器按实体键学键。遥控器休眠时先按一下语音键唤醒；只点照片不按实体键不会产生新按键。

### AI 自检标准

`10remotehub-cli status --json` 显示 `ble_direct`、`voice.state=ready`、`keys.state=ready`；`%LOCALAPPDATA%\RemoteHub\logs\voice.log` 最近录音 `decode_drops=0`、`clipped=0`；语音桥 `AutoHotkey64.exe` 进程在运行且 `config.ini` 为 `TriggerKey=F9 / Mode=hold`；Run 项 `10RemoteHub` 含 `--start-hidden` 且启动后无可见主窗口。

---

## 方式 B：自己动手（逐项可控）

适合希望亲自核对每一步、不把安装与配置交给 AI 的情况。

<details>
<summary>展开手动部署步骤</summary>

需要自行安装三个官方程序：

1. **10RemoteHub v1.1.5 官方安装包**：https://github.com/yizhixiaoheigou/10RemoteHub/releases/tag/v1.1.5
   （安装时会一并装好 VB-CABLE 虚拟声卡与虚拟键盘驱动）
2. **豆包输入法 Windows 版**：https://shurufa.doubao.com/pc （安装后保持「状态栏」开启，全局唤起为「临时模式」）
3. **QQ拼音**（或习惯的其他打字输入法；语音与打字可分开）

本包内的 `10RemoteHub.exe` 已打补丁，**不需要安装 Rust / MSVC / 任何编译工具**。

**覆盖程序**：先运行官方安装包装完 v1.1.5，然后完全退出托盘中的 10RemoteHub（右键托盘 → 退出，不是关窗口）；把本包里的 `10RemoteHub.exe` 复制到 `C:\Program Files\10RemoteHub\` 覆盖同名文件。若 360 等安全软件提示文件占用或拦截，仅把该安装目录加入信任即可，**不要关闭实时防护**。

**直连遥控器**：若遥控器此前连过系统蓝牙，先在「设置 → 蓝牙和设备」里删除它。打开 10RemoteHub →「我的遥控器 → 添加遥控器」→ 选「**外接 USB 蓝牙棒直连**」→ Windows 首次点「**切换为直连**」并确认一次管理员授权（把 `0A12:0001` 临时切为 WinUSB，系统自带蓝牙不受影响）。按一下遥控器**语音键**唤醒它，再点「扫描蓝牙遥控器」，选中 `2717:32B8` / `MI RC`。拍照学键：**先按一下语音键唤醒**，再逐个按住上、下、左、右、确定、返回、语音键约 1 秒完成学键。

**语音设置**：「语音设置」→ 麦克风来源选「**用遥控器麦克风**」；触发快捷键设为 **F9**，触发方式「**按住快捷键**」，录音方式「**按住**」；麦克风增益 **0 dB**。

**启动语音桥**：把本包里的 `语音桥\` 文件夹解压到一个固定目录（例如 `D:\DoubaoVoiceBridge\`，不要放临时目录）。双击 `语音桥\启动语音桥.cmd`：首次会自动写入预设配置（F9 / 按住说话 / 校正等待 2.5 秒）并启动。可选双击 `语音桥\设置开机自启.cmd`，以后开机自动运行。

**开机自启与托盘**：在 App「通用设置」中开启「登录后自动启动」（或按原生格式写入 `HKCU\Software\Microsoft\Windows\CurrentVersion\Run\10RemoteHub`，值为 `"C:\Program Files\10RemoteHub\10RemoteHub.exe" --start-hidden`）。此后每次登录 Windows 自动在托盘后台运行、不弹主窗口，需要界面时右键托盘图标选「打开 10RemoteHub」。

**验证**：在任意文本框（微信、WorkBuddy、记事本均可）按住遥控器语音键说话、松开，等约 3 秒：应弹出豆包语音浮层、文字保留在输入框，之后输入法自动回到原来的打字输入法。

</details>

---

## 常见误判（不要当成故障）

| 现象 | 真相 |
|---|---|
| 重启后看不到 10RemoteHub 主窗口 | 正常。`--start-hidden` 使其静默驻留托盘并后台运行，遥控器功能不受影响；右键托盘图标可打开界面 |
| 系统「声音输入」列表里找不到遥控器 | 正常。一代走 BLE HID 私有 mSBC，不是标准 HFP/USB Audio 麦克风，音频由 10RemoteHub 解码后经 VB-CABLE 虚拟麦克风送出 |
| 「用遥控器麦克风」灰掉 | 遥控器未接入，或走的不是 `0A12:0001` 直连；连上后即可选 |
| 学键没反应 | 遥控器休眠，先按语音键唤醒，再按住实体键约 1 秒 |
| 说话有声音但不出字 | 语音桥未运行或豆包状态栏未开；系统默认麦克风应为 `CABLE Output` |
| 语音结束仍停在豆包 | 等 2～3 秒校正完成；确认运行的是修正版语音桥 |
| 长按几十秒后出现识别变差 | 连接间隔补丁已把 20 ms 抢回 7.5 ms，实测 0 丢帧；仍建议一句一按 |
| 该批次不支持 | 若背标不是 `XMRM-00A` 或 GATT 指纹不同，需把 10RemoteHub 的 `ble-direct.log` 提供给研发再适配 |

## 资源

| 用途 | 链接 |
|---|---|
| 免编译迁移包（自动指向最新版） | https://github.com/marioypolo-ui/xmrm00a-voice-patch/releases/latest → `xmrm00a-voice-kit.zip` |
| 直达 zip | https://github.com/marioypolo-ui/xmrm00a-voice-patch/releases/download/v1.0.0/xmrm00a-voice-kit.zip |
| 10RemoteHub v1.1.5 官方安装包 | https://github.com/yizhixiaoheigou/10RemoteHub/releases/download/v1.1.5/10RemoteHub-1.1.5-win-x64-Setup.exe |
| 豆包输入法 Windows 官方安装包 | https://lf-wave.doubaocdn.com/obj/doubao-ime/app/windows/DoubaoIME_Installer_1.2.1.12_release.exe |
| 10RemoteHub 上游 Issue / 补丁 | https://github.com/yizhixiaoheigou/10RemoteHub/issues/45 · `protocols-gen1-msbc.diff` |
| 语音桥上游 Issue / 补丁 | https://github.com/fancy1234/doubao-ime-voice-bridge/issues/1 · `doubao-bridge-fixes.diff` |

## 包内文件

| 文件 | 说明 |
|---|---|
| `10RemoteHub.exe` | 已打三处补丁的生产版（v1.1.5 基线，免编译） |
| `语音桥\AutoHotkey64.exe` | 官方 AutoHotkey v2.0.19 便携版 |
| `语音桥\DoubaoVoiceIMEBridge-fixed.ahk` | 已打三处修正的语音桥脚本 |
| `语音桥\config.ini` | 预置 F9 / 按住说话 / 校正等待 2500 ms |
| `语音桥\启动语音桥.cmd` | 首次写入配置并启动（不覆盖已有配置） |
| `语音桥\设置开机自启.cmd` | 创建开机自启快捷方式 |
| `licenses\` | 上游许可证与第三方声明 |
| `README.md` | 本说明 |

> 隐私说明：本包不含任何蓝牙配对密钥、本机设备地址、语音或聊天记录。

## 许可与来源（非官方社区修改版）

本包为非官方社区打包，仅用于个人便利，与上游作者无隶属关系；请同时支持上游项目：

- **10RemoteHub**：https://github.com/yizhixiaoheigou/10RemoteHub （MIT License，Copyright (c) 2026 yizhixiaoheigou）
  - 修改说明：基于 v1.1.5 增加一代 `2717:32B8` HID mSBC 识别、订阅门控与 7.5 ms 连接间隔维持，详见 Issue https://github.com/yizhixiaoheigou/10RemoteHub/issues/45 与补丁 `protocols-gen1-msbc.diff`。
  - 附带 `licenses/10RemoteHub-MIT-LICENSE.txt`、`10RemoteHub-COPYING.LGPLv2.1.txt`、`10RemoteHub-THIRD_PARTY_LICENSES.json`。
- **豆包输入法语音桥**：https://github.com/fancy1234/doubao-ime-voice-bridge （GNU GPL v2）
  - 修改说明：基于 v0.1.0-beta 修正 AHK v2 热键上限语法、`StopVoice()` 提交行为与 `StepsToRestore` 回退步数，详见 Issue https://github.com/fancy1234/doubao-ime-voice-bridge/issues/1 与 `doubao-bridge-fixes.diff`；修改版完整源码即包内 `语音桥/DoubaoVoiceIMEBridge-fixed.ahk`。
  - 附带 `licenses/bridge-GPL-2.0.txt`。
- **AutoHotkey v2.0.19**：https://github.com/AutoHotkey/AutoHotkey （GNU GPL v2），附带 `licenses/AutoHotkey-GPL-2.0.txt`。

> 使用提示：若 10RemoteHub 触发自动更新覆盖修补版 exe，重新用包内 `10RemoteHub.exe` 覆盖即可。
