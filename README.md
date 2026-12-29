# Fictus Lock — Android starter (v0.1.0)

## Open
1. Install Android Studio (Ladybug or newer).
2. Open this `FictusLock` folder.
3. Let Gradle sync; use JDK 17.
4. Run on a real Android device (Android 8.0+).

## Current prototype
- Compose dashboard
- Add daily tasks and mark them complete
- Strict mode preference
- Accessibility service scaffold
- Lock screen shown when a selected package is detected

## Important limitations in this first scaffold
- App selection UI is not implemented yet. The blocking service only blocks package names stored in `blocked_packages`; currently the app has no UI to populate that set. This is the next development step.
- Task data is stored locally in SharedPreferences for the first prototype, not yet Room.
- This is not a full-device lock. Android consumer apps cannot safely or reliably disable all phone functions. Emergency calls, Settings, launcher and system components must remain accessible.
- Accessibility-based blocking can be bypassed on some devices, may behave differently by manufacturer, and requires explicit user opt-in in Android Settings. Google Play has strict policy requirements for AccessibilityService use; the app must disclose its purpose and obtain consent.
- No PIN override, emergency exit, schedule engine, app picker, or Play Store compliance flow yet.
- Task completion currently means the user manually checks a task. The app does not verify real-world completion.

## Next milestone
Implement installed-app picker, persist selected package names, add a safe emergency override, then replace SharedPreferences with Room and add daily task reset/scheduling.
