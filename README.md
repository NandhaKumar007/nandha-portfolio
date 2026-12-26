# Nandha Kumar V — portfolio (Angular)

## Run
    npm install
    npm start          # http://localhost:4200

Needs Node.js 22 or newer (Angular 22).

## Build
    npm run build      # output: dist/nandha-portfolio/browser

## Deploy on Vercel
Import the repository. Framework: Angular. Output directory: dist/nandha-portfolio/browser

## Edit content
- Projects, stats, skills, contact details: `src/app/data.ts`
- A new project needs an entry in `PROJECTS` and one in `CASES` with the same id.
  Add a matching `@case` in `src/app/sections/projects.html` for its picture.
- About, services and experience text: the matching file in `src/app/sections/`
