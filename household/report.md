# Household check: org.plentysoftware.clock.debug

## Problems

- Reinstall: 2 devices for this app are on the server
- Leave and join again: no "Disconnect this app" on the Plenty Connect page

## Plenty Connect app first


![Plenty Connect app: joined](shots/001-plenty-connect-app-joined.png)  
Plenty Connect app: joined

- the Plenty Connect app joined the test household


## light


![light: first open 1](shots/002-light-first-open-1.png)  
light: first open 1

![light: first open 2](shots/003-light-first-open-2.png)  
light: first open 2

![light: first open 3](shots/004-light-first-open-3.png)  
light: first open 3

![light: main screen](shots/005-light-main-screen.png)  
light: main screen

![light: main screen: From your other phone (alarm)](shots/006-light-main-screen-from-your-other-phone-alarm.png)  
light: main screen: From your other phone (alarm)

- light: main screen: opened From your other phone (alarm)

![light: main screen: From your other phone (alarm) > Change the time (changed)](shots/007-light-main-screen-from-your-other-phone-alarm-change-the-tim.png)  
light: main screen: From your other phone (alarm) > Change the time (changed)

![light: tab New alarm](shots/008-light-tab-new-alarm.png)  
light: tab New alarm

![light: tab Alarms, tab 1 of 4](shots/009-light-tab-alarms-tab-1-of-4.png)  
light: tab Alarms, tab 1 of 4

![light: tab World, tab 2 of 4](shots/010-light-tab-world-tab-2-of-4.png)  
light: tab World, tab 2 of 4

![light: tab Timer, tab 3 of 4](shots/011-light-tab-timer-tab-3-of-4.png)  
light: tab Timer, tab 3 of 4

![light: tab Stopwatch, tab 4 of 4](shots/012-light-tab-stopwatch-tab-4-of-4.png)  
light: tab Stopwatch, tab 4 of 4

![light: settings](shots/013-light-settings.png)  
light: settings

![Settings > Alarms, Snooze 10 min](shots/014-settings-alarms-snooze-10-min.png)  
Settings > Alarms, Snooze 10 min

- Settings > Alarms, Snooze 10 min: opened a new screen or dialog

![Settings > Timer and stopwatch](shots/015-settings-timer-and-stopwatch.png)  
Settings > Timer and stopwatch

- Settings > Timer and stopwatch: opened a new screen or dialog

![Settings > World](shots/016-settings-world.png)  
Settings > World

- Settings > World: opened a new screen or dialog

![Settings > Make it yours](shots/017-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Accessibility](shots/018-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

![Settings > Language and region](shots/019-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

- Settings > Full-screen alarms, Allowed: opened another app (com.android.settings)

![Settings > About Full-screen alarms](shots/020-settings-about-full-screen-alarms.png)  
Settings > About Full-screen alarms

- Settings > About Full-screen alarms: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/021-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Plenty Connect](shots/022-settings-plenty-connect.png)  
Settings > Plenty Connect

- Settings > Plenty Connect: opened a new screen or dialog

![Settings > Your data](shots/023-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

![Settings > Recycle bin](shots/024-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/025-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/026-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

![Settings > Advanced](shots/027-settings-advanced.png)  
Settings > Advanced

- Settings > Advanced: opened a new screen or dialog

- Settings > Help: opened another app (com.android.chrome)

![Settings > About](shots/028-settings-about.png)  
Settings > About

- Settings > About: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_RxifymAp.", "removed", null], ["Work phone", "dev_JivpoEe6.", "on", null], ["Google sdk_gphone64_x86_64", "dev_XW9qziad.", "on", null]], "records": {"alarms": {"(other)": 4, "dev_JivpoEe6.": 1, "dev_XW9qziad.": 1}}}

![reinstalled: first open 1](shots/029-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/030-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/031-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/032-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_RxifymAp.", "removed", null], ["Work phone", "dev_JivpoEe6.", "on", null], ["Google sdk_gphone64_x86_64", "dev_XW9qziad.", "removed", "dev_GU9DyNxPslg3"], ["Google sdk_gphone64_x86_64", "dev_GU9DyNxP.", "on", null]], "records": {"alarms": {"(other)": 4, "dev_GU9DyNxP.": 1, "dev_JivpoEe6.": 1}}}

![reinstalled: main screen](shots/033-reinstalled-main-screen.png)  
reinstalled: main screen
# The test household

- Declan (admin): the app on the emulator joins as him.
- Sam: shares a calendar (Sam's footy), a note (Holiday ideas) and a list (Camping gear) with Declan, can edit;
  keeps a diary note and a text to himself (Declan must not see them).
- The household: Family calendar (with Dinner at Nan's), School terms (a calendar link, from the server),
  Groceries list, a Wi-Fi note (view only), Aunty May (a family contact), a library card in Wallet.
- Declan's old phone (removed from the server): one of each thing for every app, "From your old phone (…)". They must come back.
- Declan's work phone (still on the server): one of each, "From your other phone (…)". They stay that phone's.

## Server log
```
plenty-connect: not set up yet. Open the web page and use this setup code: TEST-HOUS-EHLD
Plenty Connect 0.11.1 on port 8787, data in /tmp/household-jC5BGF
```
