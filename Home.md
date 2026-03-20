# 🐢 **RallyHelper – Lightweight World Buff Tracker for Turtle WoW**

RallyHelper is a **minimalistic, safe, and community‑friendly** world buff tracker designed specifically for **Turtle WoW**.  
It focuses on **accuracy, transparency, and zero spam**, without any unnecessary features or heavy UI frameworks.

---

## ⭐ **What RallyHelper Does**
- Tracks **Onyxia**, **Nefarian**, **ZG Heart**, **DMF**, and **Warchief’s Blessing**  
- Detects NPC yells reliably (Stormwind & Orgrimmar)  
- Confirms events only when **multiple players** agree  
- Shows a clean, compact UI with cooldowns and last‑seen timers  
- Shares timers safely through a dedicated channel  
- Survives broken Lua environments (SuperAPI, LazyPig, etc.)  
- Stays lightweight — no map markers, no warnings, no noise  

---

## 🔄 **How Synchronization Works**
RallyHelper uses a **multi‑user verification system**:

- Yell‑based events → require **2 confirmations**  
- Sync‑based events (TIMER\_*) → require **5 confirmations**  
- Prevents fake timers, ghost timers, and manipulation  
- Ensures only widely‑agreed data is accepted  

Players can request timers manually:

```
/rally request
```

Or automatically on login.

---

## ⚠️ **Known Addon Incompatibilities**
### **LazyPig**
LazyPig modifies global Lua functions and chat hooks, which can interfere with RallyHelper’s event parsing.

Symptoms include:

- Timers not syncing  
- Confirm events not processed  
- REQ/TIMER sync not working  

If you experience issues, try disabling LazyPig.

---

## 📦 **Installation**
1. Download the latest release from GitHub  
2. Extract into your Turtle WoW `Interface/AddOns` folder  
3. Ensure the folder is named **RallyHelper**  
4. Launch the game — RallyHelper joins its channel automatically  

---

## 🧭 **Navigation**
- **`[Anscheinend war das Ergebnis nicht sicher anzuzeigen. Lassen Sie uns die Dinge ändern und etwas anderes ausprobieren!]`** – planned features, ideas, and development goals  
- **`[Anscheinend war das Ergebnis nicht sicher anzuzeigen. Lassen Sie uns die Dinge ändern und etwas anderes ausprobieren!]`** – common questions and troubleshooting  
- **`[Anscheinend war das Ergebnis nicht sicher anzuzeigen. Lassen Sie uns die Dinge ändern und etwas anderes ausprobieren!]`** – version history  
- **`[Anscheinend war das Ergebnis nicht sicher anzuzeigen. Lassen Sie uns die Dinge ändern und etwas anderes ausprobieren!]`** – all `/rally` commands  

---

## ❤️ **Philosophy**
RallyHelper is intentionally:

- lightweight  
- transparent  
- safe  
- community‑driven  

It will **never** become a worldbuff guide, planner, or warning system.  
It stays a **simple, reliable tracker** — nothing more.
