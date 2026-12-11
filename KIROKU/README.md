# 📚 Kiroku (記録) - The Quiet Archive

Welcome to **Kiroku** (Japanese for "record" or "archive"). This is a curated catalog website for anime, manga, manhwa, and manhua, built around one clear idea: **one quiet archive for every story worth reading and watching.**

Instead of mixing everything into a noisy social feed, Kiroku brings all four mediums together in one calm, organized space. 

---

## Project Purpose
Usually, exploring anime alongside manga and webcomics means jumping between several cluttered platforms. Kiroku is designed specifically for **beginners**—people who want a new story to try but feel overwhelmed by giant databases and endless trending lists.

- **26 curated titles** across 4 mediums.
- **6 clean pages** designed to be beginner-friendly.

---
## Key Features
*   **Interactive Title Finder:** A custom JavaScript tool where visitors select their preferred medium, genre, and tone. The site then loops through all 26 titles and displays the top 3 matches.
*   **Smart Fallback Logic:** If there is no exact match, the Finder relaxes the filters to show "close picks" so the user never hits a dead end.
*   **Surprise Pick:** Uses `Math.random()` to give indecisive beginners a fun, one-click random recommendation.
*   **Responsive Design:** The layout scales smoothly from 4 columns on desktop, to 2 on tablets, and 1 on mobile, complete with a working mobile menu toggle.
*   **Six Dedicated Pages:** Home, Explore, Guide, Contact, Details, and Finder.

---

## Tech Stack
*   **HTML5:** Semantic tags (`<header>`, `<nav>`, `<main>`, `<footer>`) for clean, accessible structure.
*   **CSS3:** Global color variables, Flexbox, CSS Grid, and Media Queries.
*   **JavaScript (Vanilla):** Arrays, objects, event listeners, and DOM manipulation (`renderFinderCards()`) to power the Finder and Surprise Pick.
*   **Hosting:** GitHub Pages (Static Front-End).

