## All the settings in Cyanocitta:

The settings window is divided into two parts, the first of which is divided again into three tabs.
<br>The user can interact with the left side, while the right shows a live preview of the changes he's applying.
![window](https://github.com/AlexPerathoner/SlimHUD/blob/SettingsWithView/Screens/settingsWindow.png)

Note that while the settings window is open the volume bar will always be shown, to give an additional preview.

### General
Here are all the settings that concern the application itself.<br>
- If you need all the hud you can toggle them individually. This also reduces the cpu's usage.
- MacOS often changes automatically the brightness level of the screen and keyboard. At the moment SlimHUD is not able to distinguish which inputs are coming from the user and which are from the OS so it will always show the HUD whenever a value changes. To partially solve this issue I have created a "margin-value". SlimHUD will then show the HUD only when the value has changed by more than the given percentage.
- If you have a MacBook with the TouchBar you probably slide over the volume icon to adjust its level. Unfortunately the classic method used by SlimHUD to detect changes (that is observing if a key has pressed) doesn't work in this case. Therefore you can enable the "Continuous check" which will observe changes instead of key presses. This will add a nice touch without affecting the performances.
- SlimHUD is supposed to completely replace the system's huds and therefore should always be running. The launch at login option comes you to help in this situation.

### Position

- If you think that the size of the bars isn't the right for you, you can change it in this section.
- You can also choose on which edge of the screen the bars will appear. <br> Note that when you switch the orientation (e.g. from Bottom to Left) and you have the icons enabled, you will have to relaunch the app. A restart button should automatically appear whenever it's necessary.

### Style

- Each bar has an icon and a color which. You can customise both.
- Note that the volume bar has two colors:
	- The first is the default one, which will be usually used;
	- The second is used when the volume is muted;
- You can choose only one background color, which will be used for all bars.
- You can reset the colors to the default colors by clicking on the reset button.
- The default colors are translucent so they could sometimes look darker than they are.



