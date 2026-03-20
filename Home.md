# 🗺️ RallyHelper Roadmap (2026)

## **✔️ Completed**
- Reliable detection of Ony/Nef/ZG/Rend/DMF NPC yells  
- Confirmation system with multi‑user verification  
- Unconfirmed event warnings  
- Minimap button with drag & resize options  
- Clean UI for quick timer overview  
- Defensive code to survive broken Lua environments (SuperAPI, LazyPig, etc.)  
- Lightweight design with zero chat spam  

---

## **🔧 In Progress**
### **1. Improved UI layout**
- Cleaner timer display  
- Optional compact mode  
- Better color coding for ready / cooldown / unconfirmed  

### **2. More robust event parsing**
- Additional safety checks for edge‑case yells  
- Better handling of Turtle‑specific NPC text variations  

### **3. Internal performance improvements**
- Less table churn  
- Faster verification logic  
- Even safer string handling  

---

## **📌 Planned**
### **1. Optional sound or screen ping for confirmed events**
*(Off by default — RallyHelper stays lightweight.)*

### **2. Export/Share options**
- Share all timers in one message  
- Optional guild‑only share mode  

### **3. DMF improvements**
- Better zone detection  
- Optional reminder when DMF is active  

### **4. Localization support**
- EN/DE/ES/FR community translations  

---

## **💡 Ideas under consideration**
*(Not promised — depends on community interest)*

- Small “history” panel for last 5 events  
- Optional integration with other buff‑tracking addons  
- API hooks for other addon authors  

---

## **❌ Not planned**
To keep RallyHelper clean and simple:

- No worldbuff warnings like “Go to Stormwind now”  
- No buff timers or buff planning  
- No map markers or routes  
- No heavy UI frameworks  

RallyHelper stays a **lightweight tracker**, not a worldbuff guide.

