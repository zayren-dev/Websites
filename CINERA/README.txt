CINERA - Movie and Music Recommendation Website

FOLDER STRUCTURE
index.html            Home page
explore.html          Explore page (filmmaker reel)
interactive.html      Interactive recommendation page (genre cards)
details.html          Movie details template (open with ?movie=<id>, e.g. details.html?movie=godfather)
topic-specific.html   Topic-specific page (Movie Night Guide)
contact.html          Contact / feedback form (validation only; nothing is sent or stored)
css/style.css         All styles
js/script.js          All JavaScript
images/               Posters, portraits, song covers, logo
README.txt            This file

TECHNOLOGIES
HTML5, CSS3 and vanilla JavaScript only. No frameworks, libraries, templates or website builders.

JAVASCRIPT FEATURES
1. Form validation - contact.html (name, email pattern, subject, message length; error and success messages)
2. Search - header search box on every page (type a movie name, pick a result or press Enter to open its details page; keyboard supported)
3. DOM manipulation - details.html (page filled from data), interactive.html (genre cards), header search (result list built live)
4. Conditional logic - validation rules, "No movie found" message, genre/category rules, fallback movie
5. Live suggestions - search results list updates as you type, closes with Escape or a click outside
6. Interactive cards - explore.html (auto-scrolling 3D reel, card flip), interactive.html (genre cards flip open)
7. Related movies - details.html (other movies from the same genre)
8. Genre links - index.html tiles open the matching card on interactive.html (?genre=crime)

IMAGE CREDITS
See the image credit list in the project report (Appendix D) and the credits on each page.

KNOWN LIMITATIONS
- Contact form validates input only; it does not send or store anything.
- Film information was entered by the group and checked against [SOURCE].
