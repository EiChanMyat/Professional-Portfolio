# Ei Chan Myat | Professional Portfolio

A clean, single-page portfolio for **Ei Chan Myat**, a Software Engineering student at the University of Information Technology (UIT), Yangon.

**Live site:** https://professional-portfolio-one-teal.vercel.app

## About

I love making ideas come true. This site presents my skills, projects, education, certificates, community activities and contact details, with a downloadable CV.

## Features

- Single responsive page that works on desktop, tablet and phone
- Light and dark mode, with a toggle in the top bar
- Language switcher for English, Japanese (日本語) and Myanmar (မြန်မာ). The choice is remembered, and the first visit follows the browser language
- Sections for About, Skills, Projects, Education and certificates, Community, and Contact
- Project cards with live demo and GitHub links, and swipeable screenshot galleries
- Downloadable CV (`resume.pdf`)
- Smooth scroll, reveal animations that respect reduced-motion settings, and accessible markup

## Built with

- HTML5 and CSS3 (custom properties for theming)
- Vanilla JavaScript (no frameworks, no build step)
- Google Fonts: Fraunces, Inter, Noto Sans JP and Noto Sans Myanmar
- Hosted on Vercel

## Project structure

```
.
├── index.html    # the whole site: markup, styles and a small script
├── img/projects/ # project screenshots (WebP)
├── profile.jpg   # profile photo
├── resume.pdf    # downloadable CV
└── README.md
```

## Run locally

No installation is needed. Open `index.html` in your browser.

To serve it on a local address instead:

```bash
npx serve .
```

## Deploy

1. Push this repository to GitHub.
2. Import it in [Vercel](https://vercel.com) and click **Deploy** without changing any settings.
3. Every push to `main` updates the live site automatically.

## Update the content

- Edit the English text, links and projects directly in `index.html`.
- Translations live in the `D` object at the bottom of `index.html`. Each key holds `[Japanese, Myanmar]`. When you add text, give the element a `data-i18n="key"` attribute and add that key to `D`.
- Replace `resume.pdf` and `profile.jpg` with new files that have the same names.

## Contact

- Email: eichanmyat@uit.edu.mm
- GitHub: https://github.com/EiChanMyat
- LinkedIn: https://www.linkedin.com/in/ei-chan-myat-6126a844b

## Other portfolio

My first portfolio, a playful retro desktop: https://portfilio-building.vercel.app/
