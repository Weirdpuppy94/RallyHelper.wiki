# ❓ **RallyHelper – FAQ**

## **What does RallyHelper actually do?**
RallyHelper tracks the major world buff events on Turtle WoW:

- Onyxia  
- Nefarian  
- ZG Heart  
- Warchief’s Blessing  
- Darkmoon Faire  

It listens for NPC yells, confirms events with other players, and shows a clean UI with cooldowns and last‑seen timers.

---

## **How does RallyHelper synchronize timers?**
RallyHelper uses a **multi‑user verification system** to prevent fake or incorrect timers.

- Yell‑based events → require **2 confirmations**  
- Sync‑based events (TIMER\_*) → require **5 confirmations**

This ensures that only widely‑agreed data is accepted.

You can request timers manually:

```
/rally request
```

Or let RallyHelper request them automatically on login.

---

## **Why do I see “ready” even though I got the buff?**
Because RallyHelper only stores **confirmed** events.

If you were the **only** player who sent the event (or the only RallyHelper user nearby), the addon cannot confirm it.

You will see:

- **ready** → no confirmed timer  
- **unconfirmed** → not enough confirmations yet  
- **cooldown** → confirmed timer running  

---

## **Why do I not see unconfirmed events?**
Unconfirmed events are only shown when:

- you **do not** have a confirmed timer  
- and the event came from **another player**

Your own events are **never** shown as unconfirmed to avoid confusion.

---

## **Why are my timers different from another player’s timers?**
Because:

- you may have different confirmed events  
- you may have received different TIMER\_* sync messages  
- one of you may have been present for a yell the other missed  
- one of you may have LazyPig or another conflicting addon active  

RallyHelper never overwrites a confirmed timer unless enough players agree.

---

## **Why does the addon use a separate channel?**
To avoid:

- chat spam  
- guild spam  
- whisper spam  
- conflicts with other addons  

The channel is lightweight and only used for:

- REQ  
- TIMER\_*  
- confirmation messages  

No unnecessary traffic.

---

## **Is RallyHelper compatible with LazyPig?**
**Not reliably.**

LazyPig modifies:

- global `string.*` functions  
- chat event hooks  
- channel parsing logic  

This can break RallyHelper’s ability to:

- parse events  
- confirm timers  
- synchronize data  

If timers do not sync correctly, try disabling LazyPig.

---

## **Does RallyHelper use server time?**
No.  
RallyHelper uses **only real events**:

- NPC yells  
- confirmed sync messages  
- DMF NPC detection  

No server‑time tricks, no guessing, no hidden logic.

---

## **Does RallyHelper send spam to other players?**
No.  
It only sends:

- REQ (when you ask for timers)  
- TIMER\_* (when responding to a request)  
- confirmation messages (minimal, sanitized)  

Everything else is local.

---

## **How do I move or resize the UI?**
- Drag the window normally  
- Use the minimap button  
- Alt‑click the minimap button to resize  
- `/rally lock` toggles locking  

---

## **How do I share my timers in chat?**
Use:

```
/rally share
```

This inserts a formatted timer summary into your chat box.

---

## **How do I reset the UI?**
Use:

```
/rally reset
```

This resets UI position and size.

---

## **Where are the timers stored?**
In your SavedVariables:

```
WTF/Account/<Name>/SavedVariables/RallyHelper.lua
```

Timers persist across sessions.

---

## **Does RallyHelper work without other players?**
Yes — but only for:

- yells  
- DMF detection  
- your own events  

Sync requires other RallyHelper users.

---

## **Will RallyHelper ever add warnings or buff planning?**
No.  
RallyHelper stays intentionally lightweight and will never become a worldbuff guide.

