# Images

These five are referenced by `index.html`. They were pulled from the previous site's asset bucket
(`bronkbuilder-website-assets.s3.us-east-2.amazonaws.com`) so the site no longer depends on it.

| Filename | Where it appears | Alt text | Source | Rendered as |
|---|---|---|---|---|
| `hero.webp` | Hero background, full-bleed | Ancient architecture | `HERO/9d38d968…` | `object-fit: cover`, full viewport, 30% dark overlay |
| `about.webp` | "About Euthetos", left column | Mountain seaside | `ABOUT/658c4840…` | 4:3, rounded 10px, drop shadow |
| `service-architecture.webp` | Services card 1 | Embedded and safety-critical software architecture | `PRODUCT/bef3c700…` | 4:3, top corners rounded 12px |
| `service-platforms.webp` | Services card 2 | Developer platforms, toolchains, and test automation | `PRODUCT/403cab69…` | 4:3, top corners rounded 12px |
| `service-diligence.webp` | Services card 3 | Technical due diligence and engineering advisory | `PRODUCT/e73c553d…` | 4:3, top corners rounded 12px |

Card order matches the original page markup.

Notes for replacing any of these:

- Everything is cropped with `object-fit: cover`, so exact dimensions don't matter. The about image
  and all three cards crop to **4:3**, so keep the subject centered. Hero is full-bleed and crops
  hardest on narrow viewports.
- Current sizes are modest (105–275 KB, 1080–1536px wide). GitHub Pages serves these as-is with no
  image pipeline, so keep replacements in that range rather than dropping in camera originals.
- The `.webp` extension isn't special to anything — if you swap in a `.jpg`, update the matching
  `src` in `index.html`.
