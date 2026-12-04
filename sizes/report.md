# Screen sizes check: org.plentysoftware.clock.debug

## Problems

- restart, still locked: no locked ringing screen came up (the alarm didn't ring before unlock)
- CRASH (restart, still locked, locked)
```
--------- beginning of crash
12-04 06:46:01.203  1516  1516 E AndroidRuntime: FATAL EXCEPTION: main
12-04 06:46:01.203  1516  1516 E AndroidRuntime: Process: org.plentysoftware.clock.debug, PID: 1516
12-04 06:46:01.203  1516  1516 E AndroidRuntime: java.lang.RuntimeException: Unable to start activity ComponentInfo{org.plentysoftware.clock.debug/org.plentysoftware.clock.LockedRingActivity}: java.lang.IllegalStateException: SharedPreferences in credential encrypted storage are not available until after user (id 0) is unlocked
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ActivityThread.performLaunchActivity(ActivityThread.java:3782)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ActivityThread.handleLaunchActivity(ActivityThread.java:3922)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.servertransaction.LaunchActivityItem.execute(LaunchActivityItem.java:103)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.executeCallbacks(TransactionExecutor.java:139)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.servertransaction.TransactionExecutor.execute(TransactionExecutor.java:96)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ActivityThread$H.handleMessage(ActivityThread.java:2443)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.os.Handler.dispatchMessage(Handler.java:106)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.os.Looper.loopOnce(Looper.java:205)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.os.Looper.loop(Looper.java:294)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ActivityThread.main(ActivityThread.java:8177)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at java.lang.reflect.Method.invoke(Native Method)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at com.android.internal.os.RuntimeInit$MethodAndArgsCaller.run(RuntimeInit.java:552)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at com.android.internal.os.ZygoteInit.main(ZygoteInit.java:971)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: Caused by: java.lang.IllegalStateException: SharedPreferences in credential encrypted storage are not available until after user (id 0) is unlocked
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ContextImpl.getSharedPreferences(ContextImpl.java:604)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.app.ContextImpl.getSharedPreferences(ContextImpl.java:587)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at android.content.ContextWrapper.getSharedPreferences(ContextWrapper.java:221)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at org.plentysoftware.theme.PlentyTheme.prefs(PlentyTheme.kt:98)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at org.plentysoftware.theme.PlentyTheme.style(PlentyTheme.kt:136)
12-04 06:46:01.203  1516  1516 E AndroidRuntime: 	at org.plentysoftware.theme.PlentyTheme.isSimple(PlentyTheme
```
- restart, still locked: couldn't read the alarm after unlocking

## phone, large text

- phone, large text: alarms: `001-phone-large-text-alarms.png`
- phone, large text: world: `002-phone-large-text-world.png`
- phone, large text: timer: `003-phone-large-text-timer.png`
- phone, large text: stopwatch: `004-phone-large-text-stopwatch.png`
- phone, large text: new alarm: `005-phone-large-text-new-alarm.png`
- phone, large text: new alarm (scrolled): `006-phone-large-text-new-alarm-scrolled.png`
- phone, large text: settings: `007-phone-large-text-settings.png`
- phone, large text: settings (scrolled 1): `008-phone-large-text-settings-scrolled-1.png`
- phone, large text: settings (scrolled 2): `009-phone-large-text-settings-scrolled-2.png`
- phone, large text: settings (scrolled 3): `010-phone-large-text-settings-scrolled-3.png`
- phone, large text: ringing (alarm): `011-phone-large-text-ringing-alarm.png`
- phone, large text: ringing (timer): `012-phone-large-text-ringing-timer.png`

## phone, largest text, dark

- phone, largest text, dark: alarms: `013-phone-largest-text-dark-alarms.png`
- phone, largest text, dark: world: `014-phone-largest-text-dark-world.png`
- phone, largest text, dark: timer: `015-phone-largest-text-dark-timer.png`
- phone, largest text, dark: stopwatch: `016-phone-largest-text-dark-stopwatch.png`
- phone, largest text, dark: new alarm: `017-phone-largest-text-dark-new-alarm.png`
- phone, largest text, dark: new alarm (scrolled): `018-phone-largest-text-dark-new-alarm-scrolled.png`
- phone, largest text, dark: settings: `019-phone-largest-text-dark-settings.png`
- phone, largest text, dark: settings (scrolled 1): `020-phone-largest-text-dark-settings-scrolled-1.png`
- phone, largest text, dark: settings (scrolled 2): `021-phone-largest-text-dark-settings-scrolled-2.png`
- phone, largest text, dark: settings (scrolled 3): `022-phone-largest-text-dark-settings-scrolled-3.png`
- phone, largest text, dark: ringing (alarm): `023-phone-largest-text-dark-ringing-alarm.png`
- phone, largest text, dark: ringing (timer): `024-phone-largest-text-dark-ringing-timer.png`

## phone sideways

- phone sideways: alarms: `025-phone-sideways-alarms.png`
- phone sideways: world: `026-phone-sideways-world.png`
- phone sideways: timer: `027-phone-sideways-timer.png`
- phone sideways: stopwatch: `028-phone-sideways-stopwatch.png`
- phone sideways: new alarm: `029-phone-sideways-new-alarm.png`
- phone sideways: new alarm (scrolled): `030-phone-sideways-new-alarm-scrolled.png`
- phone sideways: settings: `031-phone-sideways-settings.png`
- phone sideways: settings (scrolled 1): `032-phone-sideways-settings-scrolled-1.png`
- phone sideways: settings (scrolled 2): `033-phone-sideways-settings-scrolled-2.png`
- phone sideways: settings (scrolled 3): `034-phone-sideways-settings-scrolled-3.png`
- phone sideways: ringing (alarm): `035-phone-sideways-ringing-alarm.png`
- phone sideways: ringing (timer): `036-phone-sideways-ringing-timer.png`

## small phone

- small phone: alarms: `037-small-phone-alarms.png`
- small phone: world: `038-small-phone-world.png`
- small phone: timer: `039-small-phone-timer.png`
- small phone: stopwatch: `040-small-phone-stopwatch.png`
- small phone: new alarm: `041-small-phone-new-alarm.png`
- small phone: new alarm (scrolled): `042-small-phone-new-alarm-scrolled.png`
- small phone: settings: `043-small-phone-settings.png`
- small phone: settings (scrolled 1): `044-small-phone-settings-scrolled-1.png`
- small phone: settings (scrolled 2): `045-small-phone-settings-scrolled-2.png`
- small phone: settings (scrolled 3): `046-small-phone-settings-scrolled-3.png`
- small phone: ringing (alarm): `047-small-phone-ringing-alarm.png`
- small phone: ringing (timer): `048-small-phone-ringing-timer.png`

## small phone, large text, sideways

- small phone, large text, sideways: alarms: `049-small-phone-large-text-sideways-alarms.png`
- small phone, large text, sideways: world: `050-small-phone-large-text-sideways-world.png`
- small phone, large text, sideways: timer: `051-small-phone-large-text-sideways-timer.png`
- small phone, large text, sideways: stopwatch: `052-small-phone-large-text-sideways-stopwatch.png`
- small phone, large text, sideways: new alarm: `053-small-phone-large-text-sideways-new-alarm.png`
- small phone, large text, sideways: new alarm (scrolled): `054-small-phone-large-text-sideways-new-alarm-scrolled.png`
- small phone, large text, sideways: settings: `055-small-phone-large-text-sideways-settings.png`
- small phone, large text, sideways: settings (scrolled 1): `056-small-phone-large-text-sideways-settings-scrolled-1.png`
- small phone, large text, sideways: settings (scrolled 2): `057-small-phone-large-text-sideways-settings-scrolled-2.png`
- small phone, large text, sideways: settings (scrolled 3): `058-small-phone-large-text-sideways-settings-scrolled-3.png`
- small phone, large text, sideways: ringing (alarm): `059-small-phone-large-text-sideways-ringing-alarm.png`
- small phone, large text, sideways: ringing (timer): `060-small-phone-large-text-sideways-ringing-timer.png`

## tablet

- tablet: alarms: `061-tablet-alarms.png`
- tablet: world: `062-tablet-world.png`
- tablet: timer: `063-tablet-timer.png`
- tablet: stopwatch: `064-tablet-stopwatch.png`
- tablet: new alarm: `065-tablet-new-alarm.png`
- tablet: new alarm (scrolled): `066-tablet-new-alarm-scrolled.png`
- tablet: settings: `067-tablet-settings.png`
- tablet: settings (scrolled 1): `068-tablet-settings-scrolled-1.png`
- tablet: settings (scrolled 2): `069-tablet-settings-scrolled-2.png`
- tablet: settings (scrolled 3): `070-tablet-settings-scrolled-3.png`
- tablet: ringing (alarm): `071-tablet-ringing-alarm.png`
- tablet: ringing (timer): `072-tablet-ringing-timer.png`

## tablet sideways, dark

- tablet sideways, dark: alarms: `073-tablet-sideways-dark-alarms.png`
- tablet sideways, dark: world: `074-tablet-sideways-dark-world.png`
- tablet sideways, dark: timer: `075-tablet-sideways-dark-timer.png`
- tablet sideways, dark: stopwatch: `076-tablet-sideways-dark-stopwatch.png`
- tablet sideways, dark: new alarm: `077-tablet-sideways-dark-new-alarm.png`
- tablet sideways, dark: new alarm (scrolled): `078-tablet-sideways-dark-new-alarm-scrolled.png`
- tablet sideways, dark: settings: `079-tablet-sideways-dark-settings.png`
- tablet sideways, dark: settings (scrolled 1): `080-tablet-sideways-dark-settings-scrolled-1.png`
- tablet sideways, dark: settings (scrolled 2): `081-tablet-sideways-dark-settings-scrolled-2.png`
- tablet sideways, dark: settings (scrolled 3): `082-tablet-sideways-dark-settings-scrolled-3.png`
- tablet sideways, dark: ringing (alarm): `083-tablet-sideways-dark-ringing-alarm.png`
- tablet sideways, dark: ringing (timer): `084-tablet-sideways-dark-ringing-timer.png`

## phone, dark without true black

- phone, dark without true black: alarms: `085-phone-dark-without-true-black-alarms.png`
- phone, dark without true black: world: `086-phone-dark-without-true-black-world.png`
- phone, dark without true black: timer: `087-phone-dark-without-true-black-timer.png`
- phone, dark without true black: stopwatch: `088-phone-dark-without-true-black-stopwatch.png`
- phone, dark without true black: new alarm: `089-phone-dark-without-true-black-new-alarm.png`
- phone, dark without true black: new alarm (scrolled): `090-phone-dark-without-true-black-new-alarm-scrolled.png`
- phone, dark without true black: settings: `091-phone-dark-without-true-black-settings.png`
- phone, dark without true black: settings (scrolled 1): `092-phone-dark-without-true-black-settings-scrolled-1.png`
- phone, dark without true black: settings (scrolled 2): `093-phone-dark-without-true-black-settings-scrolled-2.png`
- phone, dark without true black: settings (scrolled 3): `094-phone-dark-without-true-black-settings-scrolled-3.png`
- phone, dark without true black: ringing (alarm): `095-phone-dark-without-true-black-ringing-alarm.png`
- phone, dark without true black: ringing (timer): `096-phone-dark-without-true-black-ringing-timer.png`

## restart, still locked

- alarm set for 6:46
- restarted, not unlocked
- restart, still locked: after the restart (locked): `097-restart-still-locked-after-the-restart-locked.png`
- restart, still locked: the alarm ringing: `098-restart-still-locked-the-alarm-ringing.png`
- restart, still locked: Alarms after unlocking: `099-restart-still-locked-alarms-after-unlocking.png`
