> 项目地址：[GXGLoveYoimiya/MultiAssistant](https://github.com/GXGLoveYoimiya/MultiAssistant)

## 为什么做这个

Android 同一时间只允许一个默认语音助手。我把默认助手换成别的应用以后，Google 应用就不再监听 Hey Google；我的手机熄屏后也会停用 Hey Google。另外我用的是 xiaomi.eu，国际版 HyperOS 默认不支持超级小爱，安装、语音唤醒、识屏和画圈都会出问题。Multi Assistant 是一个 LSPosed 模块，让这几个语音助手可以同时用。

每个功能都有单独的开关，默认全部关闭，按需打开。

## 功能

### 通用

- **始终启用 Hey Google**：默认语音助手改成其他应用后，仍然可以用 Hey Google。重启手机后生效。
- **熄屏可用 Hey Google**：部分手机不受 Google 官方语音唤醒支持，熄屏后会停用 Hey Google，开启后熄屏也能唤醒。重启 Google 应用后生效。

### HyperOS

- **修复超级小爱**：解决国际版系统上超级小爱因签名冲突装不上，以及唤醒、识屏、画圈异常的问题。重启手机后生效。
- **与 Hey Google 共存**：部分小米手机开了 Hey Google 后，超级小爱就无法语音唤醒，开启后两者可以同时使用。需要配套的 KernelSU/Magisk 模块，重启手机后生效。

### 其他

- 主页显示模块状态、默认语音助手和相关应用的版本，右上角的按钮可以重启 Google 应用；界面支持 11 种语言，设置页可以手动检查更新。

## 要求

- Android 12 及以上，已 Root，装有 LSPosed
- Google 应用（在 17.82 上测试）
- HyperOS 功能：需要自行安装超级小爱和超级小爱语音唤醒（在超级小爱 7.13.40 上测试）；“与 Hey Google 共存”还需要 KernelSU 或 Magisk，且只对高通芯片的手机有效

## 下载

在 [Releases](https://github.com/GXGLoveYoimiya/MultiAssistant/releases) 下载 APK，在 LSPosed 中启用（作用域会自动勾选）。需要“与 Hey Google 共存”时，再下载配套模块在 KernelSU 或 Magisk 中安装。打开需要的功能后，按开关说明重启手机或 Google 应用。

开机后 Google 应用有时不会自己开始监听，模块会自动重启它的语音进程，所以开机后可能要等一两分钟才能唤醒。

模块不收集任何数据，只有在设置页点“检查更新”时才会访问 GitHub。
