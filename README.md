# Offerboard · case study

Your whole job search, on one board. Designed solo, built with Claude Code, live on the web at [offerboard.app](https://offerboard.app) and as a native iPhone app on the [App Store](https://apps.apple.com/us/app/offerboard/id6832630415).

**Case study:** https://matiasindacochea.com/work/offerboard/

One page that follows Offerboard from Job Search HQ, a private dashboard for one job search, to a product anyone can use on their own account:

- **Problem and method:** a designer as the first user, and research into where job listings can be read (Greenhouse, Ashby and Lever directly; LinkedIn and Indeed linked out).
- **Turning point:** the first look, built with AI, read as a template and was replaced the same day; after a bland first iPhone build, every color got one meaning.
- **Decisions:** 6-digit sign-in codes over magic links, career sites over scraping, an autoplaying product film over a scroll story, and each person's own AI (Claude, ChatGPT or Gemini, or none): it drafts, people send.
- **How it works:** the same sample role on web, iPhone and iPhone Duo, from setup to follow-up.
- **System:** 194 design tokens shared by the website and the iPhone app, a 23-component kit, and 360 automated accessibility checks, with some findings still open.
- **Shipped and learned:** 1.0 on the App Store on Nov 12, updates since, and what was left out or changed.

A 31-second demo video runs on sample data. People and listings in every screenshot are sample data too.

## Preview

Plain HTML, CSS and JavaScript with no build step and relative paths, so the page runs on GitHub Pages and inside the portfolio at `work/offerboard/`.

```bash
python3 -m http.server 4410
# then open http://localhost:4410
```

## What's here

- `index.html`: the page, with its styles and scripts inline.
- `cs/`: the case study's images, the demo video (`ob-demo.mp4`, a 720-wide copy for the hero phone, and its poster) and the iPhone 18 and iPhone Duo frames from Apple Design Resources.
- `assets/`: the web app screenshots, the icon, the share image and Apple's App Store badge, unmodified.
- `docs/screenshots/`: the two PNGs the portfolio homepage builds its Offerboard images from.

Apple, iPhone and App Store are trademarks of Apple Inc., registered in the U.S. and other countries.
