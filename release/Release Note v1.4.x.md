# Motrix v1.4.x Release Note

![img](https://cdn-images-1.medium.com/max/1600/1*OPDqCPYhptzFsTvr-nUkxw@2x.png)

Motrix v1.4.x has arrived and with the latest release we’ve improved download task management and added some new preferences. Here’s an overview of the headline features in the latest update:

- Selective BT download
- Manually stop BT task seeding
- Resume download failed task
- Startup automatically at login
- Restore size and position of window to the last time it exited
- Speed limit settings
- RPC authorization secret token
- Manage protocol’s default client
- Don’t need to restart app after configuring preferences

### Selective BT download

This has been one of our most requested features since we released Torrent Association back in Motrix v1.2.x.

I found that most of aria2 GUI did not provide this feature, although aria2 has supported this option when added tasks.

The UI refer several popular BT clients. When you add a torrent task, all files are selected by default.

![img](https://cdn-images-1.medium.com/max/1600/1*OKm1aObpyRXXnRRCM8Avzg@2x.png)

You can quickly select the file you need to download by clicking on the resource type in the lower left corner of the file list, such as selecting only videos or images.

![img](https://cdn-images-1.medium.com/max/1600/1*pTfzYE7s8OyWUSqT9IkQzA@2x.png)

![img](https://cdn-images-1.medium.com/max/1600/1*yav-kIws5gLXPWUMq4h4ZQ@2x.png)

PS. There is a doubt here. When I downloaded the BT task, I founded that some files that didn’t select were also downloaded. After reviewing the documentation, I found it was the intention of the aria2 author.

[**aria2c(1) - aria2 1.34.0 documentation**
*aria2 is a utility for downloading files. The supported protocols are HTTP(S), FTP, SFTP, BitTorrent, and Metalink…*aria2.github.io](https://aria2.github.io/manual/en/html/aria2c.html#cmdoption-select-file)

> *In multi file torrent, the adjacent files specified by this option may also be downloaded. this is by design, not a bug. A single piece may include several files or part of files, and aria2 writes the piece to the appropriate files.*

After the BT task download is complete, Motrix will automatically removes the unselected files.

The download completed BT task item’s action bar has added the “Stop” button, which can manually stop seeding.

### Resume Download failed task

Thanks for axer0910’s advice [#293](https://github.com/agalwood/Motrix/issues/293), New version Simply optimize the Download error prompt, click on the link on the error message bar to open the [Error Code document](https://github.com/agalwood/Motrix/wiki/Error).

![img](https://cdn-images-1.medium.com/max/1600/1*t8xAimUk7bOtloje4BM9Pg@2x.png)

The download error task click the “Resume” button on item action bar, the task will be re-added directly.

![img](https://cdn-images-1.medium.com/max/1600/1*4revRVFmgjWYsa3MeEZB4w@2x.png)

If you hold the keyboard key “Alt (options)” and click the “Resume button”, the Add Task Dialog will appear. If you click the “Resume” button of a download completed task, the Add Task Dialog will appear by default to prevent mistakes.

![img](https://cdn-images-1.medium.com/max/1600/1*e52r-pjJ3Xg6QHa5ZzjnfQ@2x.png)

You can modify the parameters before submitting, such as replacing the expired resource address.

### Startup automatically at login

The new version supports launching the app automatically at login with a minimized window. Turn on in Preferences — Basic — Startup — Open at login

![img](https://cdn-images-1.medium.com/max/1600/1*AWrjd9UAXtTWnn6TeJDBuw@2x.png)

### Restore the size and position of the window to the last time it exited

After turning this setting on, adjust the window’s size and position to the style you like, and Motrix will remember it.

![img](https://cdn-images-1.medium.com/max/1600/1*8r6VxOCSIbEvL0DCZ02hvw@2x.png)

### Speed limit settings

Thanks to [Jjandxa](https://github.com/jjandxa) for contributed speed limit settings [#292](https://github.com/agalwood/Motrix/pull/292). I made some simplifications and adjustments on his basis. You can find speed limit settings in “Preferences — Basic — Transmission” to setup upload speed limit and download speed limit.

![img](https://cdn-images-1.medium.com/max/1600/1*4CQhh-gVeknCEcmJcpvqqQ@2x.png)

### RPC authorization secret token

Setting the RPC authorization secret token can improve the security of Motrix. After modifying the secret, you need to modify related browser extensions, such as Baidu Exporter and YAAW for Chrome’s JSON-RPC address.

It is recommended to use the dice button appended of the input to generate a strong password. Motrix will automatically copy the JSON-RPC address in the following format to your clipboard:

```plain
http://token:uYqR9TCppJiE@127.0.0.1:16800/jsonrpc
```

![img](https://cdn-images-1.medium.com/max/1600/1*vsU71fq7be7Xq3YuZnl0WQ@2x.png)

### Manage protocol’s default client

Motrix v1.3.x intercepts Magnet links by default and cannot be adjusted.

You can set Motrix as the default download client for Magnet links or Thunder links at v1.4.x. The settings are also in Preferences — Advanced Settings, as shown above.

### Don’t need to restart app after configuring preferences

This new feature prevents you from interrupting the download by changing the preferences to restart the application : )

### Other updates

Thanks [gee1k](https://github.com/gee1k) for optimizing the problem of button click trigger when the application window is DnD [#295](https://github.com/agalwood/Motrix/pull/295) (recording the comparison gif before and after the modification)

Originally prepared to upgrade Electron to version 5.x, I founded that there were some problems with Electron 5.x rendering, such as:

- When using WeChat screenshots, the white screen is applied and the application window size cannot be automatically recognized (it is normal when using QQ screenshots)
- The window will be temporarily White during the window restore (Compared with the Electron 4.x version, the white screen is obvious)

So I reverted Motrix’s Electron back to the 4.x version : (

Thanks [HarukaMa](https://github.com/HarukaMa) for reminding me that the new version adds a link to the open source license in About Panel.

The birth of Motrix is inseparable from the following third-party open source software: [Electron](https://github.com/electron/electron), [Electron-builder](https://github.com/electron-userland/electron-builder), [Electron-vue](https://github.com/SimulatedGREG/electron-vue), [Vue](https://github.com/vuejs/vue), [Element](https://github.com/ElemeFE/element), [Aria2](https://github.com/aria2/aria2) etc.

Thanks all contributors who has contributed to the open source community.

### More

For more information on Motrix, please follow to GitHub repo and official website updates.

GitHub Repo:
[https://github.com/agalwood/Motrix](https://github.com/agalwood/Motrix)

Official website:
[https://motrix.app](https://motrix.app)
