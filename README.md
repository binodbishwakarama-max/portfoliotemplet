# Binod Bishwakarma — Portfolio

**Live:** https://binod-portfolio-plum.vercel.app/

Single-file personal portfolio for **Binod Bishwakarma**, AI/ML & Full-Stack Engineer based in Bengaluru, India. Built with zero frameworks and zero external JavaScript libraries — just clean HTML, CSS scroll-driven animations, progressive Liquid Glass polish, and optimized WebP assets.

## Highlights

- **Zero-build single file** — `index.html` (~33.6 KB gzipped) deploys directly on Vercel, Netlify, or GitHub Pages.
- **Scroll-driven motion** — CSS scroll-driven animations (`view-timeline`) with full `prefers-reduced-motion` support and a compositor-friendly top scroll progress hairline.
- **Interactive case studies** — Native `<dialog>` modal on all project and flagship cards with problem summaries, engineering highlights, stack tags, live demos, GitHub links, and the Prism Review benchmark dataset.
- **Responsive everywhere** — Tuned from `320px` fold/SE phones and notched iOS safe areas (`viewport-fit=cover`) through tablets, laptops, short landscape viewports, and 4K/ultrawide displays.
- **Optimized media** — WebP portraits with JPG fallbacks (`209.8 KB` total, down 79% from originals), `prism-platform-ui.webp` inside the Prism Review case study modal, `decoding="async"` on lazy images, and `fetchpriority="high"` on the hero portrait.
- **Recruiter-ready UX** — One-click `resume.pdf` download, inline `Copy email` fallback alongside the footer form, `Person` JSON-LD schema, and social links across GitHub, LinkedIn, Instagram, YouTube, and X.

## Structure

```text
.
├── index.html              # Complete site (inline CSS, JS, SVG sprite, JSON-LD)
├── resume.pdf              # Downloadable CV
├── binod-portrait.webp/.jpg
├── binod-studio.webp/.jpg
├── binod-campus.webp/.jpg
├── binod-visit.webp/.jpg
├── prism-platform-ui.webp/.png
├── CREDITS.md              # Photo, font, and template attribution
└── LICENSE                 # MIT License
```

## Run Locally

```bash
python3 -m http.server 8765 --bind 127.0.0.1
```

Then open `http://127.0.0.1:8765/` in your browser.

## Connect

- GitHub: [binodbishwakarama-max](https://github.com/binodbishwakarama-max)
- LinkedIn: [binodbishwakarama](https://linkedin.com/in/binodbishwakarama)
- Instagram: [@buildwithbinod](https://www.instagram.com/buildwithbinod/)
- YouTube: [Channel](https://www.youtube.com/channel/UC-XwEdS8YNQbaM4HCs3PyMQ)
- X: [@imBinodB](https://x.com/imBinodB)
- Email: binodbishwakarama@gmail.com

## Credits & License

Licensed under the [MIT License](LICENSE). Base design adapted from Kitfell by 8B; photo and font attributions live in [CREDITS.md](CREDITS.md).
