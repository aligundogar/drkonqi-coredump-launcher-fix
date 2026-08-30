# drkonqi-coredump-launcher Session Restore Fix

Fix for the crash: `"Not exactly one fd passed by systemd. Quel malheur!"`

## Problem

The `drkonqi-coredump-launcher` is a **socket-activated service** that expects exactly one file descriptor from systemd. However, KDE's session manager (ksmserver) saves it in the session and restores it on login with a `-session` argument, causing immediate crash.

## Root Cause

```cpp
// src/coredump/launcher/main.cpp - current code (incomplete)
int main(int argc, char **argv)
{
    QGuiApplication app(argc, argv);
    QCoreApplication::setAttribute(Qt::AA_DisableSessionManager);  // Only this!
    // ...
    if (sd_listen_fds(false) != 1) {
        qFatal("Not exactly one fd passed by systemd. Quel malheur!");
        return 1;
    }
}
```

When ksmserver restores the session:
```
ExecStart=/usr/lib/x86_64-linux-gnu/libexec/drkonqi-coredump-launcher -session <id>
```

No socket fd is passed → `sd_listen_fds(false)` returns 0 → `qFatal()` → SIGABRT → core dump

## Solution

The fix adds:
1. **Complete session management disabling** (pattern from plasma-workspace)
2. **Graceful handling of `-session` argument** - exit cleanly instead of aborting

## Fixed Code

See `src/coredump/launcher/main.cpp.fixed` for the complete fix.

## Workaround (Immediate)

Remove drkonqi entries from `~/.config/ksmserverrc`:
```bash
# Keep only actual user apps (konsole, etc.)
# Remove all programN/restartCommandN for drkonqi-coredump-launcher
```

## Upstream

This fix should be submitted to: https://invent.kde.org/plasma/drkonqi
