# Fernando Gamboa — Portfolio

Live site: **https://fgamboa-stars.github.io**

Resume: **[View my resume](https://drive.google.com/file/d/1X9bY0cb_JpOJMmYT6ejLIDZt45osbnoC/view?usp=sharing)**

## Purpose

This is my personal portfolio. It introduces me to employers and shows my work while I look for an entry-level role in tech operations: data center, hardware, or logistics support.

The page has four sections:

- **Intro:** a short professional bio covering 8 years in warehouse operations, logistics, and skilled trades.
- **About:** my current focus as an i.c. stars intern and a list of skills.
- **Projects:** work I've built, starting with [Anime Filler Finder](https://animefiller.vercel.app) ([code](https://github.com/fgamboa-stars/Anime-Filler)).
- **Contact:** email, GitHub, LinkedIn, and resume.

## Setup

You need a web browser and, if you want to edit the page, a text editor such as VS Code. There is nothing to install and no build step.

```bash
git clone https://github.com/fgamboa-stars/fgamboa-stars.github.io.git
cd fgamboa-stars.github.io
```

Open `index.html` in your browser to view the site.

### Files

| File | What it holds |
| --- | --- |
| `index.html` | All page content: text, links, and structure |
| `styles.css` | Layout, colors, and fonts |
| `script.js` | Optional behavior: the current-section highlight and slide counter |
| `images/` | Photos used on the page |

## Usage

### Edit content

1. Open `index.html` and change the text. Comments marked `REPLACE` point to each editable spot.
2. Save the file and refresh the browser to see the change.

### Add a project

Copy a whole `<article class="project-card">` block in the Projects section and change its title, description, and link. CSS numbers the cards automatically, so the new card gets the next number on the timeline.

### Change colors or fonts

Edit the values under `:root` at the top of `styles.css`. Every color on the page comes from those lines.

### Publish

GitHub Pages serves the site from the `main` branch, `/ (root)` folder (set under **Settings → Pages**). Merge or push to `main` and the live site updates within a minute or two. If a change doesn't show up, hard-refresh with Ctrl+Shift+R.

## Decisions

- **Plain HTML, CSS, and JavaScript, no framework.** The site is a single page of mostly text. A framework would add a build step and dependencies without adding anything a visitor would notice, and plain files are easy to read, edit, and host.
- **GitHub Pages for hosting.** It's free, it deploys straight from the repo, and the `username.github.io` repo name gives the site a clean address.
- **Slide-deck layout.** Each section fills the screen like a slide, with fixed top and bottom bars. It keeps each section focused on one thing and reads well in a quick scan. On phones the bottom bar moves to the end of the page so it doesn't take up screen space.
- **JavaScript is optional.** `script.js` only highlights the current section in the navigation and updates the slide counter. With JavaScript turned off, the page is still fully readable and every link works.
- **One outside dependency.** The headline font, Archivo, loads from Google Fonts. If it can't load, headlines fall back to Arial Black. Body text uses Helvetica or Arial, which are already on visitors' devices.
- **Accessibility basics.** The page uses semantic sections, alt text on the headshot, `aria-current` on the active navigation link, and respects the system's reduced-motion setting.
- **Content targets the job search.** The bio, About section, and skills focus on reliability, inventory and logistics experience, and working with data, which match the roles I'm applying for.

## Tech stack

| Layer | Tool |
| --- | --- |
| Content | HTML5 |
| Styling | CSS (custom properties, Grid, Flexbox, scroll snap) |
| Behavior | Vanilla JavaScript (`IntersectionObserver`) |
| Headline font | [Archivo](https://fonts.google.com/specimen/Archivo), expanded, weights 800 and 900 |
| Hosting | GitHub Pages |
