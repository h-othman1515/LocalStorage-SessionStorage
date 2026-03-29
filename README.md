# 🗄️ JavaScript — Local Storage & Session Storage

> Storing and retrieving browser data using `localStorage`, `sessionStorage`, and JSON methods.

---

## 🎯 Learning Objectives

| # | Objective |
|---|-----------|
| 1 | Understand the difference between `localStorage` and `sessionStorage` |
| 2 | Store and retrieve data using JavaScript |
| 3 | Convert data using `JSON.stringify()` and `JSON.parse()` |
| 4 | Apply storage in real-world scenarios (login, preferences, search) |

---

## 📦 Storage Types

| Feature | `localStorage` | `sessionStorage` |
|---|---|---|
| Persistence | ♾️ Permanent | ⏳ Temporary |
| Survives Refresh | ✅ Yes | ✅ Yes |
| Survives Tab Close | ✅ Yes | ❌ No |
| Use Case | Save user data | Temporary session data |

> ⚠️ **Both types store strings only** — always use `JSON.stringify()` to save objects and `JSON.parse()` to read them back.

---

## 🔧 Basic Methods

```js
// Store
localStorage.setItem("name", "Ahmad");

// Get
const name = localStorage.getItem("name");

// Remove one
localStorage.removeItem("name");

// Clear all
localStorage.clear();
```

---

## 🧩 Storing Objects

```js
const user = { name: "Ahmad", age: 25 };

// Save
localStorage.setItem("user", JSON.stringify(user));

// Read
const parsedUser = JSON.parse(localStorage.getItem("user"));
console.log(parsedUser.name); // "Ahmad"
```

> 💡 Forgetting `JSON.parse()` returns a raw string, not an object.

---

## ✅ Tasks

### 🟢 Task 1 — Save Simple Data [`tasks1_2.html`]

- Input field + "Save" button
- Saves value to `localStorage`
- Displays stored value on the page

### 🟡 Task 2 — Store an Object [`tasks1_2.html`]

- Form with **username** and **email** fields
- Stores data as a JSON object in `localStorage`
- Persists and displays after page refresh

### 🔴 Final Task — Search System with Storage [`task3.html`]

- Array of users saved in `localStorage`
- Live search filters results as user types
- Delete individual users from results
- Last search query is **saved and restored** on reload
- Clear button resets search and removes saved query

---

## 🛡️ Security Note

> ❌ Never store passwords or sensitive data in `localStorage` — it is accessible via JavaScript and not encrypted.

---

## 🗂️ Files

| File | Description |
|---|---|
| `tasks1_2.html` | Task 1 (simple input) + Task 2 (object form) |
| `task3.html` | Final task — search system with localStorage |
