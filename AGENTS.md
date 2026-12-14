# Working on omarchy-android-control

The server `omarchy phone` runs on an Android phone. Read README.md first.

## Principles

- **One file, no dependencies.** Only Java and the Android framework the phone already has. Hidden APIs are reached by reflection, and anything a given Android lacks fails that one request, never the server.
- **Fail closed.** Nothing is served before the handshake, and what the server refuses (the README's *What it refuses* says exactly what) it refuses before acting, never after. Keep that list true when changing either.
- **The protocol is shared with Omarchy.** The client is `default/phone/omarchy_phone` in omacom/omarchy. A change to a command, a reply or the handshake lands there too, and in the README's table.
- **Comments say what the code cannot,** in a line or two. The reasoning goes in the commit message.

## Checks

```sh
bin/fetch-sdk && bin/build
test/smoke   # with a phone or emulator on adb
```

CI runs both, the smoke test on Android API 26, 30, 34 and 35 emulators.
