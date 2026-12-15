# brianguyen.me

Source for my personal portfolio, live at **[brianguyen.me](https://brianguyen.me)**.

## Features

- Project gallery with detail views
- Light and dark themes
- Optional animated "matrix" background
- A playable [Conway's Game of Life](https://brianguyen.me/game-of-life/), built with p5.js

## Built with

React 18, Vite, Tailwind CSS, React Router and Framer Motion.

## Run locally

Requires Node.js 20.

```bash
git clone https://github.com/briannguyen03/website4.0.git
cd website4.0
npm install
npm run dev
```

The dev server runs at `http://localhost:3000`.

## Project structure

```
src/
  components/   Layout, pages and UI elements
  context/      Theme and background state
  utils/        Project data shown in the gallery
public/         Images, resume and the Game of Life page
```

## Deployment

Pushing to `master` builds the site and deploys it to GitHub Pages with GitHub Actions.
