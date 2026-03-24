### 🧭 RallyHelper Commands

RallyHelper keeps its command set intentionally small and easy to remember.  
All commands begin with:

```text
/rally
```

---

### 📌 Core Commands

**`/rally`**  
Opens or closes the main RallyHelper UI window.

**`/rally status`**  
Prints current timers to your chat window:
- Onyxia (SW / OG)  
- Nefarian (SW / OG)  
- ZG last drop  
- DMF last seen  
- Warchief’s Blessing

**`/rally share`**  
Inserts your current timers into the chat edit box so you can paste them into guild/party/raid/any channel. RallyHelper never sends these automatically.

**`/rally request`**  
Requests timers from other RallyHelper users in the channel.  
Workflow:
- Sends a `REQ` to the channel  
- Other clients reply with `TIMER_*` messages  
- RallyHelper verifies responses and accepts only plausible timestamps

> **Note:** outgoing timer messages include an addon version tag (`vN`). Ask channel users to update to the same version for best results.

---

### 🛠 UI and Settings

**`/rally lock`**  
Toggles UI locking (locked = cannot move; unlocked = draggable).

**`/rally reset`**  
Resets UI position and size to defaults (useful after resolution changes).

**`/rally debug`**  
Toggles debug output. Shows received events, verification logs, timestamps, DMF/ZG detection, unconfirmed events and other internal state. Intended for troubleshooting and testing.

---

### 🔊 Sound and Notifications

**`/rallysound`** — sound control and configuration  
Usage:
- `/rallysound on` — enable buff sounds  
- `/rallysound off` — disable buff sounds  
- `/rallysound set <EVENT> <path>` — set a custom sound file for an event (example: `ONY_A Sound\\Interface\\PVPFlagTakenHordeMono.wav`)  
- `/rallysound volume <0-100>` — set playback volume percent

**`/rallytoast`** — toast mode (how confirmations are shown)  
Usage:
- `/rallytoast chat` — show confirmations in chat (legacy behavior)  
- `/rallytoast ui` — show confirmations via UI toast (if available)  
- `/rallytoast none` — suppress confirmation messages

Default can be set to `none` to avoid confusing chat spam; users can re-enable chat toasts if they prefer.

---

### 🚫 Ignore Noisy Senders

**`/rallyignore`** — temporarily ignore problematic senders  
Usage:
- `/rallyignore add <name>` — ignore a sender  
- `/rallyignore remove <name>` — stop ignoring a sender  
- `/rallyignore list` — list currently ignored names

Use this to block known buggy clients until they update.

---

### 🧪 Developer and Testing Commands

**`/rally users`**  
Shows how many RallyHelper users were active in the last 60 seconds.

**Debug wrappers (developer only)**  
Temporary debug helpers may be present on your client for testing (not required for normal users):
- `RH_TestPlay("EVENT")` — play the configured sound for an event (test hook)  
- `RH_DebugAcceptEvent(ev, ts)` — call the internal AcceptEvent wrapper for testing

These are intended for maintainers and testers; they may be removed in future releases.

---

### 🖱 Minimap Button Controls

- **Left‑click** → toggle UI  
- **Right‑click** → print status  
- **Shift + Left‑click** → share timers  
- **Alt + Click** → resize UI  
- **Alt + Drag** → move the minimap button  
- **Middle‑click** → open the Unconfirmed Buffs window

---

### ❤️ Philosophy

RallyHelper stays intentionally minimal:
- no complex menus  
- no hidden features  
- clear, auditable sync behavior (version tags, ignore list, sanity checks)
