# Shinsei Village — Web3 Landing Page Clone
**Cohort 3.0 | Assignment 3 — HTML & CSS Practice Project**

![Shinsei Village Landing Page Preview](./assets/preview.png)

**Live Demo:** [shinsei-village-landing-clone] ([https://<username>.github.io/<repo-name>/](https://bhaveshbhoi256.github.io/shinsei-village-landing-clone/))

A recreation of a Web3 NFT project's landing page, built to practice real-world layout problems — flexbox positioning, responsive breakpoints, and working with fixed design assets instead of a blank canvas.

## About the Project

This isn't an original design — it's a clone-to-learn exercise. The goal was to take an existing landing page (Shinsei Village, an NFT storytelling project) and rebuild it from scratch using only HTML and CSS, matching the layout, spacing, and responsiveness of the original as closely as possible.

Built as Assignment 3 of Cohort 3.0, focused on:
- Structuring a page with semantic HTML (`header`, `nav`, `section`)
- Positioning layered visual elements (background, character image, floating CTA button) with `position: absolute` / `relative`
- Fixing common CSS pitfalls — percentage margins on absolute elements, `@import` ordering, duplicate IDs, containing-block issues
- Making a fixed-pixel design responsive with `clamp()` and media queries

## Built With
- HTML5 (semantic markup)
- CSS3 (Flexbox, `clamp()`, media queries, `clip-path`)
- Google Fonts (Montserrat)

## Structure

```
├── index.html
├── style.css
└── assets/
    ├── logo.png
    ├── background.png
    ├── character.png
    ├── button.png
    ├── line.png
    └── (social icons: instagram, telegram, discord SVGs)
```

## Sections
- **Navbar** — fixed header with logo, nav links, and social icons
- **Hero** — title, tagline, character illustration, and a "Mint Now" CTA
- **Vision** — two-column description of the project's concept

## Known Limitations / What's Next
- Collection, Roadmap, Team, Mint, and Wallet Checker sections are placeholder nav links — not built yet
- Responsive tuning at smaller breakpoints (mobile) is still a work in progress
- No JavaScript / interactivity yet — pure HTML/CSS practice for now

## What I Learned
- Why `@import` must be the first line in a CSS file or it silently fails
- The difference between `margin: %` and `top: %` on absolutely positioned elements, and why they behave differently
- Why `word-spacing` is the wrong tool for laying out a title around an image, and how `flex` + `gap` (in `vw`/`em`) fixes it properly
- Debugging layout collisions across screen sizes using `clamp()` instead of hardcoded breakpoint values

## Credits
Original design: Shinsei Village (Web3 project). This repository is a non-commercial, educational recreation built as part of a learning cohort — not affiliated with or endorsed by the original project.
