# dsh-phone-vision

一个给 DeepSeek Harness (DSH) 用的 `phone-vision` skill：在 Windows 上通过 **scrcpy 手机镜像窗口**，用屏幕截图观察，并在窗口内点击、拖动、逐键输入，操作已授权的安卓手机。支持 USB，也支持在同一个受信任 Wi-Fi 下无线控制。

它不是隐藏自动化或免封号方案。底层是 scrcpy + ADB + USB 调试，应用仍可能检测到调试状态或注入输入；也不能绕过锁屏密码、支付验证、DRM 或防截屏应用。

## 实测环境

- DSH Desktop，Windows x64
- [scrcpy 5.1](https://github.com/Genymobile/scrcpy/releases/tag/v5.1)，内含 ADB 37.0.4
- 小米 10 Pro（`cmi`），Android 13，澎湃 OS `OS1.0.9.0.TJACNXM`
- 初始为亮屏解锁、USB 调试已授权、USB 安装和 USB 调试（安全设置）已开启；随后用户主动关闭了锁屏密码，密码/指纹/人脸解锁均为“关闭”
- 2026-12-17：在设置搜索框成功完成视觉定位、点击、拖动滚动、逐键输入 `usb`、清除与返回
- 同一日实测：USB 在线时启用 `adb tcpip 5555` 和原生无线调试，`adb connect` 后拔掉 USB；`adb devices -l` 只剩 Wi-Fi 地址且镜像持续在线，CUA 点击导航往返三次成功
- 免费 App 实测：通过 DeepSeek App 用中文提示词获得 36 字三句回答；通过豆包「AI 创作 → 图片生成」生成 1664×2496 插画、保存到手机相册并拉回电脑。实验图已清理
- 无线延迟样本：`adb shell echo` 往返中位数约 64 ms；`holdMs: 80` 时从 CUA 点击调用到看到页面变化约 0.77–0.97 s（含 CUA 约 0.65 s 调用耗时）；把 `holdMs` 降到 10 后，点击调用典型耗时约 0.46–0.47 s，6/6 生效
- 无密码锁屏下实测：`input keyevent KEYCODE_WAKEUP; sleep 0.4; wm dismiss-keyguard` 可把 `mWakefulness=Dozing`、`isKeyguardShowing=true` 的状态恢复为 `Awake` 并进入原页面，没有读取或输入任何密码
- 轻量镜像试验：`--max-size=720 --video-bit-rate=4M --video-buffer=0 --max-fps=30 --no-audio`，原生无线调试 TLS 端点；截图中文仍清楚可读，6/6 点击成功，但延迟与全分辨率组范围重叠，没有测到明确收益。码率主要影响画质和带宽占用，不等同于延迟

## 它固定了什么

- 工具位置：工作区 `tools\android\scrcpy-win64-v5.1` 下的 `scrcpy.exe` 与 `adb.exe`（不在 PATH）
- 后台启动镜像的参数，以及约 434×975 的窗口尺寸
- 无线连接和重连：`adb start-server`、`adb mdns services` 发现地址、`adb connect`、再用 Wi-Fi 地址作为 scrcpy 的 `-s`；不写死 IP/端口
- 先 `getScreenshot()` 判断、再 `click()` / `drag()` / 逐键 `pressKey()`、再截图的视觉循环
- 已知坑：真实鼠标指针要停在镜像窗口的**手机画面区域**（标题栏下方，不只是标题栏），窗口在前台更稳妥；`win.typeText()` 和 `win.scroll()` 当时没有生效，分别改用逐键 `pressKey()` 和 `drag()`；`holdMs` 更短（10–20 ms）可明显降低点击调用开销
- 安全边界：用户本人处理密码/验证码和权限提示；不伪装身份或规避风控
- **只对自有 App 的自动化例外**：咱们自己做的 App（当前为 `com.bazi.paipan` / 八字排盘）可以直接用 ADB、UIAutomator、WebView/Chrome DevTools、应用内测试接口/深链、读写自有 App 本地状态等方式操作和核对；DeepSeek、豆包、微信等第三方 App 仍走 CUA 视觉路径，不抓 UIAutomator 控件、不直接 `adb shell input`。破坏性操作仍按用户当次授权与 `computer-use` 的确认规则

完整操作说明见 [SKILL.md](SKILL.md)。

## 安装

把 `SKILL.md` 放到 DSH 的用户级 skills 目录，文件夹名用 `phone-vision`：

```powershell
# 从本仓库复制到当前用户的 DSH skills 目录
$dst = Join-Path $env:USERPROFILE '.dsh\skills\phone-vision'
New-Item -ItemType Directory -Force -Path $dst | Out-Null
Copy-Item .\SKILL.md (Join-Path $dst 'SKILL.md')
```

然后重新打开会话，直接说：

> 用 phone-vision 操作手机：打开设置看一下 WLAN 状态。优先镜像窗口截图和界面操作；遇到登录、支付、删除或发消息先问我。

如果用户已登录手机上的免费 AI App，也可以直接说“用 phone-vision 让豆包生成… / 让 Kimi 帮我读长文…”：技能里已记下用户的常设目的（合法消费各 App 现有免费额度，用完一家或一个实例换下一家）以及已验证的 DeepSeek 文字、豆包图片生成流程，见 [references/free-ai-apps.md](references/free-ai-apps.md)。

2026-12-17 的 App 清单、双开核对（主空间/XSpace）、**免费用户当前可选模型**的能力边界与“什么活交给哪家”的默认路由见 [references/free-ai-routing.md](references/free-ai-routing.md)。只按免费档模型分工，不把 Pro/Plus/会员专属旗舰算作免费产能。

SKILL.md 记录了本机路径和实测参数；换电脑或换手机时，按其中的环境说明修改工作区工具路径，并用 `adb devices -l` 核对设备。scrcpy 本体不包含在本仓库中，需从官方 Release 获取。

## 无线使用与安全

在同一 Wi-Fi 下，手机可通过开发者选项里的“无线调试”/ ADB TCP 被电脑连接。本机实测可只用 Wi-Fi 完成截图和点击，不需要 USB 线连着。每次重连先看 `adb mdns services` 和 `adb devices -l`，IP 或端口变化就重新 `adb connect`。

ADB 无线端口对你所在的局域网开放。只在自己的受信任 Wi-Fi 使用，不要做公网端口转发，不要把 IP、序列号、配对码或密码写进公开仓库。不要用它绕过锁屏、支付验证或风控。

## 版本与兼容性

当前 **v1.1.0（2026-12-19）**，在 DSH Desktop **0.3.0-rc.4** 上复核。

- 本版同步了 2026-12-18 的自有 App 自动化例外与 WebView DevTools 实操说明；只放宽咱们自己的 `com.bazi.paipan`，不适用于第三方 App。
- DSH 0.3.0-rc.4 只调整 Bash 工具省略 `description` 时的执行与终端卡片显示，不影响本技能的 CUA → scrcpy 窗口路径，操作步骤没变。
- 仍先加载并遵守 DSH 内置的 `computer-use` skill，再调用任何 `cua` 方法。当前 DSH 已内置并启用 Computer Use，不再需要另装旧的 CUA 可选包。
- 本次是文档同步与兼容性核对，未重新执行真机点击回归；具体实测日期与范围见 `SKILL.md`。

## 许可证

[MIT](LICENSE)
