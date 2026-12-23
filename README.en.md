# QQ2Bili

[Download the Tasker project](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prj.xml) · [Mini source](Mini.bsh) · [Web source](Web.bsh) · [中文](README.md)

Open Bilibili videos from QQ chats on Android with Bilibili International (`com.bilibili.app.in`). The **QQ Bilibili** project contains two independent profiles. **QQ Bilibili Mini** handles video mini-program cards. **QQ Bilibili Web** handles `b23.tv` and regular Bilibili links such as `www.bilibili.com`. Other sites and QQ safety prompts are left alone. QQ may appear briefly. The international client determines which pages it can open.

## Install or upgrade

1. Install [Tasker](https://tasker.joaoapps.com/), [Shizuku](https://shizuku.rikka.app/guide/setup/) and Bilibili International. Review the code, start Shizuku and authorize Tasker.
2. Disable older **QQ2Bili** or **QQ Bilibili** profiles. Exclude the domains below from other web handlers such as **QQ Web** to prevent duplicate launches. No separate browser profile is required.
3. Save [QQ2Bili.prj.xml](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prj.xml) with its full extension. In Tasker, long-press the home icon on the bottom bar, choose Import Project and select the file. [Tasker import guide](https://tasker.joaoapps.com/userguide/en/faqs/faq-how.html)
4. Open the **QQ Bilibili** tab and enable either or both profiles, apply changes and try all three entry points from QQ chats. Verify the target if Android prompts for permission. The XML includes the code.

## How it works

Each profile uses a separate Logcat Entry event with Grep Filter off and its own embedded Java Code action. Mini filters for `=BV` and Web for `onPageStarted:`. Both skip locked devices. Web queries the latest QQ page log only when verifying a candidate Bilibili link.

- **Cards.** `[MiniSDK]minisdk-start_UIProxy` provides the initial page path. The script extracts a BV ID from `pages/video/video?bvid=BV…`, waits 650 ms and opens a fixed video URL. A 3.5-second cooldown also affects different cards. This branch does not verify the writer or timestamp. Matching logs from other apps may cause unintended launches.
- **Links.** `WebLog_WebViewWrapper` reports `onPageStarted:`. Allowed hosts include `bilibili.com` and its subdomains, plus `b23.tv`, `bili2233.cn`, `bili22.cn`, `bili23.cn` and `bili33.cn`. QQ may already have resolved a short link. The script checks that the QQ web window has focus on the default display (ID 0), ignoring virtual displays created during screen recording, and verifies the URL against the latest page event from QQ's UID within six seconds. It suppresses consecutive launches from the same window and passes the URL including query parameters to the client.

## Troubleshooting and privacy

Developed on Android 17, HyperOS 4, QQ 9.1.76, Tasker 6.7.9 and Bilibili International 6.11.0. Other devices and the mainland client are unverified. QQ updates may change log tags or paths. Check Shizuku after reboot and make sure Tasker can run in the background. Unrestricted battery use may increase power consumption.

Shizuku grants broad privileges. The script does not read the clipboard, save chats or upload logs. Please omit raw logs, private links and chat screenshots from bug reports.

## Contributors

- [Yermokhin](https://github.com/Yermohin) — Development and maintenance
- [Ori (OpenAI Codex)](https://github.com/codex) — AI pair programming

[MIT License](LICENSE) · Independent project unaffiliated with Tencent, Bilibili or Tasker.
