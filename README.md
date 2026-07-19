#  قُرَّاءْ (Qurra') — Reading Community Website

A responsive, right-to-left (RTL) Arabic website for **قُرَّاءْ (Qurra')**, a cultural initiative dedicated to promoting a culture of reading and enriching knowledge across the Arab community. The site presents the initiative's mission, articles on the value of reading, a searchable article/blog section, and a contact page for visitors and volunteers.

---

## Table of Contents

- [Overview](#overview)
- [Pages](#pages)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Design Highlights](#design-highlights)
- [Installation & Usage](#installation--usage)
- [Browser Support](#browser-support)
- [Future Improvements](#future-improvements)

---

## Overview

Qurra' ("Readers") is presented as a community initiative that trains volunteers across specialized committees (media, design, marketing, photography, and more) while promoting reading, classical Arabic language practice, and cultural development as part of broader social and sustainable development goals. This repository contains the static front-end for the initiative's public website, built with Bootstrap and a fully Arabic, RTL-first layout.

## Pages

| File | Page | Description |
|---|---|---|
| `navbarfooter.html` | Shared Navbar & Footer | Reusable header (navigation, search, "Volunteer with us" CTA) and footer (site links, social icons, copyright) used across the site |
| `1-الرئيسية.html` | **Home** | Landing page introducing Qurra', showcasing featured articles by category and a call to action to volunteer |
| `2-من_نحن.html` | **About Us** | Overview of the initiative — training structure per committee, goals, vision, and success partners |
| `3-نتائج_البحث.html` | **Search Results (List)** | Article listing page filtered by category/keyword, with a category sidebar (literature, philosophy, language, music, art) |
| `4-نتائج_البحث.html` | **Article Detail** | Full article view ("Benefits of Daily Reading") with author byline, reading time, article body, and a comments section |
| `5-راسلنا.html` | **Contact Us** | Contact form (name, email, subject, message) for visitor inquiries |

> Note: pages 3 and 4 share a similar filename pattern ("نتائج البحث" / *Search Results*) — page 3 is the search/listing results view, while page 4 is the full article detail page reached from a listing.

## Tech Stack

- **HTML5** — semantic markup, RTL (`dir="rtl"`) throughout
- **Bootstrap 5** (`bootstrap.min.css`, `bootstrap.bundle.min.js`) — responsive grid, navbar, forms, and components
- **Bootstrap Icons** (via CDN) — social and UI iconography
- **Google Fonts — Cairo** — Arabic-optimized typeface used site-wide
- **Custom CSS** — inline `<style>` blocks and a shared `style.css` for page-specific and responsive tweaks

## Project Structure

```
├── navbarfooter.html         # Shared navbar + footer markup (reference/partial)
├── 1-الرئيسية.html            # Home page
├── 2-من_نحن.html              # About Us page
├── 3-نتائج_البحث.html         # Search results (article listing)
├── 4-نتائج_البحث.html         # Article detail page
├── 5-راسلنا.html              # Contact Us page
├── style.css                 # Shared custom styles (referenced, not included)
├── bootstrap.min.css         # Bootstrap framework styles (referenced, not included)
├── bootstrap.bundle.min.js   # Bootstrap framework scripts (referenced, not included)
└── img/                      # Site images and logo assets (referenced, not included)
```

> Each HTML page currently repeats the navbar and footer markup inline. `navbarfooter.html` captures this shared structure and can be used as a reference to extract a reusable partial/include if the project is migrated to a templating system or static site generator.

## Design Highlights

- **Fully RTL, Arabic-first UI** — layout, spacing, and text alignment are tailored for right-to-left reading rather than mirrored from an LTR template.
- **Responsive breakpoints** — custom media queries adapt the navbar, search bar, hero section, and typography for both desktop and mobile viewports.
- **Consistent branding** — the Cairo font, a blue-and-yellow accent palette, and a repeated "تطوع معنا" (Volunteer with us) call-to-action reinforce the initiative's identity across every page.
- **Content-focused article layout** — the article detail page includes byline, estimated reading time, section headings, and a comments area to encourage community engagement.

## Installation & Usage

This is a static website with no build step or backend required.

1. Clone or download the repository.
2. Ensure the referenced assets are present alongside the HTML files:
   - `bootstrap.min.css` and `bootstrap.bundle.min.js` (Bootstrap 5)
   - `style.css` (shared custom styles)
   - an `img/` folder containing the logo and any content images
3. Open any page directly in a browser, for example:
   ```
   1-الرئيسية.html
   ```
   or serve the folder locally for a more realistic environment:
   ```bash
   npx serve .
   ```

## Browser Support

Built on Bootstrap 5, the site supports all modern evergreen browsers (Chrome, Firefox, Edge, Safari). RTL rendering and the Cairo web font are verified for both desktop and mobile layouts via the included responsive breakpoints.

## Future Improvements

- Extract the shared navbar/footer into a single reusable partial (via a static site generator, server-side includes, or a JS framework) to avoid duplicating markup across pages.
- Wire up the search bar and search results page to real, dynamic content instead of static placeholder articles.
- Connect the contact form to a backend or form-handling service (e.g., email API) so submissions are actually delivered.
- Add meta tags (Open Graph, description, favicon) for improved SEO and social sharing.
- Introduce a CSS build pipeline (Sass or a bundler) to replace scattered inline `<style>` blocks with a single maintainable stylesheet.
