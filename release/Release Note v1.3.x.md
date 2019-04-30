Hello everyone, Let me introduce the key feature updates of v1.3.x.

- Dark Mode
- Automatically check for updates
- Internationalization

Due to the busy work in the previous period, the previously planned "task list refactoring and classification optimization" was delayed : (

### Dark Mode

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1556367203193-e51fe820-4035-49a9-9bd5-9ec9d023a2cd.png" width="768" alt="" />

#### How to enable

If you are a Windows or Linux user, you will need to manually switch the app appearance in Preferences - Advanced Settings - Appearance.

If you are a macOS user (the system has been upgraded to Mojave and the appearance set to dark mode), after Motrix is updated to v1.3.x, your Motrix look and feel has been automatically switched to dark mode, of course you can switch it manually.

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1556367203180-f06f550b-524f-444f-b2e1-82f05aac42a1.png" width="768" alt="" />

This version adapts the system tray icon in dark mode.

In order to realize the feature that the system tray icon still has a small green light during downloading in the dark mode, the Template image in the Electron document is not used.

My approach is to switch between different icons depending on the system settings. If you are interested, you can read the code by yourself: P

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1556367203450-24d3cf5d-96bf-4b8f-b331-ecfdab108b28.png" width="400" alt="" />

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1556078388006-5086dcbc-344e-4a3f-baff-95e780584d67.png" width="400" alt="" />

### Automatically check for updates

Motrix is built using electron-builder, and the auto-update feature is also based on the functionality provided by electron-builder, so if Winodws and Linux users want to use the auto-update feature, install Motrix with NSIS and AppImage.

<https://www.electron.build/auto-update#auto-updatable-targets>

Thanks to [Yi-Frank](https://github.com/Yi-Frank) for contributing to the feature of automatically checking for updates when the app starts.

You can enable automatic check for update settings based on whether you meet the above requirements, Preferences — Basic — Auto Check Update

### Internationalization

Three new translations have been added :

- Thanks to [HBKRKZK](https://github.com/hbkrkzk) for contributing the Japanese translation [#225](https://github.com/agalwood/Motrix/pull/225)
- Thanks to [Nima-Ra](https://github.com/Nima-Ra) for contributing the Farsi translation [#235](https://github.com/agalwood/Motrix/pull/235)
- Thanks to [KOZ39](https://github.com/KOZ39) for contributing the Korean translation [#236](https://github.com/agalwood/Motrix/pull/236)

### Other updates

- Fix: Preference basic & lab save config fail [#240](https://github.com/agalwood/Motrix/issues/240)
- Fix: Thunder link thunder:// parsing error [#209](https://github.com/agalwood/Motrix/issues/209)
- Improve: Automatically trim each url when add task [#221](https://github.com/agalwood/Motrix/issues/221)
- Improve: The text inside the app is no longer selected when dragging the app window [#186](https://github.com/agalwood/Motrix/issues/186)
- Feat: Preferences edit or sync tracker server from [ngosang/trackerslist](https://github.com/ngosang/trackerslist)
- Improve: Intercept the magnet link and automatically show the new task dialog
- Improve: After the BT task is downloaded, remind that you are seeding
- Improve: Some UI adjustments
