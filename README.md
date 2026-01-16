# Chrome-Extension-Day-1

# Day 1 – Chrome Extension Foundation (Complete Guide)

This repository contains the **complete Day 1 learning guide for Chrome Extension development**.
You can **directly copy this content into your repository's `README.md`** without any changes.

---

## 🎯 Day 1 Goal

By the end of Day 1, you will be able to:

* Understand what a Chrome Extension is
* Understand the basic architecture of a Chrome Extension
* Learn Manifest V3 fundamentals
* Build and run a basic Chrome Extension

👉 **Day 1 focuses only on the foundation. No React or backend yet.**

---

## 🧠 What is a Chrome Extension?

A Chrome Extension is a small web application that:

* Runs inside the Chrome browser
* Is built using HTML, CSS, and JavaScript
* Has extra browser-level capabilities (tabs, storage, page access)

Chrome Extensions are different from normal websites because they can interact directly with the browser.

---

## 🧩 Chrome Extension Architecture (Basics)

A Chrome Extension mainly works in three areas:

### 1️⃣ Popup

* The UI that opens when clicking the extension icon
* Used for buttons, forms, and quick actions
* **This is what we build on Day 1**

### 2️⃣ Content Script

* Runs inside a website
* Can read and modify the page DOM
* Example: extracting data from a webpage

### 3️⃣ Background (Service Worker)

* Runs silently in the background
* Handles events like tab changes or messages

👉 Day 1 focuses on Popup + Manifest only

---

## 📜 Manifest.json (Most Important File)

`manifest.json` is the entry point of a Chrome Extension.
Chrome reads this file to understand:

* Extension name
* Version
* Popup entry file
* Required permissions

Without this file, an extension cannot run.

### Example: manifest.json

```json
{
  "manifest_version": 3,
  "name": "Day 1 Chrome Extension",
  "version": "1.0",
  "description": "My first Chrome extension - Day 1 learning project",
  "action": {
    "default_popup": "index.html"
  }
}
```

### Field Explanation

* `manifest_version: 3` → Latest Chrome standard
* `name` → Extension name
* `version` → Extension version
* `action.default_popup` → Popup HTML file

---

## 📁 Project Structure

```
day1-chrome-extension/
│── manifest.json
│── index.html
│── script.js
│── README.md
```

---

## 🧱 Popup UI (index.html)

The popup is simply a small HTML page.

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8" />
    <title>Day 1 Extension</title>
  </head>
  <body>
    <h3>My First Chrome Extension</h3>
    <button id="btn">Click Me</button>

    <script src="script.js"></script>
  </body>
</html>
```

### Explanation

* Popup behaves like a mini web page
* Uses standard HTML and JavaScript
* Script is placed at the bottom for safe execution

---

## ⚙️ Popup Logic (script.js)

```js
document.getElementById("btn").addEventListener("click", () => {
  alert("Extension is working!");
});
```

### Explanation

* Standard DOM manipulation
* Button click triggers an alert
* Runs in the popup environment

---

## 🧪 Load the Extension in Chrome

1. Open Chrome and go to:

```
chrome://extensions
```

2. Enable **Developer mode**
3. Click **Load unpacked**
4. Select the project folder

👉 Extension icon will appear in the toolbar
👉 Clicking it opens the popup
👉 Clicking the button shows an alert

🎉 Extension is working successfully

---

## ✅ Day 1 Completion Checklist

Day 1 is complete when:

* [x] Extension loads without errors
* [x] Popup opens correctly
* [x] Button click shows an alert
* [x] Manifest V3 concept is clear

---

## ❌ What Is NOT Covered on Day 1

* React integration
* Content scripts
* Backend or APIs
* Authentication (JWT)

👉 These topics will be covered in upcoming days

---

## 🚀 Day 2 Preview

On Day 2, we will learn:

* What Content Scripts are
* How to access a website’s DOM
* How to read and manipulate page content

---

## 🏁 Status

**Day 1 – Completed ✅**

This repository represents the foundation of Chrome Extension development.
