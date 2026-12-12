# Alma Pilates — Corporate Landing Page

> High-end corporate landing page for a boutique Pilates studio in Medellín, Colombia. Fully responsive single-page site with smooth scroll navigation, animated carousels, scroll-triggered animations, and performance optimizations for fast load times.

[![Live Demo](https://img.shields.io/badge/Live_Demo-alma--pilates--live.vercel.app-f59e0b?style=for-the-badge)](https://alma-pilates-live.vercel.app)

** Private codebase — developed under client confidentiality agreement.**
---

## Project Overview

Alma Pilates is a boutique studio offering Hot Pilates and Mat Pilates classes in Medellín. The landing page was built to attract and convert new clients, presenting the studio's class types, membership plans, schedules, and booking flow in a clean, elegant layout aligned with the brand's aesthetic.

The project focused on delivering a pixel-perfect translation of the client's design, with a strong emphasis on mobile-first responsiveness and frontend performance.

---

## Key Features

- **Smooth scroll navigation** — Navbar links scroll to their target sections with offset correction for the fixed header, including mobile offcanvas menu behavior
- **Hero carousel** — Full-screen banner slider with Swiper.js, autoplay and pagination
- **Plans carousel** — Responsive Swiper carousel showing membership plans (1, 4, 8, 12, 16 classes and unlimited), adapting from 2 to 4 slides depending on viewport, with auto-reset on reach end
- **Testimonials carousel** — Looping testimonial slider with prev/next navigation and pagination
- **Scroll animations** — AOS (Animate On Scroll) library for fade-in entrance animations on each section
- **Parallax effect** — Jarallax-powered parallax backgrounds on key sections
- **Preloader** — Animated loading screen that fades out on page ready
- **Mobile offcanvas menu** — Bootstrap offcanvas navigation with smooth scroll to section and auto-close on link click
- **App store links** — Direct links to App Store and Google Play for the studio's booking app
- **Custom web fonts** — Andrea Bilarosa and Landour typefaces preloaded for zero FOUT
- **SEO** — Full meta tags, Open Graph, Twitter Card, and PWA manifest

---

## Tech Stack

### Frontend
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Bootstrap](https://img.shields.io/badge/Bootstrap_5-7952B3?style=flat&logo=bootstrap&logoColor=white)

### Key Libraries
| Library | Purpose |
|---|---|
| `Bootstrap 5` | Responsive grid, navbar, offcanvas, utility classes |
| `Swiper.js` | Hero, plans, testimonials, and collection carousels |
| `AOS` | Scroll-triggered fade-in animations per section |
| `Jarallax` | Parallax background effects |
| `jQuery` | DOM manipulation and plugin initialization |
| `Bootstrap Icons` | UI iconography |

### Performance Optimizations
- **CSS purging** — Unused CSS removed from `main.css` to reduce stylesheet size
- **Non-critical CSS deferred** — Swiper, Bootstrap Icons, and AOS stylesheets loaded with `media="print"` + `onload` swap pattern to avoid render-blocking
- **Custom fonts preloaded** — `<link rel="preload">` for `.ttf` and `.otf` fonts to prevent layout shift
- **Hero image preloaded** — Logo preloaded as critical resource
- **All images in `.webp` format** — Reduced file size vs. JPEG/PNG across all assets
- **Lazy loading** on non-critical images
- **Minified HTML** — Production `index.min.html` generated for deployment

---

## Project Structure

```
/
├── index.html              # Main page (all sections single-file)
├── index.min.html          # Minified production version
├── css/
│   └── dist/
│       ├── main.css        # Main stylesheet (purged)
│       ├── bootstrap-icons.min.css
│       ├── swiper-bundle.min.css
│       └── aos.css
├── js/
│   ├── script.js           # Custom JS — carousels, scroll, offcanvas, parallax
│   ├── bootstrap.bundle.min.js
│   ├── swiper-bundle.min.js (via plugins.js)
│   ├── aos.js
│   └── modernizr.js
├── fonts/                  # Custom typefaces (Andrea Bilarosa, Landour)
└── images/                 # All assets in .webp format
```

---

## Page Sections

| Section | Description |
|---|---|
| Hero | Full-screen banner carousel with CTA |
| Plans | Membership pricing cards (1 to unlimited classes) |
| About Us | Studio story and values |
| Services | Key service highlights |
| Our Classes | Class type overview |
| Class Types | Hot Pilates vs. Mat Pilates breakdown |
| Levels & Progression | Beginner to advanced class levels |
| Schedule | Class duration and timetable |
| Booking | Reservation CTA with app store links |

---

## My Role

Full frontend development. The visual design was provided by the client; my responsibilities included:

- Translating the design into semantic, accessible HTML5 + CSS3
- Implementing all interactive behavior (carousels, scroll, offcanvas, parallax)
- Mobile-first responsive layout using Bootstrap 5 grid
- Performance optimization: CSS purging, deferred loading, WebP images, font preloading
- SEO implementation: meta tags, Open Graph, PWA manifest, favicons

---

## Timeline

**2 weeks** of development (September 2025).

---

## Contact

Interested in seeing more projects or working together?

[![Portfolio](https://img.shields.io/badge/Portfolio-melvin--dev.vercel.app-878070?style=for-the-badge)](https://melvin-dev.vercel.app)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Melvin_Añez-0077B5?style=for-the-badge&logo=linkedin)](https://www.linkedin.com/in/melvin-a%C3%B1ez-berrio-897168164/)
[![GitHub](https://img.shields.io/badge/GitHub-danik2310-181717?style=for-the-badge&logo=github)](https://github.com/danik2310)

---

*Developed under client confidentiality agreement. Source code is not publicly available.*
