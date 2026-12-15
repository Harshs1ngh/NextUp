NEXT UP - build the Android APK (no Android Studio needed)

1. Make a free account at github.com and create a new repository (any name, Private is fine).
2. Upload everything in this folder to it, including the hidden ".github" folder.
   On a computer: open the new repo, click "uploading an existing file", then drag all the
   contents of this folder in. (If .github is missing, use "Add file > Create new file" and
   type .github/workflows/build.yml, then paste the contents of that file.)
3. Open the repo's "Actions" tab. The "Build Android APK" job starts by itself (about 5-8 min).
4. When it shows a green tick, open it, scroll to "Artifacts", download "NextUp-apk" (a zip),
   unzip it to get app-debug.apk.
5. Send app-debug.apk to your phone, open it, and allow "Install unknown apps" when asked.
6. First launch: allow notifications, and tap "Allow" on the exact-alarms banner, then turn on
   "Alarms & reminders" for Next Up.

Tip: also set Battery > Next Up > "Unrestricted" so the phone never delays your alarms.

ALTERNATIVE (laptop with Android Studio): run "npm ci", "npx cap sync android", then
"npx cap open android" and use Build > Build APK(s).
