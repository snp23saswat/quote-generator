# Quote Generator

A simple React + Vite app that displays random quotes.

## Tech Stack

- **Frontend:** React 18
- **Build tool:** Vite
- **Linting:** ESLint

## Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended) and npm

### Installation

```bash
git clone https://github.com/snp23saswat/quote-generator.git
cd quote-generator
npm install
npm run dev
```

### Other scripts

```bash
npm run build     # production build
npm run preview   # preview the production build locally
npm run lint      # run ESLint
```

## ⚠️ Heads-up

`index.html` references `/src/main.jsx` as the app's entry point, but the `src/` folder doesn't appear to be pushed to this repository — only `package.json`, `index.html`, and config files are present. It's likely `src/` is being ignored by `.gitignore` (a common accidental default from some Vite templates/boilerplates) or just wasn't committed. Worth checking `git status` locally and re-pushing the source folder so the app actually builds/runs from a fresh clone.

## Notes

> Add a short description of what the quote generator actually does (e.g. quote source/API, categories, "new quote" button, share/copy feature) once you're back in the code.
