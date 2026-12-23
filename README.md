# QQ2Bili

[下载 Tasker 项目](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prj.xml) · [Mini 源码](Mini.bsh) · [Web 源码](Web.bsh) · [English](README.en.md)

在 Android 上点开 QQ 聊天里的 B 站视频小程序、短链接或普通网址，自动交给**哔哩哔哩国际版**。Tasker 项目 **QQ Bilibili** 里有两个独立开关，可按需启用，无需复制链接。

| 在 QQ 中点开的内容 | 负责的配置与行为 |
| --- | --- |
| 视频小程序卡片 | **QQ Bilibili Mini** 从首屏路径提取 BV 号，构造视频网址 |
| `b23.tv` 短链接 | **QQ Bilibili Web** 将 QQ 开始加载的短网址或跳转后的 B 站网址交给国际版 |
| `www.bilibili.com` 等 B 站网址 | **QQ Bilibili Web** 将 QQ 开始加载的网址交给国际版 |
| QQ 安全提示、其他网站 | 不处理 |

QQ 页面可能短暂出现。遇到安全提示时，请自行判断是否继续。具体页面能否打开由国际版决定。

## 安装和升级

1. 安装 [Tasker](https://tasker.joaoapps.com/)、[Shizuku](https://shizuku.rikka.app/zh-hans/guide/setup/) 和国际版（`com.bilibili.app.in`）。启动 Shizuku，审阅配置后授权 Tasker 使用。
2. 升级前先停用旧版 **QQ2Bili** 或 **QQ Bilibili**。若还有 **QQ Web** 等网页规则，请让它们跳过下方列出的 B 站域名，以免重复跳转。此配置可独立使用，不包含其他网页的浏览器分流。
3. 下载 [QQ2Bili.prj.xml](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prj.xml)，保留文件后缀。在 Tasker 主界面长按底部的主页图标，选择「导入项目」，选中下载的文件。[Tasker 导入说明](https://tasker.joaoapps.com/userguide/en/faqs/faq-how.html)
4. 在底部切换到 **QQ Bilibili** 项目，按需启用 **QQ Bilibili Mini** 和 **QQ Bilibili Web**，点勾保存。分别从 QQ 聊天测试三种入口。若系统询问跨应用启动权限，请核对目标应用。XML 已内嵌代码，无需另装脚本。

## 工作原理

两条配置各有一个 Logcat 条目事件和一个内嵌的 Java 代码任务。两者均关闭 Grep 过滤器，仅监听指定组件，锁屏时跳过。Web 任务仍会在候选网址命中后短暂查询 QQ 的最新页面记录，核验来源。

- **Mini** 使用过滤文本 `=BV`。`[MiniSDK]minisdk-start_UIProxy` 匹配首屏含 `pages/video/video?bvid=BV…` 的记录，等待 650 毫秒后打开视频。3.5 秒内重复事件会被忽略，包括连续点击不同卡片。此分支不核验日志进程和时间，其他应用写入同格式日志可能误触发。仅提取 BV 号。
- **Web** 使用过滤文本 `onPageStarted:`。`WebLog_WebViewWrapper` 匹配 `onPageStarted:`。支持 `bilibili.com` 及其子域名，以及 `b23.tv`、`bili2233.cn`、`bili22.cn`、`bili23.cn`、`bili33.cn`。录屏时忽略虚拟显示屏的焦点。仅当 QQ 网页窗口在主屏幕（显示屏 0）获得焦点、网址与 QQ 应用 UID 下最新的页面记录一致且记录不超过 6 秒时尝试打开。同一窗口连续触发只处理一次。网址含查询参数时会一并传给国际版。

## 环境与排查

- 开发环境为 Android 17、HyperOS 4、QQ 9.1.76、Tasker 6.7.9、国际版 6.11.0。未验证其他机型和国内版。QQ 更新可能改变日志标签和路径。
- Shizuku 权限较大。脚本不读取剪贴板，不保存聊天内容或上传日志。反馈问题时请提供版本和入口类型，避免公开原始日志、带参数的私人链接或聊天截图。
- 重启后确认 Shizuku 已启动。若一段时间后失效，请检查系统是否冻结 Tasker。HyperOS 可尝试将 Tasker 省电策略设为「无限制」，可能增加耗电。

## 贡献者

- [Yermokhin](https://github.com/Yermohin) — 开发与维护
- [Ori (OpenAI Codex)](https://github.com/codex) — AI 辅助编程

[MIT 许可证](LICENSE) · 个人项目，与腾讯、哔哩哔哩及 Tasker 无隶属关系。
