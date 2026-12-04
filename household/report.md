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

![light: first open 4](shots/005-light-first-open-4.png)  
light: first open 4

![light: main screen](shots/006-light-main-screen.png)  
light: main screen

![light: main screen: From your other phone (alarm)](shots/007-light-main-screen-from-your-other-phone-alarm.png)  
light: main screen: From your other phone (alarm)

- light: main screen: opened From your other phone (alarm)

![light: main screen: From your other phone (alarm) > Change the time (changed)](shots/008-light-main-screen-from-your-other-phone-alarm-change-the-tim.png)  
light: main screen: From your other phone (alarm) > Change the time (changed)

![light: tab New alarm](shots/009-light-tab-new-alarm.png)  
light: tab New alarm

![light: tab Alarms, tab 1 of 4](shots/010-light-tab-alarms-tab-1-of-4.png)  
light: tab Alarms, tab 1 of 4

![light: tab World, tab 2 of 4](shots/011-light-tab-world-tab-2-of-4.png)  
light: tab World, tab 2 of 4

![light: tab Timer, tab 3 of 4](shots/012-light-tab-timer-tab-3-of-4.png)  
light: tab Timer, tab 3 of 4

![light: tab Stopwatch, tab 4 of 4](shots/013-light-tab-stopwatch-tab-4-of-4.png)  
light: tab Stopwatch, tab 4 of 4

![light: top bar Change the time](shots/014-light-top-bar-change-the-time.png)  
light: top bar Change the time

![light: settings](shots/015-light-settings.png)  
light: settings

![Settings > Alarms, Snooze 10 min](shots/016-settings-alarms-snooze-10-min.png)  
Settings > Alarms, Snooze 10 min

- Settings > Alarms, Snooze 10 min: opened a new screen or dialog

![Settings > Timer and stopwatch](shots/017-settings-timer-and-stopwatch.png)  
Settings > Timer and stopwatch

- Settings > Timer and stopwatch: opened a new screen or dialog

![Settings > World](shots/018-settings-world.png)  
Settings > World

- Settings > World: opened a new screen or dialog

![Settings > Make it yours](shots/019-settings-make-it-yours.png)  
Settings > Make it yours

- Settings > Make it yours: opened a new screen or dialog

![Settings > Accessibility](shots/020-settings-accessibility.png)  
Settings > Accessibility

- Settings > Accessibility: opened a new screen or dialog

![Settings > Language and region](shots/021-settings-language-and-region.png)  
Settings > Language and region

- Settings > Language and region: opened a new screen or dialog

- Settings > Full-screen alarms, Allowed: opened another app (com.android.settings)

![Settings > About Full-screen alarms](shots/022-settings-about-full-screen-alarms.png)  
Settings > About Full-screen alarms

- Settings > About Full-screen alarms: opened a new screen or dialog

- Settings > Notification settings: opened another app (com.android.settings)

![Settings > About Notification settings](shots/023-settings-about-notification-settings.png)  
Settings > About Notification settings

- Settings > About Notification settings: opened a new screen or dialog

![Settings > Plenty Connect](shots/024-settings-plenty-connect.png)  
Settings > Plenty Connect

- Settings > Plenty Connect: opened a new screen or dialog

![Settings > Your data](shots/025-settings-your-data.png)  
Settings > Your data

- Settings > Your data: opened a new screen or dialog

![Settings > Recycle bin](shots/026-settings-recycle-bin.png)  
Settings > Recycle bin

- Settings > Recycle bin: opened a new screen or dialog

![Settings > About Recycle bin](shots/027-settings-about-recycle-bin.png)  
Settings > About Recycle bin

- Settings > About Recycle bin: opened a new screen or dialog

![Settings > Privacy and security](shots/028-settings-privacy-and-security.png)  
Settings > Privacy and security

- Settings > Privacy and security: opened a new screen or dialog

![Settings > Advanced](shots/029-settings-advanced.png)  
Settings > Advanced

- Settings > Advanced: opened a new screen or dialog

- Settings > Help: opened another app (com.android.chrome)

![Settings > About](shots/030-settings-about.png)  
Settings > About

- Settings > About: opened a new screen or dialog


## Scenarios (checked on the server)


- first install, after the Plenty Connect app: {"devices": [["Old Pixel", "dev_psVv8TEu.", "removed", null], ["Work phone", "dev_gp-SYbZz.", "on", null], ["Google sdk_gphone64_x86_64", "dev_7guHA0ZU.", "on", null]], "records": {"alarms": {"(other)": 4, "dev_7guHA0ZU.": 1, "dev_gp-SYbZz.": 1}}}

![reinstalled: first open 1](shots/031-reinstalled-first-open-1.png)  
reinstalled: first open 1

![reinstalled: first open 2](shots/032-reinstalled-first-open-2.png)  
reinstalled: first open 2

![reinstalled: first open 3](shots/033-reinstalled-first-open-3.png)  
reinstalled: first open 3

![reinstalled: after Use Plenty Connect](shots/034-reinstalled-after-use-plenty-connect.png)  
reinstalled: after Use Plenty Connect

- uninstalled and installed again: {"devices": [["Old Pixel", "dev_psVv8TEu.", "removed", null], ["Work phone", "dev_gp-SYbZz.", "on", null], ["Google sdk_gphone64_x86_64", "dev_7guHA0ZU.", "removed", "dev_yqLRAHr1bUyF"], ["Google sdk_gphone64_x86_64", "dev_yqLRAHr1.", "on", null]], "records": {"alarms": {"(other)": 4, "dev_gp-SYbZz.": 1, "dev_yqLRAHr1.": 1}}}

![reinstalled: main screen](shots/035-reinstalled-main-screen.png)  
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
Plenty Connect 0.11.0 on port 8787, data in /tmp/household-7M6MDx
```
