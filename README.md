# QQ2Bili

[下载 Tasker 配置](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml) · [查看源码](QQ2Bili.bsh) · [English](README.en.md)

在 Android 上点开 QQ 聊天里的**哔哩哔哩视频小程序卡片**，自动用**哔哩哔哩国际版**打开同一条视频。

如果手机已经装了国际版，小程序里的「打开 App」却提示下载哔哩哔哩，可以试试这个配置。小程序会短暂出现，无需再点下载按钮，也不用复制链接。

| 在 QQ 里点了什么 | QQ2Bili 的行为 |
| --- | --- |
| 进入视频小程序的卡片，首屏路径带有 BV 号 | 尝试在国际版打开视频 |
| 打开网页的普通网址，如 `b23.tv`、`www.bilibili.com` | 不接管，仍按原有设置打开 |

判断依据是 QQ 实际打开的页面。即使卡片外观相似，小程序和网页也会触发不同的事件。

## 安装

1. 安装 [Tasker](https://tasker.joaoapps.com/) 和 [Shizuku](https://shizuku.rikka.app/zh-hans/guide/setup/)，确认已安装国际版（`com.bilibili.app.in`）。启动 Shizuku，审阅配置后授权 Tasker 使用。
2. 下载 [QQ2Bili.prf.xml](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml)。如果浏览器显示 XML 文本，长按下载链接保存文件，保留 `.prf.xml` 后缀。
3. 在 Tasker 主界面长按「配置文件」标签，选择「导入」，选中刚下载的文件。[Tasker 导入说明](https://tasker.joaoapps.com/userguide/en/faqs/faq-how.html)
4. 启用 **QQ2Bili**，点右上角的勾保存。在 QQ 聊天里点一张视频小程序卡片。如果系统询问是否允许 Tasker 启动其他应用，请核对目标是哔哩哔哩国际版。

XML 已内嵌代码，无需额外安装脚本、Root 或修改 QQ。随时可以在 Tasker 中关闭 **QQ2Bili**。

## 实测范围

原始配置已在 Android 17、HyperOS 4、QQ 9.1.76、Tasker 6.7.9 和哔哩哔哩国际版 6.11.0 上验证。跳转后的视频标题和作者与卡片一致。发布文件来自真机导出，调整了配置名称和代码排版，尚未在另一台设备上验证导入。

当前仅支持国际版。未适配 AV 号、直播、番剧和分 P 定位。

## 手动配置与工作原理

如果已导入 XML，无需重复创建。

| Tasker 设置 | 值 |
| --- | --- |
| 事件 | 系统 → Logcat 条目 |
| 组件 | `[MiniSDK]minisdk-start_UIProxy` |
| 过滤器 | `=BV` |
| Grep 过滤器 | 关 |
| 关联任务 | 代码 → Java 代码，粘贴 [QQ2Bili.bsh](QQ2Bili.bsh) 全文 |

任务从 `%lc_text` 中匹配含 `firstPage=` 的记录，提取 `pages/video/video?bvid=` 后的 BV 号。等待 650 毫秒后，通过 Android 的 `ACTION_VIEW` 将固定格式的视频网址交给国际版。锁屏时跳过，3.5 秒内只触发一次，连续点不同视频也会受到这个限制。

## 权限与排查

- Shizuku 授权范围较大。脚本不读取剪贴板、不保存聊天记录，也不上传日志。打开视频时国际版会正常联网。
- 当前按日志标签和文本匹配，未核验写入进程身份和事件时间。其他应用写入同格式日志或系统延迟投递事件时，可能误触发。脚本只将匹配到的 BV 号拼入固定网址，目标应用固定为国际版。
- 刚启用时正常、过几分钟失效时，检查 Tasker 是否被冻结。HyperOS 用户可尝试将 Tasker 的省电策略设为「无限制」，这可能增加耗电。手机重启后，请确认 Shizuku 正在运行。
- QQ 更新可能改变日志标签或页面路径。反馈问题时请提供版本、卡片类型和现象，避免上传原始日志或聊天截图。

[MIT 许可证](LICENSE) · 个人项目，与腾讯、哔哩哔哩及 Tasker 无隶属关系。
