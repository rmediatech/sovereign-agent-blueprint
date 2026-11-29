---
name: sovereign-sentinel
description: Universal Sovereign Attention & Tactical Operator Notification Standard. Use when notifying the operator of completed builds, test suite results, security triggers, or milestone events without breaking their cognitive flow.
---

# 🔔 Sovereign Sentinel: Attention & Feedback Standard

> **Objective:** Deliver crisp, respectful, tactile auditory or visual alerts to the operator when long-running commands, builds, or crucible test suites finish.

---

## 🧭 1. The Core Philosophy of Operator Attention

A great AI co-pilot respects the human operator's cognitive flow state:
1. **Never Spurt Noise**: Do not alert on trivial, sub-second commands.
2. **Alert on Transitions**: When a build taking $>10$ seconds finishes, or when a critical test battery passes/fails, emit a discrete, distinctive tone or desktop notification.
3. **Multi-Sensory Feedback**: In terminal environments, audio chimes (PipeWire, ALSA, or macOS `afplay`) provide instant proprioception without forcing the operator to stare at a progress bar.

---

## 🛠️ 2. Portable Implementation Pattern

### POSIX Shell Sentinel Helper (`notify-done.sh`):

```bash
#!/bin/sh
# Portable notification helper for long-running tasks
EXIT_CODE=$1
TASK_NAME=${2:-"Operation"}

if [ "$EXIT_CODE" -eq 0 ]; then
    # Success Tone / Notification
    if command -v pw-play >/dev/null 2>&1; then
        pw-play /usr/share/sounds/freedesktop/stereo/complete.oga &
    elif command -v afplay >/dev/null 2>&1; then
        afplay /System/Library/Sounds/Glass.aiff &
    fi
    printf "\033[32m[✓] %s Completed Successfully\033[0m\n" "$TASK_NAME"
else
    # Error Alert
    if command -v pw-play >/dev/null 2>&1; then
        pw-play /usr/share/sounds/freedesktop/stereo/dialog-warning.oga &
    elif command -v afplay >/dev/null 2>&1; then
        afplay /System/Library/Sounds/Sosumi.aiff &
    fi
    printf "\033[31m[✗] %s FAILED (Exit Code: %d)\033[0m\n" "$TASK_NAME" "$EXIT_CODE"
fi
```

### Usage in Long-Running Builds:
```bash
cargo build --release; ./scripts/notify-done.sh $? "Production Build"
```
