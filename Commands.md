# 🧭 **RallyHelper Commands**

RallyHelper keeps its command set intentionally small and easy to remember.  
All commands start with:

```
/rally
```

---

## 📌 **Core Commands**

### **`/rally`**
Opens or closes the main RallyHelper UI window.

---

### **`/rally status`**
Prints all current timers to your chat window:

- Ony SW / OG  
- Nef SW / OG  
- ZG last drop  
- DMF last seen  
- Warchief’s Blessing  

Useful when you want a quick text‑only overview.

---

### **`/rally share`**
Inserts your current timers into the chat edit box.

You can then press **Enter** to share them with:

- guild  
- party  
- raid  
- or any channel you choose  

RallyHelper never sends messages automatically — *you* decide where to post.

---

### **`/rally request`**
Requests timers from other RallyHelper users in the channel.

Triggers:

- `REQ` → other players respond with `TIMER_*`  
- Requires 5 confirmations to accept sync timers  
- Safe, lightweight, and non‑spammy  

---

## 🛠️ **UI & Settings**

### **`/rally lock`**
Toggles UI locking.

- **Locked** → cannot move the window  
- **Unlocked** → drag freely  

---

### **`/rally reset`**
Resets UI position and size to defaults.

Useful if the window ends up off‑screen or after changing resolution.

---

### **`/rally debug`**
Prints internal debug information:

- last confirmed events  
- timestamps  
- DMF/ZG detection info  
- internal state useful for troubleshooting  

This command is optional and mostly for advanced users or developers.

---

## 🧪 **Developer / Testing Commands**

*(These are not required for normal gameplay but useful for addon authors or testers.)*

### **`/rally users`**
Shows how many RallyHelper users were active in the last 60 seconds.

Useful for checking channel population.

---

## 🖱️ **Minimap Button Controls**

The minimap button supports several shortcuts:

- **Left‑click** → toggle UI  
- **Right‑click** → print status  
- **Shift + Left‑click** → share timers  
- **Alt + Click** → resize UI  
- **Alt + Drag** → move minimap button  

---

## ❤️ **Philosophy**
RallyHelper keeps its command set intentionally small:

- no configuration windows  
- no complex menus  
- no hidden features  

Just clean, simple, reliable commands that do exactly what they say.
