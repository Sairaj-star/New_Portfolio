# Sairaj Deshmukh — Portfolio

Personal portfolio of **Sairaj Prashant Deshmukh**, an Electronics & Telecommunication Engineering student who builds where software, data, AI and hardware meet.

**Live site:** https://portfolio-sairaj.onrender.com

## The idea

The whole site is a circuit board. The hero is a scroll-driven animation: traces draw in from the edges of the screen toward a chip, signal pulses travel along them, and the chip lights up as you scroll (Input → Process → Output). Projects are listed like parts on a board (U1–U6), because hardware and software are what I work with.

## Features

- Scroll-driven canvas hero (no video or image files needed)
- Preloader with a percentage counter
- Smooth scrolling with [Lenis](https://github.com/darkroomengineering/lenis) and smooth anchor navigation
- Project list styled as a parts list, with a screenshot preview on hover
- Responsive layout from phones to large desktops
- Respects `prefers-reduced-motion`
- Single static `index.html`, with no build step and no framework

## Tech

| Area | Used |
| --- | --- |
| Markup and styling | HTML5, CSS3 (custom properties, grid, flexbox) |
| Interaction | Vanilla JavaScript, Canvas 2D |
| Smooth scroll | Lenis 1.1.20 (jsDelivr CDN) |
| Fonts | Chakra Petch, Hanken Grotesk (Google Fonts) |
| Hosting | Render (static site) |

## Project structure

```
.
├── index.html                  # the whole site: markup, styles and scripts
├── README.md
└── assets/
    ├── sairaj-portrait.jpg     # About section photo
    ├── Sairaj-Deshmukh-Resume.pdf
    └── shots/                  # project screenshots shown on hover
        ├── money-mind.jpg
        ├── ai-study-coach.jpg
        ├── lunex.jpg
        ├── zenith.jpg
        ├── telegram-bot.jpg
        └── jarvis.jpg
```

If a screenshot is missing, the hover preview simply doesn't appear.

## Run locally

No install is needed. Clone the repo and open `index.html` in a browser:

```bash
git clone https://github.com/Sairaj-star/<your-repo-name>.git
cd <your-repo-name>
```

For the best result (fonts and the CDN script need an internet connection), serve it with any static server:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy on Render

1. Push the repository to GitHub.
2. On Render, create a new **Static Site** and connect the repository.
3. Leave the build command empty and set the publish directory to `.`
4. Deploy. Every push to the main branch redeploys automatically.

## Customize

- **Colors:** change the CSS variables at the top of the `<style>` block (`--bd`, `--pn`, `--cu`, `--sk`, `--mu`).
- **Hero speed:** adjust the `340vh` height on `.hero`. A taller hero makes the animation slower.
- **Projects:** edit the rows inside `#bom`. Each row has a `data-img` attribute for its preview image.
- **Chip label:** the `SD` and `ENTC · 2027` text is drawn in the `frame()` function in the script.

## Projects featured

| Ref | Project | Stack |
| --- | --- | --- |
| U1 | [Money Mind](https://money-mind-l2og.onrender.com) — personal finance dashboard | HTML, CSS, JavaScript, Python |
| U2 | [AI Study Coach](https://ai-study-coach-5i0n.onrender.com) — study activity dashboard | HTML, CSS, JavaScript, Python |
| U3 | [Lunex](https://lunex-4-0.onrender.com) — private-room chat | HTML, CSS, JavaScript, Python |
| U4 | [Zenith](https://zenith-htxt.onrender.com) — daily task dashboard | HTML, CSS, JavaScript, Python |
| U5 | Telegram Image Creator — Python bot | Python, Telegram, Higgsfield API |
| U6 | Personal Jarvis — AI assistant (in progress) | AI, experimenting |

## Contact

- Email: deshmukhvidyut771@gmail.com
- GitHub: [@Sairaj-star](https://github.com/Sairaj-star)

## License

This is a personal portfolio. You're welcome to learn from the code and take inspiration from the layout, but please don't reuse my photo, resume or written content.
