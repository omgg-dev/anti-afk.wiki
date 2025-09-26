# Anti-AFK (Unity)

A lightweight Unity component that prevents players from staying idle (AFK) for too long.  
It provides configurable timers, countdowns, and UnityEvents so you can react to AFK behavior (e.g., skip turns, kick players, show UI warnings).

---

## 📖 Overview

The **Anti-AFK** system tracks player input and detects inactivity.  
- If a player is idle for too long, a countdown starts.  
- During the countdown, the player has a chance to wake up by pressing a key or moving the mouse.  
- If the countdown ends, the system either **skips the player’s turn** or **kicks them** (depending on settings).  
- You can subscribe to UnityEvents to react in your own game logic (UI, networking, player manager, etc.).

---

## ⚙️ Settings

The `AntiAfk` MonoBehaviour exposes the following fields in the Inspector (with Odin Inspector support):

| Setting                | Type    | Default | Description                                                                 |
|-------------------------|---------|---------|-----------------------------------------------------------------------------|
| **Wait For Input Secs** | `float` | `30`    | Time (in seconds) of inactivity before the AFK countdown starts.            |
| **Countdown Secs**      | `float` | `15`    | Duration (in seconds) of the countdown before action is taken.              |
| **Is Strict**           | `bool`  | `true`  | If enabled, players can eventually be kicked after too many AFK turns.      |
| **Max AFK Turns**       | `int`   | `3`     | Number of tolerated AFK turns before a player is kicked (only if strict).   |

---