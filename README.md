# arzmat.github.io

The homepage at <https://arzmat.github.io>: one static page that presents
[Huebeat](https://github.com/ArzMat/Huebeat), [Kartdash](https://github.com/ArzMat/Kartdash),
[Memory Tools](https://github.com/ArzMat/MemoryTools) and [AI Studies](https://github.com/ArzMat/ai-studies).

Plain HTML, CSS and JavaScript, no build step: GitHub Pages serves the repository root.

## Files

- `index.html`: the page, with its own styles in the head.
- `img/`: project icons and screenshots from the repositories (sample data, as WebP).
- `assets/`: the parts of the [taste-skill](https://github.com/Leonxlnx/taste-skill) kit the page
  uses (layout, motion, diagrams, a terminal fragment, the number moment), MIT licensed:
  see `assets/LICENSE-taste-skill.txt`.
- `assets/icons/`: tool marks from SVG Logos and Simple Icons (CC0) and Lucide glyphs (ISC).
  Product names and logos are trademarks of their owners.
- `share.jpg`, `favicon.svg`: the link preview and the tab icon.

## Preview locally

```bash
python -m http.server 8000
```

Then open <http://localhost:8000>.
