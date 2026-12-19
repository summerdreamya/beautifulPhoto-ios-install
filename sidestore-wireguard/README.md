# 在 iPhone 上用 SideStore 和 WireGuard 安装美好时光

[返回安装方式总览](../README.md) · [只看续签和更新](#续签和更新) · [遇到报错](#遇到报错)

2026 年 12 月 19 日整理。适合在 App Store 搜不到 LocalDevVPN、能下载 WireGuard 的用户。首次用 Windows 电脑安装 SideStore，之后通常可以直接在 iPhone 上续签和更新。

**这次走通的流程**用的是 Windows、iloader 2.4.5、SideStore 和 WireGuard。SideStore 手动刷新成功后显示 `7 DAYS`，再安装修正了英文注册名的 2.6.3 IPA，打开美好时光并登录成功。**后台自动续签还没有经过一个完整周期验证。**

> 已经装好 SideStore 并能刷新？直接看[安装美好时光](#安装美好时光)。已有旧版？先看[覆盖更新](#覆盖更新)，保留旧版和数据。

## 准备下载

| 在哪里操作 | 下载什么 | 用来做什么 |
| --- | --- | --- |
| Windows 电脑 | [iTunes 64 位](https://www.apple.com/itunes/download/win64) | 提供苹果设备驱动。已能在 iloader 看到 iPhone 的话，可以跳过这一步 |
| Windows 电脑 | [iloader Windows x64 安装包](https://github.com/nab138/iloader/releases/latest/download/iloader-windows-x64.msi) · [其他版本](https://github.com/nab138/iloader/releases/latest) | 把 SideStore 装到 iPhone 上 |
| iPhone | [WireGuard](https://apps.apple.com/app/wireguard/id1441195209) | 导入 SideStore 生成的本机连接配置 |
| iPhone | [美好时光最新版 IPA](https://github.com/summerdreamya/beautifulPhoto/releases/latest) | 展开 Assets，下载后缀为 `.ipa` 的文件。主仓库是私有的，没有访问权限可向维护者索取 |

准备一根能传数据的线，手机连上 Wi-Fi。电脑上已有爱思助手也可以按这篇操作，无需再用爱思助手给美好时光签一次名。

**分清两个账号。** 电脑 iloader 和手机 SideStore 使用同一个 Apple 账号签名，可以与手机上的 iCloud 账号不同。美好时光里登录的是自己的应用账号。不要把 Apple 密码、验证码、设备配对文件或 WireGuard 配置发给别人。

## 第一次用电脑装 SideStore

1. 用数据线连接 iPhone，解锁手机。出现「要信任此电脑吗」时确认是自己的电脑，再点「信任」并输入锁屏密码。
2. 在电脑打开 iloader，确认设备旁显示 `USB` 和「已选择」。没有看到设备时，先检查线缆、信任提示和苹果驱动，再点「刷新」。
3. 在左侧 **Apple ID** 填签名用的账号和密码，点「登录」。按提示完成双重认证。
4. 在「快捷安装」点 **SideStore（稳定版）**，等待安装完成。此时先不用点「导入 IPA」。
5. 在 iPhone 打开「设置 → 通用 → VPN 与设备管理」，在「开发者 App」下选择刚才的签名账号，按提示「信任」或「允许并重新启动」。
6. iOS 16 及以上如提示需要开发者模式，进入「设置 → 隐私与安全性 → 开发者模式」开启，重启后再次确认。

**检查点**　手机桌面能打开 SideStore。先保留数据线连接，等第一次刷新成功再拔。

## 配置 WireGuard

下面都在 iPhone 上完成。使用 SideStore 自己导出的配置，无需从网上找配置文件，也不用同时连接 LocalDevVPN。

1. **在 SideStore 导出。** 打开右下角 `Settings` → `User Customizations` → `Export WireGuard Config`，选「存储到文件」，记住位置。
2. **在 WireGuard 导入。** 点右上角 `+` →「从文件或压缩包创建」，选择刚保存的配置。按提示允许添加 VPN 配置，输入锁屏密码。
3. **在 SideStore 打开服务。** 返回 `Settings` → `User Customizations`，开启 `EMProxy (WireGuard) Server`。点 `Restart Now`，重新打开 SideStore。
4. **启动 EMProxy。** 在 SideStore 进入 `Settings` → `Developer Options`，点 `Start EMProxy`。
5. **接通隧道。** 打开 WireGuard，开启刚导入的 SideStore 配置，确认开关变绿。若有其他 VPN 正在连接，先断开，避免切走这个隧道。

不同版本的菜单可能有变化。如果找不到导出配置或 EMProxy 开关，先核对 [SideStore 项目给出的 WireGuard 步骤](https://github.com/SideStore/SideStore/issues/1826)。

## 首次登录和刷新

1. 保持 Wi-Fi 和 WireGuard 的 SideStore 隧道开启。进入 SideStore 的 `Settings`，用刚才在 iloader 里用的 Apple 账号登录。
2. 如果一直转圈，先退出并重新打开 SideStore，看看 `Settings` 里是否已经显示账号。这次重新打开后就显示已登录了。
3. 进入底部 **My Apps**，点 SideStore 右侧的剩余天数。即使已经写着 `7 DAYS`，首次也要点一次。
4. 等进度结束。确认没有新的失败提示，SideStore 旁显示 **7 DAYS**。如果刷新后回到桌面，重新打开查看即可。

现在可以拔掉数据线。这里的 `7 DAYS` 表示 SideStore 的签名剩余时间，美好时光还要单独安装。

## 安装美好时光

1. 在 iPhone 上用 Safari 下载 IPA，或把电脑上的 IPA 传到手机后选「存储到文件」。例如 `beautifulphoto-2.7.0.ipa`。如果看到的是 `.apk`，请换成 iOS 文件。
2. 保持 Wi-Fi、EMProxy 和 WireGuard 的 SideStore 隧道可用。打开 **SideStore → My Apps → 左上角 +**，选择刚保存的 IPA。
3. 等安装结束。在 `My Apps` 里分别检查 SideStore 和美好时光（可能显示为 `BeautifulPhoto`）的剩余天数。
4. 回桌面打开美好时光，登录自己的美好时光账号。已使用过的账号如果提示输入记录密码，请使用原来的记录密码。

**关于中文名称**　旧版 2.6.3 原包曾因中文名称注册失败。这次用英文注册名的修正版完成了安装。2.7.0 的安装包已内置英文注册名 `BeautifulPhoto` 和简体中文桌面名称「美好时光」，不需要自行修改 IPA。

## 续签和更新

### 到期前续签

- 免费签名通常有效 7 天。建议每隔几天打开 `My Apps` 检查两项，别等 SideStore 自己过期。
- 连 Wi-Fi，确认 WireGuard 的 SideStore 隧道已开启。如重启后连接失败，回到 `Settings → Developer Options` 再点 `Start EMProxy`。在 `My Apps` 点 `Refresh All` 或分别点两项右侧的天数，等刷新完成。
- 想尝试后台续签，可在「设置 → 通用 → 后台 App 刷新」允许 SideStore 后台刷新。网络、隧道及系统调度都会影响结果，开启开关后仍需检查天数。
- 平时使用美好时光可以关闭 WireGuard。安装、更新、手动续签前重新开启。关闭隧道可能影响后台续签。
- 如果 SideStore 已经过期打不开，可能需要重新连接电脑，通过 iloader 用原签名账号重装 SideStore，再刷新美好时光。先保留美好时光。

### 覆盖更新

**刷新天数只会续签。** 当前 iOS 版没有 App 内更新入口。已经安装的用户按下面操作，通常无需再连接电脑。

1. 更新前在美好时光「我的 → 备份」导出备份，保存到 App 外。**不要先卸载旧版。**
2. 从[主仓库 Releases](https://github.com/summerdreamya/beautifulPhoto/releases/latest) 下载新版 IPA，存到手机「文件」。
3. 使用原来的签名账号和同一应用标识的安装包，连接 Wi-Fi，开启 WireGuard 的 SideStore 隧道，按需启动 EMProxy。
4. 在 **SideStore → My Apps → +** 选择新版 IPA，等待覆盖安装。打开美好时光核对版本、照片和记录。如果出现两个图标，先确认哪一份有原数据，暂时都保留。

## 遇到报错

先看 SideStore 里 `Settings → Error Log` 最新一条错误的时间和完整内容。旧的登录失败记录仍可能留在列表里。

| 现象 | 先这样做 |
| --- | --- |
| iloader 收不到验证码 | 检查登录了签名账号的受信任设备，包括已经开机联网的 Mac。在自己发起的登录提示上点「允许」。如有「未收到验证码」选项，可改发短信或接听电话。[Apple 获取验证码说明](https://support.apple.com/zh-cn/102606) |
| iloader 登录停在 `Provisioning required` | 这行本身只是进度信息。先看后续报错。若一直失败，检查网络，可尝试把 iloader 下方的 Anisette 服务器从默认项换到内置的 `StikStore` 后重试。避免填写陌生的自定义服务器 |
| iPhone 提示「不受信任的开发者」 | 回到「设置 → 通用 → VPN 与设备管理」，只信任自己刚用于签名的账号 |
| SideStore 一直转圈、提示会话过期或 `You are not signed in` | 先重开 SideStore 检查登录状态。仍未登录时用原签名账号重试，登录后先刷新 SideStore |
| `DeveloperPortalError 10` 同时提到 `appIdName` 和「美好时光」 | 旧包的中文注册名被拒绝。改用 2.7.0 或更新的兼容包，在 My Apps 重新选 IPA。只改文件名没有用 |
| `OperationError 1006`，提示无法确定 UDID | 核对连接后仍报同一码，再按下方步骤重新配对。普通登录失败不用先清空配对 |

### 安装时提示 Your session has expired. Please log in. (-1)

先检查 SideStore 与 Apple 的登录会话。这个错误本身不能说明 IPA 损坏。保留已安装的美好时光，不用退出 iCloud，也不必先重置配对文件。

1. 完全退出 SideStore，再打开。在 `Settings` 里检查签名账号。若尚未登录，点 `Sign In`。若已显示账号却仍提示 `-1`，在 SideStore 里点账号 → `Sign Out`，用原来的签名账号重新登录。
2. 连接 Wi-Fi，确认 EMProxy 已启动，WireGuard 的 SideStore 隧道已开启。在 `My Apps` 中先点 **SideStore 自己**右侧的剩余天数。
3. 如果刷新成功并显示 `7 DAYS`，点 `+` 重新选择新版 IPA。如果刷新 SideStore 自己也报 `-1`，先按下一节检查 Anisette 认证设置，再登录并刷新，无需反复下载安装包。
4. 如果只有安装 IPA 失败，请看 `Settings → Error Log` 最上面一条新错误，按新的错误码处理。[SideStore 同类问题讨论](https://github.com/SideStore/SideStore/issues/1646)

### SideStore 登录返回 503

如果重开后仍未登录且持续出现 503，按 [SideStore 登录故障说明](https://docs.sidestore.io/docs/troubleshooting/common-issues.html) 排查。下列设置都在手机 SideStore 中，登录正常时不用改。

1. 在 `Settings → User Customizations` 关闭 `On-Device Anisette`。
2. 在 `Settings → Anisette Servers` 选 `SideStore (new)`，关闭 `Enable Auto Rotation`。
3. 在 `Settings → User Customizations → Anisette Client Config` 滑到底部，在 `Remote Server Sync` 下点 `Fetch`（如有），再点 `Save as Overrides`。
4. 返回 `User Customizations`，点 `Reset adi.pb (keep headers)`，再登录。如仍失败，可按官方说明改用 `SideStore (Windows ADI)` 重试。

### 确认是 1006 时重新配对

1. 在手机 SideStore 的 `Settings` 底部点 `Reset Pairing File`。
2. 用数据线连接解锁的 iPhone。在电脑 iloader 点 `Delete Stored Pairing`，刷新设备，重新选择手机并确认信任。
3. 点「管理配对文件」或按 `Ctrl+P`，在 SideStore 旁点 `Place`。
4. 重新打开 SideStore，启动 EMProxy 并连接 WireGuard，再刷新一次。详见 [SideStore 错误代码说明](https://docs.sidestore.io/docs/troubleshooting/error-codes)。

[SideStore 安装准备](https://docs.sidestore.io/docs/installation/prerequisites) · [首次安装和刷新](https://docs.sidestore.io/docs/installation/install.html) · [返回安装方式总览](../README.md)
