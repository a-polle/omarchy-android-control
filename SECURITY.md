# Security

## Reporting a vulnerability

Report it privately through GitHub's [private vulnerability reporting](https://github.com/omacom/omarchy-android-control/security/advisories/new), not in a public issue. Fixes ship as a new release.

## Trust model

The server can read everything on the phone's screen and press anything on it, so it trusts only two things: that a connection comes from adbd's uid (shell, or root), and that the connection proves the secret the client started it with. The README's *What it refuses* lists how each is checked.

What it does not defend against:

- **Anything that can already run adb against the phone.** adbd's own shell can do everything this server does, so a process on the computer that can reach the adb server is outside what this server can protect.
- **A local process denying service.** One can hold connections open or squat the socket name before the server binds it. That blocks the agent; it does not let anything through.
- **Fields Android does not mark as passwords.** Their text is read like any other. Omarchy's agent skill tells agents to treat such fields as secrets anyway.
