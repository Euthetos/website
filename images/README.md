# Images

`index.html` references these five files by exact name. Drop them in here.

| Filename | Where it appears | Alt text | Rendered as |
|---|---|---|---|
| `hero.webp` | Hero background, full-bleed | Ancient architecture | `object-fit: cover`, full viewport, 30% dark overlay |
| `about.webp` | "About Euthetos", left column | Mountain seaside | 4:3, rounded 10px, drop shadow |
| `service-architecture.webp` | Services card 1 | Embedded and safety-critical software architecture | 4:3, top corners rounded 12px |
| `service-platforms.webp` | Services card 2 | Developer platforms, toolchains, and test automation | 4:3, top corners rounded 12px |
| `service-diligence.webp` | Services card 3 | Technical due diligence and engineering advisory | 4:3, top corners rounded 12px |

Notes:

- `.webp` is what the previous site served. If yours are `.jpg`/`.png`, either rename to match or
  update the five `src` attributes in `index.html` — the extension is not special to anything.
- Everything is cropped with `object-fit: cover`, so exact pixel dimensions don't matter. Aim for
  ~2400px wide on `hero.webp` and ~1200px on the rest; anything much larger is wasted bytes since
  GitHub Pages serves these uncompressed.
- Card and about images are cropped to 4:3, so keep the subject centered.
