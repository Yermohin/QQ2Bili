# QQ2Bili

[中文](README.md) · [Download the Tasker profile](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml) · [Source](QQ2Bili.bsh)

Tap a Bilibili video mini-program card in a QQ chat on Android to open the same video in Bilibili International (`com.bilibili.app.in`). The mini-program may appear briefly. Plain web links such as `b23.tv` and `www.bilibili.com` are outside this profile's scope.

## Setup

1. Install [Tasker](https://tasker.joaoapps.com/) and [Shizuku](https://shizuku.rikka.app/guide/setup/). Start Shizuku and authorize Tasker after reviewing the profile.
2. Save [QQ2Bili.prf.xml](https://raw.githubusercontent.com/Yermohin/QQ2Bili/main/QQ2Bili.prf.xml). Long-press the Profiles tab in Tasker, choose Import and select the file.
3. Enable QQ2Bili and apply changes. Tap a video mini-program card in QQ. Check the destination before allowing Tasker to launch another app. Disable the profile to stop automatic launches.

Tested with QQ 9.1.76, Tasker 6.7.9 and Bilibili International 6.11.0 on Android 17 with HyperOS 4. The exported profile was renamed and its code reformatted for publication. Import on a second device remains untested.

## Manual setup and limitations

Create a Logcat Entry event with component `[MiniSDK]minisdk-start_UIProxy`, filter `=BV` and Grep disabled. Add a Java Code action containing [the script](QQ2Bili.bsh). Skip this step if you imported the XML.

The script extracts a BV identifier from the first video page, waits 650 ms and opens a fixed Bilibili video URL in the international client. It skips locked screens and suppresses repeat launches for 3.5 seconds.

Shizuku grants broad access. The script does not read the clipboard or upload logs. It matches log tags and text without authenticating the writer or checking event age, so other apps or delayed events may trigger a launch. QQ updates may change the log format. Check Shizuku after reboot and review battery restrictions if Tasker stops responding in the background.

[MIT](LICENSE)
