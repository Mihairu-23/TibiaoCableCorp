# Tibiao Cable Corporation – Residential Website

A modern, animated residential plans website for Tibiao Cable Corporation (KCTN), built with HTML5, CSS3, JavaScript, and Bootstrap 5.

---

## 📁 Project Structure

```
kalibocable/
├── index.html          ← Homepage (entry point)
├── css/
│   └── style.css       ← All custom styles, animations, and variables
├── js/
│   └── main.js         ← All JavaScript (particles, validation, scroll effects)
├── images/
│   └── (placeholder)   ← Add your images here (see Images section below)
└── README.md           ← This file
```

---

## 🚀 Running in Visual Studio / Visual Studio Code

### Option A – Visual Studio Code (Recommended)

1. **Open the project folder**
   - Launch VS Code
   - Go to `File → Open Folder…`
   - Select the `kalibocable/` folder

2. **Install Live Server extension** *(one-time setup)*
   - Click the Extensions icon in the sidebar (or press `Ctrl+Shift+X`)
   - Search for **"Live Server"** by Ritwick Dey
   - Click **Install**

3. **Launch the site**
   - Right-click `index.html` in the Explorer panel
   - Select **"Open with Live Server"**
   - The site opens at `http://127.0.0.1:5500`

> **Tip:** Live Server auto-refreshes the browser whenever you save a file.

---

### Option B – Visual Studio 2022 (Full IDE)

1. Open Visual Studio 2022
2. Go to `File → Open → Folder…`
3. Select the `kalibocable/` folder
4. Right-click `index.html` in Solution Explorer
5. Choose **"View in Browser"** (or press `Ctrl+Shift+W`)

---

### Option C – No IDE (Quick Preview)

Simply double-click `index.html` to open it in your default browser.

> **Note:** Particle animations and some CSS features require a modern browser (Chrome 90+, Firefox 90+, Edge 90+).

---

## 🌐 External Dependencies (CDN – requires internet)

The site loads these via CDN – no local installation needed:

| Library | Version | Purpose |
|---|---|---|
| Bootstrap 5 | 5.3.3 | Responsive grid, navbar, dropdowns |
| Bootstrap Icons | 1.11.3 | Icon set |
| Google Fonts | – | Syne (headings) + DM Sans (body) |

---

## 🖼 Images

The `images/` folder is ready for your assets. To add images:

1. Place `.jpg`, `.png`, `.svg`, or `.webp` files in the `images/` folder
2. Reference them in `index.html` using relative paths:

```html
<img src="images/your-image.jpg" alt="Description" />
```

### Recommended Images
- `images/hero-bg.jpg` – Hero section background (1920×1080px)
- `images/logo.png` – Company logo (300×100px)
- `images/plan-starter.png` – KC Starter plan icon
- `images/plan-lite.png` – KC Lite plan icon
- `images/plan-power.png` – KC Power Plus plan icon

---

## ✏️ Customisation Guide

### Change Brand Colors
Edit the CSS variables at the top of `css/style.css`:

```css
:root {
  --clr-primary:  #0047AB;   /* Main blue – change to your brand color */
  --clr-accent:   #F5A623;   /* Gold accent */
  --clr-dark:     #050E24;   /* Dark navy background */
}
```

### Update Contact Info
In `index.html`, find the `<!-- Contact Info -->` section and update the phone numbers and address.

### Add/Remove Plans
Plan cards are inside `<section class="plans-section" id="plans">`. Each card is a `.plan-card` `<div>` inside a Bootstrap column.

### Modify Form Fields
The contact form is in `<section class="contact-section" id="contact">`. Validation rules are in `js/main.js` inside `initContactForm()`.

### Enable Real Form Submission
Replace the `setTimeout` simulation in `js/main.js` (`initContactForm`) with a real `fetch()` call to your backend endpoint or a service like Formspree.

---

## 🎨 Features

- ✅ Responsive (mobile, tablet, desktop)
- ✅ Animated particle hero section
- ✅ Scroll reveal animations
- ✅ 3D card tilt on hover
- ✅ Animated speed counter
- ✅ Floating ring / speed graphic
- ✅ Front-end form validation with inline error messages
- ✅ Smooth scroll navigation
- ✅ Sticky navbar with frosted glass on scroll
- ✅ Parallax background section
- ✅ Back-to-top button
- ✅ Bootstrap 5 dropdowns for Pay Online / Resources menus
- ✅ Accessible (ARIA labels, semantic HTML)

---

## 🔧 Browser Support

| Browser | Minimum Version |
|---|---|
| Google Chrome | 90+ |
| Mozilla Firefox | 90+ |
| Microsoft Edge | 90+ |
| Safari | 14+ |
| Opera | 76+ |

---

## 📄 License

This project was created as a reference/template. All branding, content, and trademarks belong to Tibiao Cable Corporation. For production use, ensure you have proper rights to all content and images.
