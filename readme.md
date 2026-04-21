# 🎬 VibeFlix

A cinematic movie discovery app built with vanilla HTML, Tailwind CSS, and the TMDb API.

## Features

- Browse Now Playing, Popular, Top Rated, and Upcoming movies
- Search movies in real-time with debounced input
- Filter by genre via the sidebar
- Collapsible sidebar with icon-only rail mode
- Mobile-responsive with slide-in sidebar and hamburger menu
- Smooth fade-in card animations with staggered delays
- CSS loading spinner on every fetch
- Violet neon glow hover effects on cards
- Poster fallback for missing images

## Setup

1. Clone or download the project
2. Get a free API key from [themoviedb.org](https://www.themoviedb.org/settings/api)
3. Open `index.html` and replace `YOUR_API_KEY` at the top of the `<script>` block:
```js
   const API_KEY = 'your_actual_key_here';
```
4. Open `index.html` in any browser — no build step needed

## Tech Stack

- HTML5 / CSS3
- Tailwind CSS (CDN)
- Vanilla JavaScript (async/await)
- TMDb API v3

## Project Structure

## API Endpoints Used

| Section | Endpoint |
|---|---|
| Now Playing | `/movie/now_playing` |
| Popular | `/movie/popular` |
| Top Rated | `/movie/top_rated` |
| Upcoming | `/movie/upcoming` |
| Search | `/search/movie` |
| Genre Filter | `/discover/movie` |

## License

MIT