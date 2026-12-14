# omarchy-android-control

The part of `omarchy phone` that runs on the phone. `omarchy phone` lets an agent on Omarchy use a person's Android phone: read the screen, press what is on it, type, swipe and take screenshots. This is the server it talks to, a single Java file built into a dex.

Android's own tools are too slow for an agent that looks at the screen after every step: `uiautomator dump` takes about two seconds to read the screen and `screencap` about 600 ms, because each starts a fresh process that connects to the accessibility service from scratch. This server connects once and stays, so on Google's Android 14 emulator a screen read takes 2 to 16 ms, a JPEG screenshot about 45 ms, and a tap about 60 ms.

## How it runs

Nothing is installed on the phone. The client in Omarchy (`default/phone/omarchy_phone` in [omacom/omarchy](https://github.com/omacom/omarchy)) pushes the dex to `/data/local/tmp` over adb and starts it with `app_process` as the adb shell user, the way `uiautomator` and scrcpy run their own code. It needs USB or wireless debugging turned on, and nothing else: no root, no app, no accessibility service to enable.

```sh
adb push omarchy-android-control.dex /data/local/tmp/omarchy-android-control.dex
adb shell 'read -r s; (printf "%s\n" "$s" | CLASSPATH=/data/local/tmp/omarchy-android-control.dex nohup app_process / org.omarchy.phone.Server <build> >/data/local/tmp/omarchy-android-control.log 2>&1 &)' <<< "$secret"
adb forward tcp:0 localabstract:omarchy-phone
```

`<build>` is any name the client wants to recognise this server by; Omarchy uses the first 12 hex digits of the dex's SHA-256, so it can tell a server an older version left running and replace it. The secret, at least 32 characters, is read from stdin so it never shows in the phone's process list.

The server leaves after ten minutes without a request, because while it is connected Android has accessibility switched on for every app, and some apps (banking ones especially) refuse to run beside it. The client starts it again on the next command.

## Protocol

One JSON object per line each way, on the abstract socket `omarchy-phone`. Every reply has `ok`. A failed request has `ok: false`, an `error` to show, and a `kind`: `usage` for an unknown command, action or key name, or an argument Android rejects as out of range, `gone` for a control no longer on screen or no longer where it was listed, and `failed` for anything else, a missing argument included.

A connection starts with a handshake that proves both ends hold the secret, server first:

1. The client sends `{"cmd":"hello","nonce":N}`. The server replies with `build`, `proof` = HMAC-SHA256(secret, `"server:" + N`) in hex, and its own `nonce` M. The client checks `proof` before sending anything else.
2. The client sends `{"cmd":"auth","proof":P}` with P = HMAC-SHA256(secret, `"client:" + M`).

Anything else before `auth` succeeds, a wrong proof, a line over 4 KiB, a read waiting more than 2 s, or a handshake taking more than 3 s in all closes the connection without a reply. After `auth`, lines may be up to 16 MiB and a connection may sit idle for 60 s.

After that:

| Command | Arguments | Reply |
|---|---|---|
| `info` | | `model`, `sdk`, `release`, `width`, `height`, `rotation`, `awake`, `locked`, `secure` |
| `apps` | | `apps`: each launcher app's `name`, `package` and `activity` |
| `tree` | | `windows` (top first: `id`, `type`, `title`, `package`, `active`, `focused`, `layer`, `bounds`) and `nodes` (`key`, `parent`, `class`, `text`, `desc`, `hint`, `id`, `bounds`, `flags`), plus the display's `width`, `height` and `rotation` |
| `act` | `key` from the last `tree`, `action` (`click`, `longclick`, `settext` with `text`, `imeenter`, `scrollforward`, `scrollbackward`), and the guards below | `done`, and for `settext` the field's `text` after |
| `tap` | `x`, `y`, optional `hold` in ms | |
| `swipe` | `x1`, `y1`, `x2`, `y2`, optional `ms` | |
| `key` | `name` as in `KEYCODE_<name>`, optional `meta`; `check: true` only validates the name | `code` |
| `text` | `text`, typed into the focused field | `via`: `field` or `keys` |
| `mark` | | `mark`: a count of screen changes so far |
| `settle` | `since` (a `mark`), optional `first`, `quiet` and `timeout` in ms | `changed`, `settled` |
| `screenshot` | optional `format` (`jpeg`, or anything else for PNG), `quality`, `scale` below 1 | `data` in base64, `width`, `height`, `screenWidth`, `screenHeight` |

`bounds` and `box` are `[left, top, right, bottom]` in screen pixels. A password field's text is never sent.

`act` checks a control against what the client last saw only when asked to, with any of these: `box`, the bounds it was listed with; `says`, its text (empty for a password), content description and hint joined by `\x1f`; `textIs`, its text alone, for a field whose box changes as it is typed into. A control that no longer matches is `gone`. Omarchy's client always sends `box` and `says`, or `textIs` for `imeenter`, so a list row recycled to show something else does not take a press meant for the old one.

## What it refuses

- **Anyone but adbd.** Any app on the phone can reach an abstract socket, so the server serves only connections from the shell uid, which is adbd's, or from root, which adbd runs as on a debug build and which can do all this anyway.
- **Anyone without the secret.** Any process on the computer can reach adbd's forward, so a connection gets nothing until it proves the secret, and the server proves it first, so the client sends nothing to something else squatting the socket name.
- **Input on a phone locked with a PIN, pattern or password.** Every `act`, `tap`, `swipe`, `key` and `text` checks the lock screen just before it acts; all but `act` wake the screen first. A swipe-to-unlock screen has nothing to protect and is not refused.
- **Typing a password.** `text` types only into the focused field, and neither it, `settext` nor a `key` that types a character goes into a password field.
- **Acting on a control that moved,** when the client sends the guards above.

## Building

Needs a JDK (17 or newer), `curl` and Python 3.

```sh
bin/fetch-sdk   # Google's android.jar and d8, pinned by checksum, into sdk/
bin/build       # build/omarchy-android-control.dex
test/smoke      # against the one phone or emulator adb sees
```

The SDK pieces are only compiled against; nothing of them ends up in the dex. Omarchy installs it from the `omarchy-android-control` package in [omacom/omarchy-pkgs](https://github.com/omacom/omarchy-pkgs), as `/usr/share/omarchy-android-control/omarchy-android-control.dex`.

## License

MIT. See `LICENSE`.
