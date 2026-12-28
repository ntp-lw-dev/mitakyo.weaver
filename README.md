# mitakyo.weaver

The personal site of Mitasa KuKyo, the Dream Weaver. Visitors switch between two forms, Mitasa (pastel dawn) and KuKyo (starry night), and the colours, art and text change with them.

It is one page of plain HTML, CSS and JavaScript (`index.html`) with no build step. Pushing to `main` publishes it to GitHub Pages.

## Editing

- **Events:** edit the cards in the events section of `index.html`; the comment above them lists the three statuses. A card hides itself after its `data-until` date.
- **Colours:** edit the two blocks of variables at the top of the `<style>` section, one for each form.
- **Gallery:** copy a `<figure>` in the gallery section and follow the comment above it. Always credit the artist.
- **Decorations:** the sky, meadow, flowers and stars are SVG drawings in `assets/deco/`. The two skies (`sky-dawn.svg`, `sky-night.svg`) share one layout so switching form blends smoothly; keep them matched if you redraw one.
- **Images:** the page loads the small WebP copies in `assets/web/`. The full-size originals stay in `assets/`.

New visitors see Mitasa from 6:00 to 18:00 in their local time and KuKyo at night. After that, the site remembers the form they picked.

Fonts: Mochiy Pop One and Zen Maru Gothic from Google Fonts. Social icons: Font Awesome Free (CC BY 4.0).
