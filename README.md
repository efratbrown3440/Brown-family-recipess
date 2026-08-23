# 🍳 Brown Family Recipes

A dynamic, interactive, and modern web application designed for managing, storing, and sharing family recipes. Built with a strong focus on user experience (UX), a themeable user interface, background music integration, and voice-assisted recipe reading (Text-to-Speech).

This project was developed leveraging AI-assisted workflows to accelerate development while maintaining complete control over software architecture, code quality, and feature design.

---

## 📖 Table of Contents
- [Key Features](#-key-features)
- [Tech Stack & Tools](#-tech-stack--tools)
- [System Architecture](#-system-architecture)
- [Advanced Technical Concepts](#-advanced-technical-concepts)
- [Installation & Setup](#-installation--setup)
- [Future Roadmap](#-future-roadmap)

---

## ✨ Key Features

### 🔍 Recipe Management & Filtering
* **Categorized Browsing:** Seamless navigation across categories including Meat, Dairy, Pareve, Soups, Cakes, and Desserts.
* **Real-time Search:** Instant client-side filtering by recipe title or ingredients.
* **Interactive Recipe Cards:** Engaging hover and click interactions for detailed recipe views.

### 🛠️ Full Content Management (CRUD)
* **Add Recipes:** Form interface supporting local image uploads processed directly in the browser via `FileReader API`.
* **Edit & Delete:** Full editing capabilities for existing recipes or permanent deletion.
* **Local Persistence:** Data persistence stored securely in `localStorage` to preserve user recipes across browser sessions.

### 🔊 Multimedia & Interactive UX
* **Voice Assistant (Text-to-Speech):** Hands-free cooking assistant reading out ingredients and preparation steps using `Web Speech API`.
* **Background Music Player:** Ambient audio playback per recipe with play/mute controls.
* **Instant Social Sharing:** One-click WhatsApp sharing integration for recipes.
* **Engaging Community Features:** Interactive "Like" system and family comments section on every recipe card.

### ⚙️ Customization & Control
* **Theme Switcher (Dark / Light Mode):** Dynamic theme switching built with pure `CSS Variables`.
* **Featured "Recipe of the Week":** Dedicated showcase banner protected with password controls.

---

## 🛠️ Tech Stack & Tools

* **Frontend Core:** HTML5, CSS3, JavaScript (ES6+ Vanilla).
* **Styling & Layout:** CSS Grid, Flexbox, CSS Custom Properties (Variables), Google Fonts (Assistant, Amatic SC).
* **Web APIs Utilized:**
  * `localStorage` – Client-side data persistence and state management.
  * `Web Speech API` (`SpeechSynthesis`) – Voice narration for accessibility and convenience.
  * `FileReader API` – Asynchronous local file handling and Base64 conversion.
  * `HTML5 Audio API` – Background music audio streaming.
* **Development Methodology:** AI-assisted development for rapid prototyping, DOM performance optimization, and code refactoring.

---

## 📐 System Architecture

The project follows a lightweight **Single Page Application (SPA)** architecture, running entirely client-side without full page reloads:

```text
├── index.html               # Semantic HTML markup, screen views, and modals
├── Styles (Embedded CSS)    # Responsive design rules, themes, and CSS variables
└── Scripts (Embedded JS)    # Core business logic, state management, CRUD, and Web APIs
