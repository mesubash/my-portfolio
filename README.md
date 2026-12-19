<p align="center">
  <a href="https://my-portfolio-pearl-phi-20.vercel.app">
    <img src=".github/readme/home.webp" width="100%" alt="Dark home page with a large name over a glowing 3D network">
  </a>
</p>

<h1 align="center">my-portfolio</h1>

<p align="center">
  A dark developer portfolio with a 3D hero, live GitHub activity and a terminal you can type in.
</p>

<p align="center">
  <a href="https://my-portfolio-pearl-phi-20.vercel.app"><b>Live demo</b></a> ·
  <a href="https://github.com/mesubash/my-portfolio/generate"><b>Use this template</b></a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React_18-6366f1?style=flat-square&logo=react&logoColor=white" alt="React 18">
  <img src="https://img.shields.io/badge/Vite_6-6366f1?style=flat-square&logo=vite&logoColor=white" alt="Vite 6">
  <img src="https://img.shields.io/badge/Three.js-6366f1?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js">
  <img src="https://img.shields.io/badge/Tailwind_CSS_3-6366f1?style=flat-square&logo=tailwindcss&logoColor=white" alt="Tailwind CSS 3">
  <img src="https://img.shields.io/badge/license-MIT-6366f1?style=flat-square" alt="MIT license">
</p>

## What you get

- **3D hero.** Built with React Three Fiber and loaded only when needed.
- **Live GitHub activity.** Contributions, languages and recent repos, fetched in the browser.
- **A small terminal in the footer.** Type `help` to start.
- **Writings.** Posts in Markdown, with code highlighting.
- **Contact form.** Sends through Formspree. With no form ID, it opens the visitor's email app.

| GitHub activity | Writings |
|:---:|:---:|
| <img src=".github/readme/activity.webp" alt="GitHub stats, languages and recently updated repos"> | <img src=".github/readme/writings.webp" alt="Recent writings shown as cards"> |

## Quick start

Needs Node.js 18 or newer.

```sh
npm install
npm run dev       # http://localhost:5173
```

## Make it yours

The demo uses my details. Replace them before you publish:

| Change | Where |
|---|---|
| Email, social links, experience, education | `src/data/social.js` |
| Projects | `src/data/projects.js` |
| Skills | `src/data/techStack.js` |
| Name and intro | `src/components/sections/Hero.jsx`, `src/components/sections/About.jsx` |
| GitHub username | `src/components/ui/GitActivity.jsx`, `src/components/sections/Projects.jsx` |
| Logo and footer links | `src/components/layout/Navbar.jsx`, `src/components/layout/Footer.jsx` |
| Terminal answers | `src/components/layout/Terminal.jsx` |
| Posts and their page titles | `content/writings/*.md`, `src/components/writings/` |
| Search and social metadata | `index.html`, `public/assets/og-image.svg` and `.png` |
| Resume | `public/assets/resume.pdf` (a placeholder) |
| Domain | Delete `CNAME` or put your own domain in it, and update `homepage` in `package.json` |

## Settings

Both are optional. Copy `.env.example` to `.env`:

| Variable | What it does |
|---|---|
| `VITE_FORMSPREE_FORM_ID` | Sends the contact form through Formspree |
| `VITE_ABSTRACT_API_KEY` | Checks that an email address can receive mail |

Both end up in the browser bundle, so treat them as public.

## Deploy

Run `npm run build` and host the `dist/` folder. `vercel.json` already has the settings for Vercel.

## License

[MIT](LICENSE) for the code. Please swap out my name, bio and writings.

More templates: [devfolio-astro](https://github.com/mesubash/devfolio-astro) (clean, type-led) · [notebook-dev-folio](https://github.com/mesubash/notebook-dev-folio) (handwritten)
