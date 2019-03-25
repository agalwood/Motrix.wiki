# Motrix v1.2.x Release Note

Motrix v1.2.X includes a number of new features in addition to some regular bug fixes. Mainly reflected in the integration with the operating system, making Motrix easier to use.

### System Tray
A function that many people propose to implement, mainly to solve the pain point that Motrix process under Windows and Linux will automatically exit after all windows are closed and cannot be resident, And Motrix displays different tray icon depending on the download status.

#### Tray Icon Design

The macOS version of the system tray icon has a black design that is close to the design style of the macOS menu bar.

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553318390317-16e7a310-c923-4f01-a34b-d247c8e4da3f.png" width="16" height="16" alt="mo-tray-normal@2x.png" />
 Normal status                 <img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553318428091-1a5a9401-ac42-498e-8e8b-60e61ce00947.png" width="16" height="16" alt="mo-tray-active@2x.png" />
 Active status


Windows and Linux use a colorful icon as a system tray icon.

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553318589282-28796583-44d6-49bb-aed3-6b97eac05e85.png" width="16" height="16" alt="mo-tray-colorful-normal.png" />
 Normal status                 <img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553318745352-40352486-7038-4b24-8887-7949aca63897.png" width="16" height="16" alt="mo-tray-colorful-active.png" />
 Active status

#### Functional difference
Due to API differences in the operating system, the tray icon function is somewhat different.
The small icon of macOS version supports clicking to show/hide the main form of the application; double-click to display the main form; right click to pop up the shortcut menu, the function of the specific menu item can be understood, it will not be introduced.
Tray menuBy the way, the macOS version also supports dragging seeds to small tray icons, and Windows and Linux system interfaces are not supported.

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553518549217-959d6b3d-8b3e-4591-b531-7e8e48e65dc9.png" width="280" height="200" />

### Support for associated .torrent files
The previous version of Motrix added BT task steps is really cumbersome, the latest version supports the associated torrent file, you can start Motrix by double-clicking the torrent file.
The exclusive seed icon, the icon has been shown on the top.
Torrent icoThe function menu of "Open torrent file" has also been added to the main menu and tray menu of the application. Support for selecting torrent and adding tasks.
It also supports dragging in the torrent to add tasks to the main application window, thanks to Kay for implementing this feature.

<img src="https://cdn.nlark.com/yuque/0/2019/png/129147/1553320978873-8c03203a-22d9-4108-9faa-200b7c2a4818.png" width="256" height="256" />

### Internationalization
In addition to the existing Simplified Chinese and English versions, Motrix v1.2.X adds more language support, thanks to the community's contribution🙏

* German	by [Schloemicher ](https://github.com/Schloemicher)
* Français	by [gpatarin ](https://github.com/gpatarin)
* Portuguese (Brazil)	by [andrenoberto ](https://github.com/andrenoberto)
* Türkçe	by [abdullah ](https://github.com/abdullah)
* 繁體中文	by [Yukaii ](https://github.com/Yukaii)

### Some bug fixes
* Fix Windows and Linux failed to hide the menu bar.
* Fix a failure to associate deleted files when deleting tasks under Windows.
* Fix Linux dock might not display the Motrix icon.
* Fix missing translation of the supplemental interface.
* Fix clearing the most recently downloaded task failed.
* Fix the in-app message notification to show an overflow issue.
* Fix a problem that triggered a large amount of message memory triggering at one time.
* Feat add Windows 32bit support (Experimental)

### Other
There are also some performance optimizations. In order to better support internationalization, the menu logic has been refactored to remove redundant menu configuration files. The task list has been limited to display a large number of tasks added at one time. Only 20 (temporary solution, lower version reconfiguration task list module) are displayed to prevent Motrix from being crashing.

Finally, I hope you will enjoy Motrix.

All the best.
