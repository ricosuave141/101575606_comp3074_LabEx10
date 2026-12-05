# How to run

1. Unzip this folder somewhere (no spaces in the path is safest).
2. In a terminal inside the folder:  npm install
3. Open Android Studio > Device Manager > start your emulator.
4. Run:  npx expo start
5. When Expo is running, press  a  to open it on the Android emulator.

If something is weird: stop Expo and run  npx expo start -c  (clears the cache).

## What to show for the demo (checklist)
- List loads from JSONPlaceholder (you'll see the spinner first)
- Tap a few different contacts -> Details shows the matching person
- Scroll down: address, geo (lat/lng), company all shown
- Tap the blue phone number -> dialer opens (or a readable error if the emulator has no dialer)
- Back arrow returns to Contacts
- Network error test: turn on airplane mode in the emulator, reload the app (press r in Expo) -> red error text, no crash
