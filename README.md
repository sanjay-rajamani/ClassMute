# ClassMute (Android)

<p align="center">
  <img src="assets/ClassMute-logo.gif" width="220" alt="Animated ClassMute app logo">
</p>

Auto-mutes your phone during classes, un-mutes in breaks and free periods, and tracks attendance per subject.

## Download

[Download the latest ClassMute APK](https://github.com/sanjay-rajamani/ClassMute/releases/latest/download/ClassMute.apk) from GitHub Releases. The release asset must be named `ClassMute.apk` for this link to work.

## Run it
1. Install Android Studio (latest stable) and open this folder (`ClassMute`).
2. Let Gradle sync (needs internet the first time).
3. Plug in your Android phone (USB debugging on) and press Run, or Build > Build APK(s).
4. On first launch tap "Grant access" on the Today tab and allow ClassMute under Do Not Disturb access.
   (Android requires this for any app to set the ringer to silent. The app does not turn on DND mode.)
5. Optional: allow "Alarms & reminders" so muting happens exactly on time.

## How to use
- Attendance tab: add subjects, set required % (default 75).
- Timetable tab: add periods for each weekday. Gaps between periods = breaks / free time (un-muted).
- Today tab: mark each class Present / Absent / Cancelled by staff / Holiday.
  Cancelled and Holiday are not counted and the phone is not muted for them.
- Reschedule: extra class or swap on one day only, without touching the weekly timetable.

Min Android 8.0 (API 26).
