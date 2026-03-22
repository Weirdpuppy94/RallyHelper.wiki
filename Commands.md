# 🧭 **RallyHelper Commands**

RallyHelper keeps its command set intentionally small and easy to remember.  
All commands begin with:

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

- Onyxia (SW / OG)  
- Nefarian (SW / OG)  
- ZG last drop  
- DMF last seen  
- Warchief’s Blessing  

Perfect for a quick text‑only overview.

---

### **`/rally share`**  
Inserts your current timers into the chat edit box.  
You decide where to send them:

- guild  
- party  
- raid  
- any channel  

RallyHelper **never** sends messages automatically — *you* stay in control.

---

### **`/rally request`**  
Requests timers from other RallyHelper users in the channel.

Workflow:

- You send `REQ`  
- Other players respond with their timers  
- RallyHelper accepts only verified events  
- Lightweight, safe, and non‑spammy  

---

## 🛠️ **UI & Settings**

### **`/rally lock`**  
Toggles UI locking.

- **Locked** → window cannot be moved  
- **Unlocked** → freely draggable  

---

### **`/rally reset`**  
Resets UI position and size to defaults.  
Useful after resolution changes or if the window ends up off‑screen.

---

### **`/rally debug`**  
Toggles debug output.

Debug mode shows:

- received events  
- sync verification  
- timestamps  
- DMF/ZG detection  
- unconfirmed events  
- internal state  

Intended for developers, testers, or troubleshooting.

---

## 🧪 **Developer / Testing Commands**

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
- **Alt + Drag** → move the minimap button  
- **Middle‑click** → open the Unconfirmed Buffs window  

---

## ❤️ **Philosophy**

RallyHelper stays intentionally minimal:

- no complex menus  
- no configuration windows  
- no hidden features  
