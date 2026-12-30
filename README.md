# Jaraba Portfolio

Personal portfolio of Cristian Jaraba, frontend developer based in Berlin. A
prerendered Angular application in German, English and Spanish.

**[View the live site](https://tss9.duckdns.org/cristianjaraba/)**

[![Hero section of the portfolio](docs/portfolio_hero.png)](https://tss9.duckdns.org/cristianjaraba/)

## Features

- Language switch between German (default), English and Spanish
- Responsive, mobile first layout
- Project dialog that cycles through the featured projects
- Contact form with validation, a honeypot against bots and delivery through
  Formdall
- No cookies, analytics or third party fonts

## Featured projects

| Project | Stack | Links |
| --- | --- | --- |
| Join | Angular, TypeScript, Supabase | [Live](https://tss9.duckdns.org/cristianjaraba/join) · [Code](https://github.com/cristianjaraba/Join) |
| El Pollo Loco | JavaScript, HTML, CSS | [Live](https://tss9.duckdns.org/cristianjaraba/el_pollo_loco) · [Code](https://github.com/cristianjaraba/El-pollo-loco) |
| Pokédex | JavaScript, HTML, CSS, REST API | [Live](https://tss9.duckdns.org/cristianjaraba/pok%C3%A9dex) · [Code](https://github.com/cristianjaraba/Pokedex) |

## Tech stack

- Angular 22 (standalone components, signals, reactive forms, static
  prerendering)
- TypeScript 6
- SCSS with shared variables and mixins
- ngx-translate for the translations
- Vitest for unit tests

## Getting started

Requires Node.js 22.22.3+, 24.15+ or 26+ and npm 11+.

```bash
git clone https://github.com/cristianjaraba/Portfolio.git
cd Portfolio
npm install
npm start
```

The dev server opens `http://localhost:4200/` and reloads on every change.

## Scripts

| Script | Description |
| --- | --- |
| `npm start` | Start the dev server and open the browser |
| `npm run build` | Production build for a site served from the domain root |
| `npm run build:deploy` | Production build for the `/cristianjaraba/` subpath |
| `npm run watch` | Development build that rebuilds on change |
| `npm test` | Run the unit tests; add `-- --watch=false` for a single run |

## Deployment

```bash
npm run build:deploy
```

Upload the contents of `dist/jaraba-portfolio/browser/` to the
`/cristianjaraba/` directory of the server. No Node.js process is needed, as
the output is static.

The bundled `.htaccess` hands unknown paths to `index.html` on Apache. To
deploy under another path, change both the `--base-href` in `package.json` and
the `RewriteBase` in `public/.htaccess`.

## Project structure

```
public/
  i18n/            Translations (de, en, es)
  .htaccess        Rewrite rules for the deployed site
src/
  app/
    core/          Interfaces and services shared across features
    features/      Sections of the portfolio (hero, about me, skills, ...)
    layout/        Header and footer
    pages/         Routed pages: home (/) and legal notice (/imprint)
    shared/        Reusable presentational components
  assets/          Icons and images
  styles/          Global stylesheet, variables, mixins and fonts
```

To add a project, extend the list in
`src/app/core/services/project-service.ts` and add its description to each
file in `public/i18n/`.

## Code conventions

- No source file exceeds 300 lines; larger stylesheets are split into
  partials, as in `hero.scss` and `_hero-base.scss`.
- TypeScript is documented with JSDoc in English. Templates and stylesheets
  carry no comments; names and structure carry the intent instead.
- Stylesheets follow BEM style class names and are mobile first, with the
  media queries grouped at the end of the file.
- Design tokens are defined in `src/styles/_variables.scss` and reusable
  blocks in `src/styles/_mixins.scss`.

## Contact

[GitHub](https://github.com/cristianjaraba) ·
[Contact form](https://tss9.duckdns.org/cristianjaraba/#contact)
