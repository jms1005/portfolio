# Portfolio

> Passionate about Physical AI and Robotics — aspiring to bring intelligence into the physical world.

Portfolio site of Jeon Min soo (Convergence Electronic Engineering, Hanyang University)

**🔗 https://jms1005.github.io/portfolio/**

## About

A personal portfolio site for Jeon Min soo, an undergraduate student at Hanyang University majoring in Convergence Electronic Engineering, passionate about Physical AI and Robotics and aspiring to become an engineer who brings intelligence into the physical world. It collects the coursework and projects built across hardware and software — circuit design, embedded programming, and sensor signal processing. The site is a single-page responsive website covering an introduction, tech stack, projects, and contact details.

## Tech Stack

- **HTML5** — semantic markup
- **CSS3** — responsive layout built on Flexbox/Grid, scroll-reveal animations
- **JavaScript (Vanilla)** — no frameworks, plain JS only
  - scroll-reveal animations based on `IntersectionObserver`
  - navigation toggle for mobile
- **[PDF.js](https://mozilla.github.io/pdf.js/)** (CDN) — an in-page viewer for paging through project presentation PDFs in a modal, without leaving the page
- **Google Fonts** — IBM Plex Sans / IBM Plex Sans KR
- **GitHub Pages** — static site hosting

## Features

- Responsive layout, including a hamburger menu on mobile
- Reveal animation that brings sections and cards in one after another on scroll
- In-app PDF viewer, opened from a project card, with page navigation by click, keyboard (←/→), and touch swipe
- ARIA attributes applied for accessibility (menu, modal, and so on)

## Project Structure

```
├── index.html           # redirects immediately to Jeonminsoo.html
├── Jeonminsoo.html      # main portfolio page
├── styles.css           # full stylesheet
├── script.js            # navigation, scroll animation, PDF viewer logic
└── assets/
    ├── GRUTT.pdf             # GRUTT project presentation
    ├── project-grutt.png     # GRUTT project thumbnail
    ├── project-pedd.png      # LED PEDD analyzer system block diagram
    └── project-knock2fa.png  # knock2fa system block diagram
```

## Sections

1. **About** — introduction, experience (winter research intern at DGIST Robin Lab), education
2. **Skills** — languages (C, Java, Verilog, Python), tools (Git, Microchip Studio, AVR/ATmega328P, Arduino, Visual Studio, VS Code), interests (Physical AI, robotics, embedded systems, bare-metal firmware, hardware design, sensor signal processing, semiconductors)
3. **Projects**
   - [LED PEDD Liquid Optical Analyzer](https://github.com/jms1005/COSS_LED_PEDD_analyzer) — entry for the 2026 COSS Next-Generation Semiconductor MCU Application Contest. A bare-metal ATmega328P system that identifies liquid samples using the PEDD scheme, in which an LED serves as both emitter and detector
   - [knock2fa](https://github.com/jms1005/COSS_KNOCK2FA) — a lock that authenticates with two factors, reading a button sequence (knowledge) and a knock rhythm (behavior) independently on separate peripherals
   - [GRUTT](https://github.com/gyuwon000921/grutt) — a gamification platform for houseplant care (hardware design for a sensor-based smart pot, plus user platform development)
4. **Contact** — email, GitHub

## Deployment

Hosted statically through GitHub Pages; pushing to the `main` branch publishes automatically.
