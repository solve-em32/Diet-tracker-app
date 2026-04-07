# 🥗 Lock-in Diet Tracker

A minimal, distraction-free **diet tracking web app** designed for focused “lock-in” periods.
Tracks daily calorie intake, meal-wise breakdown, and progress toward a fixed goal — all stored locally in your browser.

---

## 📌 Overview

This app helps you stay consistent with your diet during a defined period:

**Tracking Window:** Apr 7 → May 15, 2026
**Core Idea:** Log meals daily → Track calories → Stay within your goal

No accounts. No backend. No distractions.

---

## ✨ Features

### 1. Daily Tracking

* Navigate between dates within the lock-in period
* See:

  * Total calories consumed
  * Remaining calories
  * Status (On track / Over goal / etc.)

### 2. Meal-wise Logging

* 4 predefined meals:

  * Breakfast ☀️
  * Lunch 🌤️
  * Snack ⚡
  * Dinner 🌙
* Add unlimited food items per meal
* Real-time calorie calculation

### 3. Goal Management

* Set your daily calorie goal (default: 1800 kcal)
* Automatically updates progress and status

### 4. Progress Visualization

* Progress bar for daily goal completion
* 7-day calorie history chart (Chart.js)

### 5. Week Strip Navigation

* Scrollable day pills
* Shows:

  * Logged days
  * Daily calorie totals

### 6. Local Storage

* Data persists in browser using `localStorage`
* No internet required after initial load

### 7. Export Feature

* Export all data as CSV:

  ```
  Date, Meal, Food, Calories
  ```

---

## 🧠 How It Works

### Data Structure

Stored in `localStorage`:

* `diet_tracker_v2` → daily logs
* `diet_goal` → calorie goal

Example:

```json
{
  "2026-04-07": {
    "breakfast": [{ "name": "Oats", "kcal": 250 }],
    "lunch": [{ "name": "Rice", "kcal": 400 }]
  }
}
```

---

## 🚀 Getting Started

1. Download or copy the HTML file
2. Open it in any browser (Chrome recommended)
3. Start logging meals

No installation required.

---

## 🎯 Status Logic

| Condition | Status       |
| --------- | ------------ |
| 0 kcal    | Not started  |
| <50% goal | Just started |
| 50–90%    | On track     |
| 90–110%   | Goal reached |
| >110%     | Over goal    |

---

## 🛠 Tech Stack

* HTML, CSS, Vanilla JavaScript
* Chart.js (for visualization)
* LocalStorage (for persistence)

---

## 📂 File Structure

Single file app:

```
index.html
```

---

## ⚠️ Limitations

* No cloud sync (data is device-specific)
* No authentication/login
* No macro tracking (only calories)
* Fixed date range (Apr 7 – May 15)

---

## 🔒 Philosophy

Built for:

* Focus
* Discipline
* Simplicity

No notifications. No noise. Just tracking.

---

## 📌 Future Improvements

* Macro tracking (Protein, Carbs, Fats)
* Mobile app version
* Cloud backup (optional)
* Dark/Light theme toggle
* Custom date range
* AI-based calorie suggestions

---

## 🧾 License

Free to use and modify.
