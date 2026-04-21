# VibeFlix — Project Spec

## Overview
VibeFlix is a single-page movie discovery app targeting casual movie fans who want a fast, visually rich way to explore what's currently in cinemas and what's trending. No login, no install — just open and browse.

## Goals
- Give users an IMDb-lite experience with zero friction
- Make movie discovery feel cinematic through dark UI and smooth animations
- Keep the codebase simple enough for any developer to pick up instantly

## Target User
Casual movie fans who want to quickly browse what's playing, popular, or upcoming without signing up for anything.

## Core Features
- Four discovery modes: Now Playing, Popular, Top Rated, Upcoming
- Real-time search with debounced input
- Genre filtering via sidebar pills
- Collapsible sidebar with icon-only rail mode on desktop
- Slide-in mobile sidebar with hamburger toggle
- Staggered fade-in card animations
- CSS loading spinner on every fetch
- Poster fallback for missing images

## Tech Stack
- HTML5 / CSS3
- Tailwind CSS via CDN
- Vanilla JavaScript (async/await, no frameworks)
- TMDb API v3

## Constraints
- Ships as a single `index.html` file
- No backend, no build tools, no npm
- Only external dependency is Tailwind CDN
- Requires a free TMDb API key

## Out of Scope (v1)
- User accounts and authentication
- Watchlists or favourites
- Movie detail / info pages
- Pagination or infinite scroll
- Trailers or video playback
- Ratings or reviews

## Potential v2 Features
- Movie detail modal with overview, cast, and trailer
- Infinite scroll or load more pagination
- Local storage watchlist
- Dark/light theme toggle
- Similar movies recommendations