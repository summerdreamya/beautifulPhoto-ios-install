# 美好时光 iPhone 安装指南

「美好时光」是一款记录孩子成长的家庭相册 App。安装包需要用自己的 Apple ID 签名。下面两种方式选一种即可，免费签名每次有效 **7 天**。

> **2026-12-19 实测通过**　如果搜不到 LocalDevVPN，请看 [用 SideStore 和 WireGuard 安装美好时光](./sidestore-wireguard/README.md)。从 Windows 安装、手机配置到首次刷新都有步骤，另附[覆盖更新](./sidestore-wireguard/README.md#覆盖更新)和[常见报错](./sidestore-wireguard/README.md#遇到报错)。

| 你想怎么用 | 选哪种方式 | 到期前怎么续签 |
| --- | --- | --- |
| 电脑已有爱思助手，想先装上试试 | [爱思助手](#爱思助手安装) | 连电脑重新签名并安装 |
| 手机能下载 WireGuard | [SideStore + WireGuard](./sidestore-wireguard/README.md) | 手机连 Wi-Fi，开启 SideStore 隧道，在 My Apps 刷新 |
| 手机已有 LocalDevVPN | [SideStore + LocalDevVPN](#sidestore-安装) | 手机连 Wi-Fi 和 LocalDevVPN，可后台尝试续签，也可手动刷新 |

**先准备安装包**。美好时光需要 iOS 15.1 或更高版本。在[主仓库的 Releases](https://github.com/summerdreamya/beautifulPhoto/releases/latest) 下载 `beautifulphoto-<版本>.ipa`（例如 `beautifulphoto-2.7.0.ipa`）。主仓库是私有的，打不开时请向维护者索取 IPA 文件。`.apk` 是安卓版。

**手机上已有美好时光？** 换安装方式或更新前，先在「我的 → 备份」导出数据，保存到 App 之外。确认新版本能正常读取照片和记录后再处理旧版。

## 爱思助手安装

用 Windows 电脑完成签名和安装。手机上无需安装 SideStore 或 LocalDevVPN，电脑也无需安装 iloader。

### 连接手机并签名

1. 把 IPA 存到电脑上。打开[爱思助手电脑版](https://www.i4.cn/)，用数据线连接 iPhone。解锁手机，按提示点「信任」，确认电脑能显示这台 iPhone 的设备信息。
2. 在「工具箱」中找到「IPA 签名」（部分版本叫「IPA 文件签名」或「iOS 签名」）。点「添加 IPA 文件」，选择刚下载的美好时光安装包。
3. 选择「使用 Apple ID 签名」→「添加 Apple ID」，确认设备标识对应这台 iPhone。只在自己信任的电脑上操作，按提示自行输入账号、密码和双重认证验证码，不要把这些信息发给别人。
4. 同时勾选安装包和 Apple ID，点「开始签名」。成功后点「签名文件保存到」旁的「打开」，找到**新生成的 IPA**。

### 安装并首次打开

1. 在爱思助手的「应用游戏」里点「导入安装」，选择上一步**签名后的 IPA**。如果选回最初下载的文件，安装会失败。
2. 在 iPhone 上打开「设置 → 通用 → VPN 与设备管理」，在「开发者 App」下选择签名时用的 Apple ID，按提示信任或允许并重新启动。
3. iOS 16 及以上，进入「设置 → 隐私与安全性 → 开发者模式」，打开后按提示重启并确认。
4. 回到桌面打开「美好时光」。能正常打开就可以拔掉数据线了。

### 爱思助手续签和更新

- **续签**建议在第 5 或第 6 天连电脑，用同一个 Apple ID 给原始 IPA 重新签名，再安装到同一台手机。这个流程需要电脑，手机不会自动续签。
- **更新**时改用新版 IPA，重复上面的签名和安装步骤。
- **已过期或覆盖失败**时，先保留手机里的旧 App，避免丢失本地数据。检查签名账号、设备标识和安装包是否正确。如果提示必须卸载，先确认已有可用备份。

参考爱思助手的[图文签名教程](https://www.i4.cn/news/tools_38195.html)和[常见报错处理](https://helper.i4.cn/news/apple_55902.html)。

## SideStore 安装

首次安装需要电脑。日常续签和更新可以在手机上完成。后台续签可能失败，建议到期前在 My Apps 查看 SideStore 和美好时光的剩余天数。


> 步骤依据 SideStore 官方文档（[准备](https://docs.sidestore.io/docs/installation/prerequisites)、[安装](https://docs.sidestore.io/docs/installation/install)），整理于 2026-12-06。官方流程以后可能会变，对不上时以官方文档为准。

### SideStore 目录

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

- iPhone 系统 **iOS 15.1 及以上**，并且设置了锁屏密码。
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

> 如果搜不到 LocalDevVPN，请改用 [WireGuard 方案](./sidestore-wireguard/README.md)。只需选择一种连接方式。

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

- **续签**：SideStore 会尝试在后台续签，届时手机需要连上 Wi-Fi 和 LocalDevVPN。也可以隔几天打开一次 SideStore，先连 LocalDevVPN，再在 **My Apps** 里点 App 旁边剩余的天数，手动续签。这一步不用电脑。
- **装新版本**：iOS 版没有 App 内更新，有新版本时按 [第六步](#第六步装美好时光) 下载新的 IPA，用「+」再装一次，用同一个 Apple ID 覆盖安装，操作前请先备份。
- **过期了**：超过 7 天没续签，App 会打不开，但不会被删、数据也还在。如果 SideStore 还能打开，连上 LocalDevVPN 后尝试续签。如果 SideStore 也已过期，可能需要重新连接电脑用 iloader 安装 SideStore。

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
