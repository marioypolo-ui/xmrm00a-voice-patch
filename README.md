# 小米一代蓝牙语音遥控器 · Windows 语音输入（免编译迁移包）

> 非官方社区修改版：按住小米一代遥控器 XMRM-00A 的语音键 → 豆包输入法语音转文字 → 松开后自动切回原打字输入法。

## 直接下载（推荐）

打开 [Releases](https://github.com/marioypolo-ui/xmrm00a-voice-patch/releases/latest)，下载 xmrm00a-voice-kit.zip，解压后按下面步骤操作即可，**无需安装 Rust / MSVC / 任何编译工具**。

把本页链接发给朋友或他们的 AI，即可自行获取并部署。

---

# 小米一代蓝牙语音遥控器 · Windows 语音输入（拿来即用）

适用：小米一代蓝牙触控语音遥控器 **XMRM-00A**（背标 Model: XMRM-00A，VID/PID `2717:32B8`），另需一根 **USB 蓝牙棒 `0A12:0001`**（CSR8510，十几元；电脑内置蓝牙不行）。

目标：按住遥控器语音键 → 豆包语音转文字 → 松开后自动切回你原来的打字输入法（如 QQ拼音）。

---

## 一、需要自己准备并安装的（3 个）

1. **10RemoteHub v1.1.5 官方安装包**：https://github.com/yizhixiaoheigou/10RemoteHub/releases/tag/v1.1.5
   （安装时会一并装好 VB-CABLE 虚拟声卡与虚拟键盘驱动）
2. **豆包输入法 Windows 版**：https://shurufa.doubao.com/pc （安装后保持「状态栏」开启）
3. **QQ拼音**（或你习惯的其他打字输入法；语音与打字可分开）

> 本包内的 `10RemoteHub.exe` 已打补丁，**不需要安装 Rust / MSVC / 任何编译工具**。

## 二、按顺序操作

### 第 1 步：覆盖 10RemoteHub 程序
- 先运行官方安装包装完 v1.1.5，然后**完全退出托盘中的 10RemoteHub**（右键托盘 → 退出，不是关窗口）。
- 把本包里的 `10RemoteHub.exe` 复制到 `C:\Program Files\10RemoteHub\`，覆盖同名文件。
- 若 360 等安全软件提示文件占用或拦截，仅把该安装目录加入信任即可，**不要关闭实时防护**。

### 第 2 步：直连遥控器
- 若遥控器此前连过系统蓝牙，先在「设置 → 蓝牙和设备」里删除它。
- 打开 10RemoteHub →「我的遥控器 → 添加遥控器」→ 选「**外接 USB 蓝牙棒直连**」→ Windows 首次点「**切换为直连**」并确认一次管理员授权（把 `0A12:0001` 临时切为 WinUSB，系统自带蓝牙不受影响）。
- 按一下遥控器**语音键**唤醒它，再点「扫描蓝牙遥控器」，选中 `2717:32B8` / `MI RC`。
- 拍照学键：**先按一下语音键唤醒**，再逐个按住上、下、左、右、确定、返回、语音键约 1 秒完成学键。

### 第 3 步：语音设置（10RemoteHub 界面）
- 「语音设置」→ 麦克风来源选「**用遥控器麦克风**」
- 触发快捷键设为 **F9**，触发方式「**按住快捷键**」，录音方式「**按住**」
- 麦克风增益 **0 dB**

### 第 4 步：启动语音桥（免配置）
- 把本包里的 `语音桥\` 文件夹解压到一个**固定目录**（例如 `D:\DoubaoVoiceBridge\`，不要放临时目录）。
- 双击 `语音桥\启动语音桥.cmd`：首次会自动写入预设配置（F9 / 按住说话 / 校正等待 2.5 秒）并启动。
- 可选：双击 `语音桥\设置开机自启.cmd`，以后开机自动运行。

## 三、验证

在任意文本框（微信、WorkBuddy、记事本均可）**按住遥控器语音键说话、松开，等约 3 秒**：
- 应弹出豆包语音浮层、文字保留在输入框；
- 之后输入法自动回到你原来的打字输入法。

## 四、常见问题

| 现象 | 处理 |
|---|---|
| 「用遥控器麦克风」灰掉 | 确认走的是「外接 USB 蓝牙棒直连」且蓝牙棒是 `0A12:0001`；遥控器未连接时该项也不可用 |
| 学键没反应 | 遥控器休眠了，先按一下语音键唤醒，再按住实体键 1 秒 |
| 说话有声音但不出字 | 确认语音桥已启动、豆包状态栏已开启、系统默认麦克风为 `CABLE Output` |
| 语音结束后仍停在豆包 | 稍等 2～3 秒让校正完成；确认语音桥是修正版 |
| 该批次不支持 | 若背标不是 `XMRM-00A` 或 GATT 指纹不同，需把 10RemoteHub 的 `ble-direct.log` 提供给研发再适配 |

---

## 五、包内文件说明

| 文件 | 说明 |
|---|---|
| `10RemoteHub.exe` | 已打三处补丁的生产版（v1.1.5 基线，免编译） |
| `语音桥\AutoHotkey64.exe` | 官方 AutoHotkey v2.0.19 便携版 |
| `语音桥\DoubaoVoiceIMEBridge-fixed.ahk` | 已打三处修正的语音桥脚本 |
| `语音桥\config.ini` | 预置 F9 / 按住说话 / 校正等待 2500 ms |
| `语音桥\启动语音桥.cmd` | 首次写入配置并启动（不覆盖已有配置） |
| `语音桥\设置开机自启.cmd` | 创建开机自启快捷方式 |

> 隐私说明：本包**不含**任何蓝牙配对密钥、本机设备地址、语音或聊天记录。

## 六、许可与来源（非官方社区修改版）

本包为**非官方社区打包**，仅用于个人便利，与上游作者无隶属关系；请同时支持上游项目：

- **10RemoteHub**：https://github.com/yizhixiaoheigou/10RemoteHub （MIT License，Copyright (c) 2026 yizhixiaoheigou）
  - 修改说明：基于 v1.1.5 增加一代 `2717:32B8` HID mSBC 识别、订阅门控与 7.5 ms 连接间隔维持，详见 Issue https://github.com/yizhixiaoheigou/10RemoteHub/issues/45 与补丁 `protocols-gen1-msbc.diff`。
  - 附带 `licenses/10RemoteHub-MIT-LICENSE.txt`、`10RemoteHub-COPYING.LGPLv2.1.txt`、`10RemoteHub-THIRD_PARTY_LICENSES.json`。
- **豆包输入法语音桥**：https://github.com/fancy1234/doubao-ime-voice-bridge （GNU GPL v2）
  - 修改说明：基于 v0.1.0-beta 修正 AHK v2 热键上限语法、`StopVoice()` 提交行为与 `StepsToRestore` 回退步数，详见 Issue https://github.com/fancy1234/doubao-ime-voice-bridge/issues/1 与 `doubao-bridge-fixes.diff`；修改版完整源码即包内 `语音桥/DoubaoVoiceIMEBridge-fixed.ahk`。
  - 附带 `licenses/bridge-GPL-2.0.txt`。
- **AutoHotkey v2.0.19**：https://github.com/AutoHotkey/AutoHotkey （GNU GPL v2），附带 `licenses/AutoHotkey-GPL-2.0.txt`。

> 使用提示：若 10RemoteHub 触发自动更新，可能会覆盖本包的修补版 exe；届时重新用包内 `10RemoteHub.exe` 覆盖即可。

