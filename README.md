🎵 Deezer Music Search App

Project Overview

The Deezer Music Search App is a lightweight, single-page application (SPA) built entirely with vanilla HTML, JavaScript, and Tailwind CSS. It allows users to search the Deezer public catalog for tracks and play the 30-second audio previews associated with each result.

This project utilizes the Deezer Simple API via a JSONP request to circumvent Cross-Origin Resource Sharing (CORS) limitations, providing a fully functional client-side music discovery experience.

✨ Features

Responsive Design: Optimized for seamless use on mobile, tablet, and desktop devices using Tailwind CSS.

Track Search: Real-time searching of the Deezer catalog by track name, artist, or album.

Preview Playback: Play 30-second high-quality audio previews using the native HTML5 <audio> element.

Real-time Results: Displays track title, artist name, album name, and cover art for easy identification.

Persistent Player: A floating audio player remains visible at the bottom of the screen, allowing control over the currently playing preview.

💻 Tech Stack

HTML5: Structural foundation.

CSS (Tailwind CSS): Utility-first framework for rapid, responsive, and aesthetic styling.

JavaScript (ES6+): Core logic for API interaction, DOM manipulation, and audio control.

API: Deezer Simple API (used via JSONP for client-side compatibility).

🚀 Setup and Usage

This is a single-file application, making deployment extremely simple.

Save the file: Save the content of index.html as a file named index.html on your local machine.

Open in Browser: Double-click the index.html file to open it in any modern web browser.

Start Searching: Use the search bar to find your favorite tracks!

Note on Deezer API: This application uses the public Deezer API which does not require an API key or user authentication for search and preview features.

🛠 Project Structure (Single File)

The entire application logic is contained within index.html to ensure maximum simplicity and portability:

<head>: Loads the Tailwind CSS CDN and sets up the viewport.

<body>: Contains the main header, search form, results container, and the audio player.

<script>: Contains all necessary JavaScript functions, including the global JSONP callback, search handler, and rendering logic.