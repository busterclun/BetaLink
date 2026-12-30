<p align="center">
  <img src="docs/images/icon.png" alt="βLink 金色 Wi-Fi 图标" width="72">
</p>

<h1 align="center">βLink · 贝塔校园网助手</h1>

<p align="center">北京理工大学有线校园网与 BIT-Web 自动登录、断线重连工具</p>
<p align="center">Windows 10 / 11　·　免安装　·　无春夏</p>

<p align="center">
  <strong><a href="https://github.com/busterclun/BetaLink/releases/latest/download/BetaLink-Windows.zip">下载 Windows 免安装版</a></strong>
  　·　<a href="https://github.com/busterclun/BetaLink/releases/latest">更新说明与校验值</a>
  　·　<a href="https://github.com/busterclun/BetaLink/issues">反馈问题</a>
</p>

**v1.1.0 新增有线网络和自动识别。** 宿舍用网线、教室用 Wi-Fi，可以选择「自动识别」，两种连接共用一套校园网上网账号和密码。已经能访问外网时，程序会跳过登录。

> [!TIP]
> **从旧版升级**　先从托盘退出旧程序，再解压并打开新版。同一 Windows 用户可沿用原配置。旧配置会保留无线模式。需要使用网线时，选「自动识别」或「有线网络」，确认自启选项，再点一次「连接并开启自动重连」并确认授权。

## 选择连接模式

| 自动识别 | 有线网络 | 无线网络 |
| :---: | :---: | :---: |
| [![自动识别，当前已连接 BIT-Web](docs/images/main.png)](docs/images/main.png) | [![有线网络，网线已接入，等待 IPv4 地址和网关](docs/images/wired.png)](docs/images/wired.png) | [![无线网络，当前已连接 BIT-Web](docs/images/wifi.png)](docs/images/wifi.png) |
| 新用户默认。优先用网线，拔线后尝试 BIT-Web。 | 只使用有线网卡。图中正等待分配地址。 | 只使用指定的校园 Wi-Fi。 |

点击截图可以查看大图。右上角的「无春夏」已改为浅灰色小字。

- **自动识别**会跳过尚未取得有效 IPv4 地址和网关的网线。如果有线无法上网且找不到认证页，会暂时尝试 BIT-Web，约 90 秒后再检查有线。
- **有线网络**从校内网关 `http://10.0.0.55/` 查找认证页。拔线后等待重新接入，不会尝试连接 Wi-Fi。
- **无线网络**在 Wi-Fi 断开时尝试用 Windows 保存的配置连接 BIT-Web。已连接其他 Wi-Fi 时不会强制切换。

三种模式只控制 βLink 的网络检测和认证，不会禁用网卡或修改 Windows 路由。需要换模式时，先点「暂停自动重连」，选好模式后再次连接。

## 第一次使用

1. 下载 [BetaLink-Windows.zip](https://github.com/busterclun/BetaLink/releases/latest/download/BetaLink-Windows.zip)，右键选择「全部解压」，放到准备长期保留的文件夹。
2. 接入校园网线。如需使用无线，请先在 Windows 中手动连接一次 **BIT-Web**，保留该无线配置。
3. 双击金色图标的 **βLink.exe**，选择模式，输入本人的上网账号和密码。
4. 在个人电脑上，需要自启和锁屏重连时，勾选「记住账号密码」「登录 Windows 后自启」「锁屏或熄屏时阻止自动睡眠」。
5. 点击「连接并开启自动重连」，核对网络和授权范围。看到「网络畅通」后，可以关闭窗口。双击托盘图标能重新打开，右键可以暂停或退出。

> [!IMPORTANT]
> 本工具独立开发，未经学校官方认证。北理工认证网关使用 HTTP。程序会核对网卡、登录地址、网页和脚本，仍无法排除网络冒充或窃听风险。请仅在可信的校内网络启用。接入其他场所的网线前请暂停监测，或提前改为无线模式并重新连接。

## 后台运行与重连

| 情况 | 程序行为 |
| --- | --- |
| 登录 Windows | 记住凭据并启用自启后，程序在当前用户登录后从托盘启动。移动程序后请在新位置重新启用一次自启。 |
| 已经在线 | 约每 45 秒检查一次外网。此时不会提交新密码，也不会注销原账号。 |
| 插拔网线或地址变化 | 提前复查连接。认证时检测到网卡、地址或网关变化，会停止本次操作并重新判断。 |
| 认证被拒绝或需要人工验证 | 暂停自动提交。若提交结果不明，先只复查该连接，避免重复登录。 |
| 锁屏或关闭显示器 | 勾选保持唤醒后，在监测所选连接期间请求阻止自动睡眠。使用电池时耗电会增加。 |
| 睡眠、休眠或关机 | 期间无法运行。电脑唤醒后会重新检测。 |

## 常见问题

**插上网线后一直显示「正在等待有线网络」怎么办？**<br>
请检查 Windows 的以太网状态。若 IPv4 地址以 `169.254.` 开头或没有默认网关，请检查网线、墙上网口和学校的地址分配服务。打开 Wi-Fi 时能访问登录页，也可能是无线网卡在传输数据。

**登录成功后还是不能上网怎么办？**<br>
先暂停监测。有线网络可在校内打开 `http://10.0.0.55/` 核对登录状态。无线网络请参考[北理工无线网接入指南](https://itc.bit.edu.cn/its/zxbl/f2c0c8e939ce4e9cace880d5403fe4b5.htm)。也请检查余额、设备数和校园网维护通知。若提示认证页变化，请手动登录并反馈。

**其他学校可以用吗？**<br>
三种模式面向北理工校园网。其他学校可在「更改网络」中配置指定 Wi-Fi、学校的 HTTPS 登录地址和表单选择器。仅适用于简单的同站点网页表单，标准表单需使用 POST。跨站统一认证、扫码、验证码、802.1X 和专用客户端需要另行处理。

**解压后没有程序，或双击打不开怎么办？**<br>
请下载 Release 中的 **BetaLink-Windows.zip**。GitHub 的「Code → Download ZIP」和自动生成的「Source code」压缩包只有文档与图片。应用源码未公开。运行需要 [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 和 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)，无需安装 Python。

**如何取消自启或移除程序？**<br>
暂停监测，取消「登录 Windows 后自启」并重新连接。如需移除本机配置，请在原位置使用「清除记录」，退出托盘程序后删除解压目录。清除记录不会注销学校的校园网账号。

## 隐私与反馈

- 勾选「记住账号密码」后，配置用当前 Windows 用户的 DPAPI 加密，保存在 `%LOCALAPPDATA%\Qiuye\CampusLink\settings.dat`。共用 Windows 账号时请勿记住密码。
- 认证页使用独立的 WebView2 InPrivate 会话。外网检测访问 Microsoft 联网检测页和备用 Apple 测试页，检测请求不携带校园网凭据。
- 程序未做代码签名。请保留 Windows 安全防护，核对[发布页](https://github.com/busterclun/BetaLink/releases/latest)中的 SHA-256 校验值。分享时只转发原始免安装 ZIP 或下载链接。
- 在 [Issues](https://github.com/busterclun/BetaLink/issues) 中反馈时，请说明 Windows 版本、程序版本、连接模式、复现步骤和提示信息。请遮盖账号、密码、IP、手机号和认证链接参数，不要上传配置文件、Cookie 或认证请求。
