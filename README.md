# 🎬 Varnam Movie Site

A simple **Movie Rating App** built with **React** and **React Router**.  
This project is part of **Chapter 8 – React Router (Training Challenge)**.

---

## 🚀 Features

- Home page showing a list of movies
- Dedicated movie detail pages using dynamic routing
- Client-side routing with **React Router**
- Reusable UI components
- Loading states using Skeleton components
- Smooth navigation without full page reloads

---

## 🛠️ Tech Stack

- React
- React Router DOM
- Tailwind CSS
- JavaScript (ES6+)

---

## 📂 Routes

| Route | Description |
|------|------------|
| `/` | Home page – movie list |
| `/movie/:id` | Movie detail page |

---

## 📁 Project Structure (Simplified)

```
src/
├─ components/
│  ├─ ui/
│  │  └─ Skeleton.jsx
│  ├─ MovieItem.jsx
│  └─ ...
├─ pages/
│  ├─ HomePage.jsx
│  └─ MovieDetailPage.jsx
├─ services/
│  └─ movies-service.js
├─ hooks/
│  └─ useFetch.js
└─ App.jsx
```

---

## 📝 Notes

- React Router is already installed in the boilerplate.
- Use the `useFetch` hook on the detail page to load a single movie via `movies-service.getMovie`.
- Use the `Skeleton` component for loading states to keep the UI consistent.

---

**Updated on:** 2026-01-27 22:01:28