# dsh-phone-vision

一个给 [DeepSeek Harness (DSH)](https://github.com/deepseek-ai/dsh) 用的 `phone-vision` skill：在 Windows 上通过 **scrcpy 手机镜像窗口**，用屏幕截图观察，并在窗口内点击、拖动、逐键输入，操作已授权的安卓手机。

它不是隐藏自动化或免封号方案。底层是 scrcpy + ADB + USB 调试，应用仍可能检测到调试状态或注入输入；也不能绕过锁屏密码、支付验证、DRM 或防截屏应用。

## 实测环境

- DSH Desktop，Windows x64
- [scrcpy 5.1](https://github.com/Genymobile/scrcpy/releases/tag/v5.1)，内含 ADB 37.0.4
- 小米 10 Pro（`cmi`），Android 13，澎湃 OS `OS1.0.9.0.TJACNXM`
- 手机亮屏解锁、USB 调试已授权、USB 安装和 USB 调试（安全设置）已开启
- 2026-12-17：在设置搜索框成功完成视觉定位、点击、拖动滚动、逐键输入 `usb`、清除与返回

## 它固定了什么

- 工具位置：工作区 `tools\android\scrcpy-win64-v5.1` 下的 `scrcpy.exe` 与 `adb.exe`（不在 PATH）
- 后台启动镜像的参数，以及约 434×975 的窗口尺寸
- 先 `getScreenshot()` 判断、再 `click()` / `drag()` / 逐键 `pressKey()`、再截图的视觉循环
- 已知坑：窗口级输入需要镜像在前台且真实鼠标指针停在窗口内；`win.typeText()` 和 `win.scroll()` 当时没有生效，分别改用逐键 `pressKey()` 和 `drag()`
- 安全边界：用户本人处理密码/验证码和权限提示；不伪装身份或规避风控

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

SKILL.md 记录了本机路径和实测参数；换电脑或换手机时，按其中的环境说明修改工作区工具路径，并用 `adb devices -l` 核对设备。scrcpy 本体不包含在本仓库中，需从官方 Release 获取。

## 许可证

[MIT](LICENSE)
