<p align="center">
  <img src="docs/images/icon.png" alt="琥珀金色的 βLink 图标" width="76">
</p>

<h1 align="center">βLink · 贝塔校园网助手</h1>

<p align="center">无春夏 &nbsp; · &nbsp; Windows 10 / 11 &nbsp; · &nbsp; 北理工 BIT-Web 自动登录与断线重连</p>

<p align="center">
  <strong><a href="https://github.com/busterclun/BetaLink/releases/latest/download/BetaLink-Windows.zip">下载 Windows 免安装版</a></strong>
  &nbsp; · &nbsp; <a href="https://github.com/busterclun/BetaLink/releases/latest">版本说明与校验值</a>
  &nbsp; · &nbsp; <a href="https://github.com/busterclun/BetaLink/issues">反馈问题</a>
</p>

连上北京理工大学的 `BIT-Web` 后，βLink 会检查外网是否可用。需要认证时，它会用你本人的上网账号登录。已经在线时，它会跳过登录，在系统托盘继续监测。

> [!IMPORTANT]
> 这是独立开发的工具，未经学校官方认证。北理工网关使用 HTTP，校验页面和脚本仍无法排除网络冒充、窃听等风险。只在可信的校内网络使用，遵守学校的网络管理规定。

## 从 CampusLink 升级

右键托盘里的旧版图标，选择「退出程序」。解压新版后打开 **βLink.exe**，同一个 Windows 用户可以沿用已保存的配置。如果需要自启，请勾选「登录 Windows 后自启」，再点一次「连接并开启自动重连」，将启动路径更新到新版。无需清除记录。

## 第一次使用

1. 下载 [BetaLink-Windows.zip](https://github.com/busterclun/BetaLink/releases/latest/download/BetaLink-Windows.zip)，右键选择「全部解压」，放到准备长期保留的文件夹。
2. 在 Windows 的 Wi-Fi 列表里手动连接一次 **BIT-Web**，建议勾选「自动连接」。
3. 双击金色 Wi-Fi 图标的 **βLink.exe**。界面标题旁会显示「无春夏」印章。输入本人的校园网上网账号和密码。
4. 在自己的电脑上，需要开机后自动登录、锁屏后保持联网时，保留三个勾选项。点击「连接并开启自动重连」，核对网络和风险提示后再确认。
5. 看到「网络畅通」即可关闭窗口。双击右下角托盘图标能重新打开界面，右键可以暂停或退出。

<p align="center">
  <img src="docs/images/main.png" width="410" alt="带无春夏印章的 βLink 主窗口，包含上网账号、密码、自启和保持唤醒选项">
</p>

## 程序在什么时候会重连

| 情况 | 程序行为 |
| --- | --- |
| 登录 Windows | 勾选记住凭据和自启后，程序会在当前用户登录系统后启动。 |
| 互联网可用 | 约每 45 秒检查一次，跳过重复认证。 |
| Wi-Fi 断开 | 尝试使用 Windows 已保存的同名无线配置连接。已连其他 Wi-Fi 时不会强行切网。 |
| 网关要求认证 | 核对网络、登录地址和页面，再尝试认证。提交后重新检查外网。 |
| 密码被拒绝或出现人工验证 | 暂停自动提交。若提交结果不明，先只检查网络，避免连续重试。 |
| 锁屏或关闭显示器 | 选中保持唤醒后，程序在监测目标 Wi-Fi 时请求阻止自动睡眠。使用电池时耗电会增加。 |
| 合盖睡眠、休眠或关机 | 程序无法继续运行。电脑唤醒后会重新检测。 |

## 隐私和安全

- 勾选「记住账号密码」后，程序使用 Windows DPAPI 按当前用户加密配置，保存在 `%LOCALAPPDATA%\Qiuye\CampusLink\settings.dat`。多人共用同一个 Windows 账号时，请取消记住密码。
- 认证页使用独立的 WebView2 InPrivate 会话。外网检测访问 Microsoft 联网检测页和备用 Apple 测试页，检测请求不携带校园网凭据。
- 分享时请直接转发原始 ZIP 或本仓库的下载链接。请勿分享个人配置目录、认证请求、Cookie 或带账号的截图。
- 程序未做代码签名。请核对下载来源及 [发布页](https://github.com/busterclun/BetaLink/releases/latest) 中的 SHA-256 校验值，保留 Windows 安全防护。

## 常见问题

**已经显示「网络畅通」，为什么输入错误密码也能用？**<br>
当前电脑已经能够访问外网时，程序不会提交密码。等下次需要认证时才会使用新凭据。

**登录成功后还是不能上网怎么办？**<br>
先暂停监测，按照[北理工无线网接入指南](https://itc.bit.edu.cn/its/zxbl/f2c0c8e939ce4e9cace880d5403fe4b5.htm)在浏览器访问 `http://www.bit.edu.cn/`，跟随跳转完成认证。也请检查余额、设备数量限制和校园网维护通知。若提示认证页变化，请手动登录并反馈。

**其他学校可以用吗？**<br>
默认配置适配北理工 BIT-Web。其他学校可通过「更改网络」填写 Wi-Fi 名称、校方最终 HTTPS 登录地址，以及账号框、密码框、提交按钮的 CSS 选择器。仅适用于简单的同站点网页表单，标准表单需使用 POST。跨站统一认证、扫码、验证码、802.1X 和专用客户端需另行处理。

**打不开程序，或提示运行时缺失怎么办？**<br>
请先完整解压。程序需要 [.NET Framework 4.8](https://dotnet.microsoft.com/download/dotnet-framework/net48) 和 [Microsoft Edge WebView2 运行时](https://developer.microsoft.com/microsoft-edge/webview2/)，无需 Python。

**下载后找不到 βLink.exe 怎么办？**<br>
本仓库公开使用说明、界面预览和免安装程序，应用源码未公开。GitHub 的「Code → Download ZIP」及自动生成的「Source code」只包含仓库文档和配图。请在 [Releases](https://github.com/busterclun/BetaLink/releases/latest) 中下载 **BetaLink-Windows.zip**。

**如何取消自启或移除程序？**<br>
暂停监测后取消「登录 Windows 后自启」并重新连接。若还想删除本机的登录配置，请在原位置使用「清除记录」，退出托盘程序后删除解压目录。清除记录不会注销校园网账号。

## 反馈问题

请在 [Issues](https://github.com/busterclun/BetaLink/issues) 中说明 Windows 版本、程序版本、出问题的步骤和界面提示。截图前请遮盖账号、密码、IP 地址、手机号码和认证链接参数。
