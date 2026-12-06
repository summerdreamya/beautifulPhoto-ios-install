# iOS 安装：用 SideStore（免费、不用每 7 天连电脑）

「美好时光」是一个记录孩子成长的家庭相册 App。它的 iOS 安装包（`beautifulphoto-<版本>.ipa`）没有签名，需要用自己的 Apple ID 签名后才能装到 iPhone 上。

SideStore 是免费的签名安装工具：

- 第一次安装要用一次电脑。
- 之后续签、装新版本都在手机上完成。

免费 Apple ID 签名的 App 每 7 天要续签一次。SideStore 会在后台自动续签，也可以在手机上点一下手动续签。

> 步骤依据 SideStore 官方文档（[准备](https://docs.sidestore.io/docs/installation/prerequisites)、[安装](https://docs.sidestore.io/docs/installation/install)），整理于 2026-12-06。官方流程以后可能会变，对不上时以官方文档为准。

## 目录

- [准备](#准备)
- [第一步：电脑上装 iTunes 和 iloader](#第一步电脑上装-itunes-和-iloader)
- [第二步：手机上装 LocalDevVPN](#第二步手机上装-localdevvpn)
- [第三步：用 iloader 把 SideStore 装到手机上](#第三步用-iloader-把-sidestore-装到手机上)
- [第四步：手机上信任、打开开发者模式](#第四步手机上信任打开开发者模式)
- [第五步：第一次打开 SideStore](#第五步第一次打开-sidestore)
- [第六步：装美好时光](#第六步装美好时光)
- [以后怎么用](#以后怎么用)
- [要注意](#要注意)
- [常见问题](#常见问题)

## 准备

- iPhone 系统 **iOS 15 及以上**，并且设置了锁屏密码。
- 一台 **64 位 Windows** 电脑（只有第一次安装需要）。
- 一个 **Apple ID**。可以就用自己的，不一定非要是手机上登录的那个。
- 手机和电脑连着 **Wi-Fi**，用流量不行。

## 第一步：电脑上装 iTunes 和 iloader

1. **iTunes**：建议从 Apple 官网下载 Windows 64 位版：<https://www.apple.com/itunes/download/win64>。
   - 装不上的话，可以试试微软商店里的 [iTunes](https://apps.microsoft.com/store/detail/9PB2MZ1ZMB1S) 或 [Apple Devices](https://apps.microsoft.com/detail/9np83lwlpz9k)。
2. **iloader**：下载安装包 <https://github.com/nab138/iloader/releases/latest/download/iloader-windows-x64.msi>，双击安装。

## 第二步：手机上装 LocalDevVPN

1. 在 App Store 里搜 **LocalDevVPN** 并安装：<https://apps.apple.com/app/localdevvpn/id6755608044>。
2. 打开后点 **Connect**。弹出「允许添加 VPN 配置」时点 **允许**，并输入锁屏密码。

这个 VPN 只在手机本机内部用，不会把流量转到别的地方。以后用 SideStore **安装、更新、续签时都要先打开它**，平时可以关掉。

> 中国区 App Store 如果搜不到 LocalDevVPN，先停在这一步，不要随便装同名的其他 App。

## 第三步：用 iloader 把 SideStore 装到手机上

1. 用数据线把 iPhone 连到电脑，解锁手机。弹出「要信任此电脑吗」就点 **信任**，并输入锁屏密码。
2. 打开 **iloader**，**登录你的 Apple ID**。密码和双重认证验证码都由自己输入；账号区分大小写。
3. 在设备列表里选中你的 iPhone。
4. 点 **Install SideStore (Stable)**，等它装完。

## 第四步：手机上信任、打开开发者模式

1. 设置 → 通用 → **VPN 与设备管理** → 在「开发者 App」下面点你的 Apple ID → **信任**，再点一次 **信任** 确认。
2. 如果提示需要开发者模式（或者出现「允许并重新启动」）：设置 → 隐私与安全性 → 拉到最下面 → **开发者模式** → 打开。手机会重启，重启后再确认一次。

## 第五步：第一次打开 SideStore

1. 先打开 **LocalDevVPN**，点 **Connect**。
2. 打开 **SideStore**，登录和 iloader 里 **同一个** Apple ID。
3. 进入 **My Apps**，点 SideStore 旁边的 **「7 DAYS」**，做第一次续签，把设置完成。
4. 如果问要不要撤销或新建签名证书，点 **Yes** / **Refresh Now**。
5. 手机会自动回到桌面并弹出一条通知，几秒钟后 SideStore 就能用了。

到这一步，电脑就用不上了，数据线可以拔掉。

## 第六步：装美好时光

1. 拿到最新版的 `beautifulphoto-<版本>.ipa`，存到 iPhone 的 **「文件」** App 里：
   - 安装包在美好时光主仓库的 [Releases](https://github.com/summerdreamya/beautifulPhoto/releases/latest) 里。主仓库是私有的，要用有访问权限的 GitHub 账号登录才能下载；
   - 没有权限的话，向维护者要安装包，用微信、AirDrop 传到手机，存进「文件」。
2. 打开 **LocalDevVPN** → **Connect**。
3. 打开 **SideStore** → **My Apps** → 点左上角的 **「+」** → 在「文件」里选这个 IPA → 等它装好。
4. 回到桌面，打开「美好时光」。

## 以后怎么用

- **续签**：SideStore 会在后台自动续签。也可以隔几天打开一次 SideStore，先连 LocalDevVPN，再在 **My Apps** 里点 App 旁边剩余的天数，手动续签。这一步不用电脑。
- **装新版本**：iOS 版没有 App 内更新，有新版本时按 [第六步](#第六步装美好时光) 下载新的 IPA，用「+」再装一次，覆盖旧的，**数据保留**。
- **过期了**：超过 7 天没续签，App 会打不开，但不会被删、数据也还在。连上 LocalDevVPN，在 SideStore 里续签一下就能接着用。

## 要注意

- 免费 Apple ID **最多同时装 3 个**自己签名的 App，SideStore 自己占 1 个；**一周内最多装 10 个不同的 App**。
- **配对文件可能失效**：iPhone 升级系统、还原后，偶尔也会无缘无故失效。表现是 SideStore 续签或安装时报错。重新连一次电脑，用 iloader 重新处理一下就好（见官方文档的配对文件说明）。
- **之前用 Sideloadly 装过美好时光**：SideStore 装的可能会是另一个 App，数据不会自动带过去。先在旧的那个里用 **我的 → 备份** 导出一份，用 SideStore 装好后再恢复，最后删掉旧的。
- **桌面小组件 iOS 暂时用不了**：免费签名不支持小组件需要的权限。
- 不要用网上的「免费签名」「企业证书安装」：证书经常被吊销导致闪退，而且等于把 App 交给陌生人签名。App 里有照片和疫苗记录，有隐私风险。

## 常见问题

**iloader 认不到手机**
确认装的是 Apple 官网的 iTunes，换一根数据线或换一个 USB 口，手机要解锁并点过「信任此电脑」。

**SideStore 续签、安装时报错**
先确认 LocalDevVPN 是连着的、手机连的是 Wi-Fi。还不行，多半是配对文件失效，连电脑用 iloader 重新处理。

**打开 App 提示「无法验证 App」或闪退**
多半是过期了，到 SideStore 里续签。第一次装完闪退，检查第四步的「信任」和「开发者模式」是否都做了。

**iloader 本身的问题**
SideStore 官方说明，iloader 的问题要去 idevice 的 Discord 反馈，不归 SideStore 管。也可以把报错截图发给美好时光的维护者。
