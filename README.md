# Personal Portfolio — React

A React-based portfolio application for presenting personal projects, gallery entries, and contact information.

## Built with

- **React 18** and Create React App
- **React Router** for page navigation
- **Bootstrap 5** and Sass for styling
- **Swiper** for project image galleries
- **AOS** for scroll animations
- **GLightbox** for image previews
- **React Icons** for interface icons

## Pages and features

- **Home:** introductory hero section and selected gallery items.
- **Gallery:** project detail pages driven by data in `src/data/Gallery.json`.
- **About:** profile, skills, and background content.
- **Contact:** contact page and related UI.
- **Shared components:** navigation, footer, preloader, and scroll-to-top controls.

## Getting started

### Requirements

- Node.js (LTS recommended)
- npm

### Install dependencies

```bash
npm ci
```

### Run locally

```bash
npm start
```

The development server runs at [http://localhost:3000](http://localhost:3000).

### Build for production

```bash
npm run build
```

### Run tests

```bash
npm test -- --watchAll=false
```

## Project structure

```text
src/
├── components/   # Shared navigation and layout components
├── data/         # Gallery content
├── pages/        # Home, About, Gallery, and Contact pages
├── App.js
└── index.js
public/
└── gallery/      # Public gallery images
```

## Content configuration

Gallery entries are currently maintained in `src/data/Gallery.json`. Update the project title, subtitle, description, category, client, date, project URL, and image paths there.

## Maintenance notes

This is an earlier portfolio implementation. Review the sample copy and gallery records in `src/pages/About.jsx` and `src/data/Gallery.json` before presenting the site as a current professional portfolio. Replace demo contact details and placeholder project text with verified information.

---

Maintained by [SiroSanjaya](https://github.com/SiroSanjaya).
