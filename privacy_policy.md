# 游戏结算放歌 隐私政策 / Match End Music Privacy Policy

生效日期 / Effective date：2026-11-28

[中文](#中文) | [English](#english)

---

## 中文

「游戏结算放歌」（以下称"本应用"）由个人开发者 **胡维克斯实验室** 开发。本政策说明本应用如何处理你的信息。

### 一句话总结
本应用的截图和文字识别**全部在你的电脑本机完成**。本应用**不联网**、**不上传任何数据**、**不收集个人信息**、**没有统计分析、广告或第三方 SDK**。

### 1. 本应用在本机做了什么
- **截取屏幕画面**：在你运行已配置的游戏且游戏窗口在前台时，本应用每隔几秒截取一次游戏窗口画面。截图只保存在内存中，用于下一步的文字识别，识别后即丢弃。
- **文字识别（OCR）**：使用 Windows 系统自带的 OCR（Windows.Media.Ocr）或随应用一起安装的离线识别引擎（RapidOCR），在本机识别截图中的文字。两者都在本机运行，不会把图片发给任何服务器。
- **读取进程和窗口信息**：读取正在运行的程序名称、前台窗口标题，用来判断你是否在玩已配置的游戏、是否开着音乐播放器。
- **控制音乐播放器**：通过 Windows 系统媒体控制或播放器的全局快捷键让播放器播放/暂停；读取系统音量电平只是为了判断播放器是否已经在出声（不录音、不保存任何音频）。
- **全局快捷键**：注册 Ctrl+Alt+F9 / Ctrl+Alt+F10 两个快捷键，用于你主动截图添加游戏。本应用不记录你的其他按键。

### 2. 本应用在本机保存了什么
以下文件只保存在你的电脑上（商店版位于 `%LOCALAPPDATA%\Packages\<本应用的包名>\LocalState`；免安装版位于程序文件夹）：
- `config.json`：你的设置（监控的游戏、关键词、选择的播放器等）。
- `logs\`：运行日志（例如"识别到某游戏结算 → 让音乐播放"、识别到的关键词），用于排查问题，自动轮换，日志总共约 8 MB 以内。
- `logs\captures\`：**只有当你主动按 Ctrl+Alt+F9 / Ctrl+Alt+F10 或点击托盘菜单截图时**，才会保存那一张截图，用于"添加/改进游戏"窗口显示。你可以随时手动删除。
- `debug_screenshots\`：只有你在配置里手动打开调试截图选项时才会保存。

这些文件**不会被发送到任何地方**。卸载商店版时，Windows 会自动删除上述文件夹。

### 3. 网络
本应用**不进行任何网络连接**：没有在线账号、没有更新检查、没有崩溃上报、没有统计分析、没有广告。离线识别引擎的模型文件随应用一起安装，运行时不需要下载。
（应用的下载和更新由 Microsoft Store 负责，适用 Microsoft 的隐私声明。）

### 4. 信息共享
本应用不收集你的个人信息，因此也不会出售、出租或与任何第三方共享。

### 5. 儿童
本应用不收集任何人的个人信息，包括儿童。

### 6. 你的控制权
- 在托盘菜单中可以随时暂停监控或退出本应用。
- 托盘菜单「打开配置和日志文件夹」可以查看和删除所有本地文件。
- 卸载本应用即可删除全部本地数据。

### 7. 政策变更
如果将来的版本改变了数据处理方式（例如增加联网功能），我们会先更新本政策并在商店"新增内容"中说明。

### 8. 联系方式
如有任何问题，请联系：**[hu1954653625@163.com](mailto:hu1954653625@163.com)**

---

## English

"Match End Music" (游戏结算放歌, "the app") is developed by the individual developer **HuWX Lab**. This policy explains how the app handles your information.

### Summary
All screen capture and text recognition happen **locally on your PC**. The app makes **no network connections**, **uploads nothing**, **collects no personal information**, and contains **no analytics, ads or third-party SDKs**.

### 1. What the app does on your PC
- **Screen capture**: while a configured game is running in the foreground, the app captures the game window every few seconds. Images are kept in memory only for text recognition and are discarded afterwards.
- **Text recognition (OCR)**: performed on-device with the built-in Windows OCR (Windows.Media.Ocr) or the bundled offline engine (RapidOCR). Images are never sent to any server.
- **Process and window information**: names of running programs and the foreground window title are read to detect whether a configured game or a music player is running.
- **Music player control**: via Windows System Media Transport Controls or the player's global hotkey. The system audio peak level is read only to tell whether the player is already playing (no recording, no audio is stored).
- **Global hotkeys**: Ctrl+Alt+F9 / Ctrl+Alt+F10 are registered so you can take a capture to add a game. No other keystrokes are recorded.

### 2. What is stored on your PC
Stored locally only (Store version: `%LOCALAPPDATA%\Packages\<package family name>\LocalState`; portable version: the app folder):
- `config.json` — your settings (games, keywords, chosen player).
- `logs\` — rotating diagnostic logs (about 8 MB max).
- `logs\captures\` — a screenshot is saved **only when you press Ctrl+Alt+F9 / Ctrl+Alt+F10 or use the tray capture item**, to show it in the "Add / improve game" window. You can delete these at any time.
- `debug_screenshots\` — only if you manually enable debug screenshots in the settings.

None of these files are transmitted anywhere. Uninstalling the Store version removes them automatically.

### 3. Network
The app does **not** connect to the internet: no accounts, no update checks, no crash reporting, no analytics, no ads. The offline OCR models are installed with the app; nothing is downloaded at runtime.
(Downloads and updates are delivered by the Microsoft Store under Microsoft's privacy statement.)

### 4. Sharing
Because no personal information is collected, nothing is sold, rented or shared with third parties.

### 5. Children
The app does not collect personal information from anyone, including children.

### 6. Your choices
Pause monitoring or quit from the tray menu at any time; open the settings & logs folder from the tray menu to review or delete local files; uninstall to remove all local data.

### 7. Changes
If a future version changes how data is handled (for example by adding online features), this policy will be updated first and the change noted in the Store "What's new" section.

### 8. Contact
Questions: **[hu1954653625@163.com](mailto:hu1954653625@163.com)**
