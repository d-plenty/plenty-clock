# sizes: failure

- commit: bc8463440ea6e554ce66bf49c59235aaa3e06d87
- ref: check/clock-0.4
- run: https://github.com/plentysoftware/plenty-clock/actions/runs/47285546120
- time: 2026-12-04T07:04:53Z

## Errors
```
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:70:36 Classifier 'class CalendarContract : Any' does not have a companion object, so it cannot be used as an expression.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:71:29 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:72:39 Unresolved reference 'CALLER_IS_SYNCADAPTER' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:73:39 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:74:39 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:74:67 Unresolved reference 'ACCOUNT_TYPE_LOCAL' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:52 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:87 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:110 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:77:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:78:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:78:49 Unresolved reference 'ACCOUNT_TYPE_LOCAL' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:79:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:80:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:81:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:82:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:82:58 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:83:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:84:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:85:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:88:38 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:89:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:90:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:91:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:92:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:93:21 Unresolved reference 'Events' on receiver of type 'Unit'.

> Task :app:compileFossDebugKotlin FAILED
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run-1796367746158.json

--
FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileFossDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: NO_COMPANION_OBJECT
       Kotlin compiler error
         Classifier 'class CalendarContract : Any' does not have a companion object, so it cannot be used as an expression.
```
## End of the log
```
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/ContactsHelper.kt:1344:50 'static field PROTOCOL: String' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/ContactsHelper.kt:1345:47 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/ContactsHelper.kt:1345:50 'static field CUSTOM_PROTOCOL: String' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/Converters.kt:41:34 Condition is always 'false'.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/LocalContactsHelper.kt:21:97 Unchecked cast of 'MutableList<Contact?>' to 'ArrayList<Contact>'.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/LocalContactsHelper.kt:78:46 'static fun getBitmap(p0: ContentResolver!, p1: Uri!): Bitmap!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/LocalContactsHelper.kt:150:67 Unchecked cast of 'MutableList<Long?>' to 'ArrayList<Long>'.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/MyContextWrapper.kt:25:26 'constructor(p0: String!): Locale' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/MyContextWrapper.kt:38:71 'field locale: Locale!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/MyContextWrapper.kt:44:16 'field locale: Locale!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/SimpleContactsHelper.kt:333:38 'fun getDrawable(p0: Int): Drawable!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/SimpleContactsHelper.kt:385:22 'fun into(p0: Int, p1: Int): FutureTarget<Bitmap!>!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:141:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:141:28 'static field PROTOCOL_AIM: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:142:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:142:28 'static field PROTOCOL_YAHOO: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:143:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:143:28 'static field PROTOCOL_MSN: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:144:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:144:28 'static field PROTOCOL_ICQ: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:145:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:145:28 'static field PROTOCOL_SKYPE: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:146:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:146:28 'static field PROTOCOL_GOOGLE_TALK: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:147:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:147:28 'static field PROTOCOL_QQ: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:148:25 'class Im : Any, ContactsContract.CommonDataKinds.CommonColumns, ContactsContract.DataColumnsWithJoins' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:148:28 'static field PROTOCOL_JABBER: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/helpers/VcfExporter.kt:171:66 'static fun getBitmap(p0: ContentResolver!, p1: Uri!): Bitmap!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/interfaces/ItemMoveCallback.kt:23:40 'val adapterPosition: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/interfaces/ItemMoveCallback.kt:23:64 'val adapterPosition: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/models/SimpleContact.kt:68:38 'static fun compare(p0: String!, p1: String!): Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/models/SimpleContact.kt:88:38 'static fun compare(p0: String!, p1: String!): Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/models/contacts/Contact.kt:242:34 'static fun compare(p0: String!, p1: String!): Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/models/contacts/Contact.kt:261:38 'static fun compare(p0: String!, p1: String!): Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/FingerprintTab.kt:22:35 'constructor(): Handler' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/MyRecyclerView.kt:20:37 'constructor(): Handler' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/MyRecyclerView.kt:232:23 'val adapterPosition: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/RenamePatternTab.kt:135:24 Java type mismatch: inferred type is 'Date?', but 'Date' was expected.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuItemPopup.kt:124:35 'val defaultDisplay: Display!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuItemPopup.kt:124:50 'val width: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuView.kt:144:35 'val defaultDisplay: Display!' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/fossify/commons/views/bottomactionmenu/BottomActionMenuView.kt:144:50 'val width: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/ConnectJoinActivity.kt:222:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/ConnectJoinActivity.kt:235:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/connect/FamilyContacts.kt:301:24 Unnecessary non-null assertion (!!) on a non-null receiver of type 'JsonObject'.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:54:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:55:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:56:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/ColourDialog.kt:57:13 'lateinit' is unnecessary: definitely initialized in constructors.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/settings/PlentySettingsScreen.kt:402:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/ui/PlentyUi.kt:345:30 'var isChecked: Boolean' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:155:16 'var statusBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:156:16 'var navigationBarColor: Int' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:344:20 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:366:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.
w: file:///home/runner/work/plenty-clock/plenty-clock/plenty-apps/commons/src/main/kotlin/org/plentysoftware/welcome/PlentyWelcome.kt:426:32 'fun announceForAccessibility(p0: CharSequence!): Unit' is deprecated. Deprecated in Java.

> Task :plenty-apps:commons:compileDebugJavaWithJavac
> Task :plenty-apps:commons:compressDebugJavaRes
> Task :plenty-apps:commons:bundleLibCompileToJarDebug
> Task :plenty-apps:commons:bundleLibRuntimeToDirDebug

> Task :app:compileFossDebugKotlin
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:70:36 Classifier 'class CalendarContract : Any' does not have a companion object, so it cannot be used as an expression.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:71:29 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:72:39 Unresolved reference 'CALLER_IS_SYNCADAPTER' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:73:39 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:74:39 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:74:67 Unresolved reference 'ACCOUNT_TYPE_LOCAL' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:52 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:87 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:75:110 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:77:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:78:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:78:49 Unresolved reference 'ACCOUNT_TYPE_LOCAL' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:79:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:80:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:81:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:82:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:82:58 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:83:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:84:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:85:21 Unresolved reference 'Calendars' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:88:38 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:89:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:90:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:91:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:92:21 Unresolved reference 'Events' on receiver of type 'Unit'.
e: file:///home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:93:21 Unresolved reference 'Events' on receiver of type 'Unit'.

> Task :app:compileFossDebugKotlin FAILED
gradle/actions: Writing build results to /home/runner/work/_temp/.gradle-actions/build-results/__run-1796367746158.json

[Incubating] Problems report is available at: file:///home/runner/work/plenty-clock/plenty-clock/build/reports/problems/problems-report.html

FAILURE: Build failed with an exception.

* What went wrong:
Execution failed for task ':app:compileFossDebugKotlin' (registered by plugin 'com.android.internal.application').
> A failure occurred while executing org.jetbrains.kotlin.compilerRunner.btapi.BuildToolsApiCompilationWork
   > Kotlin compiler: NO_COMPANION_OBJECT
       Kotlin compiler error
         Classifier 'class CalendarContract : Any' does not have a companion object, so it cannot be used as an expression.
         Location: /home/runner/work/plenty-clock/plenty-clock/app/src/debug/kotlin/org/plentysoftware/clock/DebugCheck.kt:70

* Try:
> Run with --stacktrace option to get the stack trace.
> Run with --info or --debug option to get more log output.
> Run with --scan to get full insights from a Build Scan (powered by Develocity).
> Get more help at https://help.gradle.org.

Deprecated Gradle features were used in this build, making it incompatible with Gradle 10.

You can use '--warning-mode all' to show the individual deprecation warnings and determine if they come from your own scripts or plugins.

For more on this, please refer to https://docs.gradle.org/9.8.2/userguide/command_line_interface.html#sec:command_line_warnings in the Gradle documentation.

BUILD FAILED in 2m 25s
54 actionable tasks: 54 executed
```
