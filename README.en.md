# QQ2Bili

[Download the Tasker profile](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml) · [Source](QQ2Bili.bsh) · [中文](README.md)

Open Bilibili videos from QQ chats on Android with Bilibili International (`com.bilibili.app.in`). One **QQ Bilibili** profile handles video mini-program cards, `b23.tv` links and regular Bilibili URLs such as `www.bilibili.com`. Other sites and QQ safety prompts are left alone. QQ may appear briefly. The international client determines which pages it can open.

## Install or upgrade

1. Install [Tasker](https://tasker.joaoapps.com/), [Shizuku](https://shizuku.rikka.app/guide/setup/) and Bilibili International. Review the code, start Shizuku and authorize Tasker.
2. Disable older **QQ2Bili** or **QQ Bilibili** profiles. Exclude the domains below from other web handlers such as **QQ Web** to prevent duplicate launches. No separate browser profile is required.
3. Save [QQ2Bili.prf.xml](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml) with its full extension. In Tasker, long-press the Profiles tab, choose Import and select the file. [Tasker import guide](https://tasker.joaoapps.com/userguide/en/faqs/faq-how.html)
4. Enable the new **QQ Bilibili** profile, apply changes and try all three entry points from QQ chats. Verify the target if Android prompts for permission. The XML includes the code.

## How it works

One Logcat Entry event leaves Component empty and enables Grep Filter to match both tags and page patterns. See `arg2` in the XML. Scanning the local log stream may increase battery use. The [Java Code action](QQ2Bili.bsh) reads `%lc_text` and skips locked devices.

- **Cards.** `[MiniSDK]minisdk-start_UIProxy` provides the initial page path. The script extracts a BV ID from `pages/video/video?bvid=BV…`, waits 650 ms and opens a fixed video URL. A 3.5-second cooldown also affects different cards. This branch does not verify the writer or timestamp. Matching logs from other apps may cause unintended launches.
- **Links.** `WebLog_WebViewWrapper` reports `onPageStarted:`. Allowed hosts include `bilibili.com` and its subdomains, plus `b23.tv`, `bili2233.cn`, `bili22.cn`, `bili23.cn` and `bili33.cn`. QQ may already have resolved a short link. The script checks the foreground QQ web window and verifies the URL against the latest page event from QQ's UID within six seconds. It suppresses consecutive launches from the same window and passes the URL including query parameters to the client.

## Troubleshooting and privacy

Developed on Android 17, HyperOS 4, QQ 9.1.76, Tasker 6.7.9 and Bilibili International 6.11.0. Other devices and the mainland client are unverified. QQ updates may change log tags or paths. Check Shizuku after reboot and make sure Tasker can run in the background. Unrestricted battery use may increase power consumption.

Shizuku grants broad privileges. The script does not read the clipboard, save chats or upload logs. Please omit raw logs, private links and chat screenshots from bug reports.

[MIT License](LICENSE) · Independent project unaffiliated with Tencent, Bilibili or Tasker.
