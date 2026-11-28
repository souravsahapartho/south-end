<div align="center">

# South End Coffee Roasters

**Small-batch coffee from Dhaka. Scroll to watch a cappuccino come together, bean to cup.**

[Live site](https://souravsahapartho.github.io/south-end/) &nbsp;·&nbsp; [Developed by Vantyr](https://vantyr.sourav.com.bd)

</div>

---

## The idea

South End is a concept site for a neighbourhood roastery and bakery in Gulshan, Dhaka. Instead of a stack of product cards, the whole page is one continuous scene: beans swirl into a cup, grind, brew, steam and pour, and the latte art finishes as you reach the bottom of the story.

It is a demo. Addresses, hours and menu items are illustrative, and the social buttons are placeholders.

## What's inside

- A scroll-driven 3D cappuccino built with Three.js, from roasting embers to the final heart on the foam
- Animated beans, bakery and mood sections drawn on lightweight 2D canvases
- A roast profile graph, tasting notes and a visit section
- Layered sound design (grinding, brewing, pouring, steam) that follows your device volume, with a one-click mute
- Responsive from small phones to wide desktops, with reduced-motion support
- A static fallback when WebGL is unavailable, so the content is always readable

## Run it locally

The site is a single `index.html`, so there is nothing to install.

```bash
git clone https://github.com/souravsahapartho/south-end.git
cd south-end
python3 -m http.server 8000
```

Then open http://localhost:8000. Serve it over HTTP rather than opening the file directly, because the 3D modules load as ES modules.

## Deploying

It runs as-is on GitHub Pages and on Vercel. Import the repository, leave the framework preset on "Other", and deploy. No build step or environment variables are needed.

## Built with

Three.js r160 · Web Audio API · Canvas 2D · vanilla HTML, CSS and JavaScript

## Credits

Designed and developed by [Vantyr](https://vantyr.sourav.com.bd).
