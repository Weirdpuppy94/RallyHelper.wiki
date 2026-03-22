# 🗺️ **RallyHelper Roadmap (2026)**

## ✔️ **Completed**
- Reliable detection of Ony/Nef/ZG/Rend/DMF NPC yells  
- Multi‑user confirmation system for safe event verification  
- Unconfirmed event tracking  
- Minimap button with drag & resize options  
- Clean and lightweight UI for quick timer overview  
- Defensive code to survive broken Lua environments (SuperAPI, LazyPig, etc.)  
- Zero chat spam — only essential sync messages  
- **New in 1.2:** Request‑based timer synchronization (REQ / TIMER_*)  
- **New in 1.2:** 5‑player verification for sync events  

---

## 🔧 **In Progress**

### **1. Improved UI layout**
- Cleaner grouping of timers  
- Optional compact mode  
- Better color coding (ready / cooldown / unconfirmed)  
- More consistent spacing and alignment  

### **2. More robust event parsing**
- Additional safety checks for edge‑case yell variations  
- Better handling of Turtle‑specific NPC text  
- More resilient parsing in addon‑damaged environments  

### **3. Internal performance improvements**
- Reduced table churn in verification logic  
- Faster event processing  
- Even safer string handling and sanitization  

---

## 📌 **Planned**

### **1. Optional sound or screen ping for confirmed events**  
*(Off by default — RallyHelper stays lightweight.)*

### **2. Export / Share options**
- Share all timers in a single message  
- Optional guild‑only share mode  
- Cleaner formatting for chat output  

### **3. DMF improvements**
- Better zone detection  
- Optional reminder when DMF is active  
- More reliable detection of DMF NPCs  

### **4. Localization support**
- EN / DE / ES / FR community translations  
- Optional automatic language detection  

---

## 💡 **Ideas Under Consideration**  
*(Not guaranteed — depends on community interest.)*

- Small “history” panel showing the last 5 confirmed events  
- Optional integration hooks for other buff‑tracking addons  
- API endpoints for addon authors (e.g., `RallyHelper_GetTimers()`)  
- Optional “trusted guild mode” with lower verification thresholds  

---

## ❌ **Not Planned**

To keep RallyHelper clean and simple:

- No worldbuff warnings like “Go to Stormwind now”  
- No buff planning or rotation tools  
- No map markers or routes  
- No heavy UI frameworks or configuration windows  
- No server‑time manipulation or hidden logic  

RallyHelper remains a **lightweight, transparent tracker**, not a worldbuff guide.
