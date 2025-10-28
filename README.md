# 📋 Leads Tracker (Chrome Extension)

A simple and efficient **Chrome Extension** that lets you save and manage website links (leads) directly from your browser.  
Perfect for salespeople, researchers, or anyone who wants to keep track of useful links without the clutter.

---

## 🚀 Features

✅ Save a **typed link** manually  
✅ Save the **current browser tab** with one click  
✅ **Persistent storage** using Chrome’s localStorage  
✅ **Delete all** saved leads with a double-click  
✅ Clean, modern, and Chrome-styled UI  

---


## 🧩 How It Works

1. Click the **extension icon** in Chrome’s toolbar.
2. Add a link manually, or press **“Save Tab”** to store the current tab’s URL.
3. Your leads are saved automatically and persist across sessions.
4. Double-click **“Delete All”** to clear your list.

---

## 📁 Project Structure

```
leads-tracker/
│
├── index.html          # Popup UI
├── index.js            # Main JavaScript logic
├── index.css           # Stylesheet (Chrome-styled)
├── icon.png            # Extension icon
├── manifest.json       # Chrome extension configuration
└── README.md           # This file
```

---

## ⚙️ Installation (Developer Mode)

1. Download or clone this repository:
   ```bash
   git clone https://github.com/<your-username>/leads-tracker.git
   ```
2. Open **Chrome** and go to `chrome://extensions/`
3. Turn on **Developer mode** (top right)
4. Click **Load unpacked**
5. Select the folder containing this project
6. You’ll now see the **Leads Tracker** icon in your Chrome toolbar 🎉

---

## 🧠 Technologies Used

- HTML5  
- CSS3 (Chrome Material-inspired design)  
- JavaScript (ES6)  
- Chrome Extensions API (`chrome.tabs`)  
- localStorage

---

## 🔐 Permissions

This extension requests minimal permissions:

```json
"permissions": ["tabs"]
```

Used only to capture the active tab’s URL when saving leads.

---

## 🧰 Future Improvements

- 🔍 Search & filter saved leads  
- ☁️ Sync leads across devices (using Chrome Sync API)  
- 🌓 Dark mode  
- 📤 Export links to CSV  

---


## 💬 Author

**Abdelilah**  

---

> Simple, elegant, and practical — keep your leads organized right inside Chrome.

