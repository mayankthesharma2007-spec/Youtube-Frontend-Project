# YouTube Clone 🎥

A pixel-inspired front-end clone of the YouTube homepage, built from scratch using **HTML5** and **CSS3**. This project recreates YouTube's core layout — header, sidebar, and responsive video grid — with attention to real UI details like hover tooltips and adaptive columns.

## 🚀 Live Demo
[View Live Demo](https://youtube-frontend-project-p7ww.vercel.app)

## 📸 Preview
![YouTube Clone Screenshot](screenshots/preview.png)

## 🛠️ Built With
- **HTML5** — semantic structure
- **CSS3** — Flexbox & CSS Grid for layout
- **Google Fonts** — Roboto

## ✨ Features
- 🔍 **Header** with logo, search bar, voice search, and action icons (upload, apps, notifications, profile)
- 💬 **Hover tooltips** on header icons (Search, Create, YouTube Apps, Notifications)
- 🔔 **Notification badge** with unread count
- 📌 **Fixed sidebar** navigation (Home, Explore, Subscriptions, Originals, YouTube Music, Library) with hover states
- 🎬 **Responsive video grid** with:
  - 2 columns on mobile (< 750px)
  - 3 columns on tablet (751px – 999px)
  - 4 columns on desktop (≥ 1000px)
- ⏱️ Video duration badges overlaid on thumbnails
- 👤 Channel profile pictures, video titles, channel names, and view stats for each video card

## 📁 Project Structure
```
├── index.html
├── Youtube.css
├── Images/
│   ├── Icons/
│   └── Channel Images/
└── screenshots/
    └── preview.png
```

## 🏃 Getting Started

Clone the repo and open the HTML file directly in your browser — no build tools required:

```bash
git clone https://github.com/mayankthesharma2007-spec/youtube-clone.git
cd youtube-clone
```

Then just open `index.html` in your browser, or use a live server extension in VS Code for auto-reload while editing.

## 🎯 What I Learned
- Building a fixed header/sidebar layout that stays anchored while content scrolls
- Using CSS Grid `grid-template-columns` with media queries for a fully responsive card layout
- Creating custom hover tooltips using absolute positioning and opacity transitions
- Structuring reusable UI patterns (video cards) with consistent HTML markup

## 📌 Notes
- This is a static front-end clone built for learning/portfolio purposes and is not affiliated with or endorsed by YouTube/Google.
- Video content, thumbnails, and channel names are placeholders used for layout demonstration only.

---
Built by Mayank Sharma
