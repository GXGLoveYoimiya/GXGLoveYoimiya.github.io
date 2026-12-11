> 项目地址：[GXGLoveYoimiya/Auto-SIM-PIN](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN)

## 为什么做这个

给 SIM 卡设了 PIN 之后，每次开机都要先输一遍 SIM PIN，再输锁屏密码，双卡就是三遍。PIN 能防止卡被拔走后直接拿去用，但开机输两套密码实在麻烦。

Auto SIM PIN 把这件事交给手机自己：开机只输锁屏密码，解锁后后台自动用保存好的 PIN 解锁 SIM 卡，几秒后就有信号。

## 能做什么

- **开机不再弹出 SIM PIN 界面**，只需要输入锁屏密码。
- **解锁后自动验证 PIN**，换卡、热插卡也能自动处理。
- **按卡记 PIN**：按 SIM 卡的 ICCID 分别保存，换卡不会用错 PIN。
- **不会把卡试锁**：同一张卡每次插入最多自动尝试 1 次，失败就停下，等你保存新的 PIN。
- **PUK 手动处理**：卡被锁成 PUK 状态时会通知你，可以在应用里输入 PUK 和新 PIN。
- 「跳过开机 SIM PIN 界面」和「后台自动验证」各有一个开关；界面支持 11 种语言。

## 原理

HyperOS 的锁屏里有一个隐藏设置 `sim_lock_enable`，设为 `1` 时开机不会显示 SIM PIN 界面。模块安装后会打开它。

开机后，模块以 root 启动一个后台进程，每 3 秒检查一次 SIM 卡和锁屏状态。发现有卡需要 PIN、并且手机已经解锁时，就读取这张卡保存的 PIN，通过系统电话服务提交验证。

PIN 存在应用的凭据加密存储里，所以必须等开机后第一次解锁，后台才读得到。这是有意的设计：没解锁之前，SIM 卡也保持锁定。

## 需要注意

- 需要 Root，目前只在 Xiaomi 15 Pro（xiaomi.eu HyperOS 3.0，SukiSU Ultra）上测试过。
- 「跳过开机界面」只在小米系统上有效；其他系统上自动验证理论上可用，但开机仍会先要求输入 SIM PIN。
- 开机后到第一次解锁前没有信号（紧急电话可以打）。
- PIN 以明文存在应用私有目录里，手机上任何拿到 root 的程序都能读到。
- 请确认你知道自己卡的 PUK 码。

完整的限制、风险和恢复方法请看项目的 [README](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN)。

## 下载

在 [Releases](https://github.com/GXGLoveYoimiya/Auto-SIM-PIN/releases) 下载 zip，用 root 管理器刷入后重启，再打开应用为每张卡保存 PIN。
