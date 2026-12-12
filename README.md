# STRVSOUL

*There's nothing much in here*

STRVSOUL is a personal website by Rudra: a slow, Japanese-inspired editorial space for the things I read, build, watch, listen to and wonder about. It is less a portfolio than a small room, with ivory paper, soft blues, a few films, a few songs and a lot of white space.

**Live website:** [https://strv-soul.github.io/strvsoul/]

---

## Inside the site

The page reads top to bottom, like a short magazine.

- **Opening** — an azure, anime-film-style title screen with the line *A quiet space between thought and creation.* and the name RUDRA / ルドラ.
- **Introduction** — a short welcome in Japanese and English, with a small illustrated portrait.
- **About** — a few honest lines about who I am, where I am from and what I care about, set beside a portrait.
- **Interests** — an editorial moodboard of four threads: Reading, Code, Philosophy and Editing.
- **Cinema** — a horizontal film archive. One film sits at the centre with its neighbours beside it, and you can browse with arrows, swipe, keyboard or the decade filters. Each film has its Japanese title, year, director, a line that stayed with me and a trailer link. Opening a film makes a soft sound: a bell for *Your Name*, a gentle click for the others.
- **Music** — four songs I keep returning to, on a slowly turning vinyl. The featured song rotates on its own, and *Listen now* opens it on YouTube. Nothing plays automatically.
- **Games** — ANANTA, a game I am looking forward to, with a small shelf kept open for future titles.
- **Notes** — short reflections, kept in order.
- **Contact** — a quiet way to write to me.

A full-screen menu, opened from the thin three-line icon at the top right, lists every section in Japanese and English.

## Design philosophy

I wanted the site to feel written rather than generated: calm, personal and a little nostalgic, like the opening of a film that takes its time.

- **Quiet over loud.** Generous space, thin rules, small captions and chapter-style labels (*Chapter 01 — Opening*, *Fig. 02 — portrait*) in place of heavy interface chrome.
- **Two languages, one voice.** Japanese headings sit beside English text and neither is decoration for the other.
- **Light, paper-like colour.** Ivory `#F2EFE5` and cream `#F7F5EF` form the base, with mist `#DCEAF3`, powder `#B9D0E2`, muted blue `#718BA6` and slate `#344B60` for type and accents. The opening uses an azure sky blue. The site is deliberately light-only.
- **Type with a point of view.** Shippori Mincho and Zen Kaku Gothic New for Japanese, Cormorant Garamond for italic editorial lines, DM Sans and Outfit for small labels and the wordmark.
- **Motion with restraint.** Text and images arrive in short, staged sequences, and decorative elements drift only slightly. Animations play once, and `prefers-reduced-motion` is respected.
- **Artwork stays untouched.** Images are shown as they are, without filters or colour changes.

## Built with

- **HTML** — semantic sections, Japanese language tagging (`lang="ja"`) and ARIA labels for the carousel, menu and links.
- **CSS** — custom properties for the palette, grid and flexbox layout, `clip-path` reveals, scroll-driven animation where the browser supports it, and separate mobile compositions for the main sections.
- **JavaScript** — plain, dependency-free JavaScript for the menu, scroll-triggered reveals (`IntersectionObserver`), the Cinema gallery and its filters, the Music rotation, and the short sounds (Web Audio API, with an audio-element fallback).

There are no frameworks, build tools or external scripts. The only network request for styling is Google Fonts.

### Project structure

The site is one self-contained file:

```
index.html   page, styles, scripts and embedded images and sounds
```

### Running locally

Open `index.html` in any modern browser. Web fonts need an internet connection, and sensible system fonts are used if they cannot load.

## Acknowledgements

- **Fonts** — Outfit, Shippori Mincho, Zen Kaku Gothic New, Cormorant Garamond and DM Sans, served through [Google Fonts](https://fonts.google.com).
- **Films** — *Your Name*, *Weathering With You*, *Children Who Chase Lost Voices* and *5 Centimeters per Second*, all directed by Makoto Shinkai. The stills, titles and quotations belong to their respective creators and rights holders, and are shown here out of admiration.
- **Music** — *Blue* by yung kai, *Nandemonaiya* by RADWIMPS, *Grand Escape* by RADWIMPS feat. Toko Miura, and *Peach Eyes* by wave to earth. The site only links to the songs on YouTube and hosts none of them.
- **Games** — ANANTA is by Naked Rain, and its artwork and trailer belong to the developer.
- **Sound** — the click sound is by Universfield.
- **Development** — built with the help of Claude by Anthropic.

---

*© 2026 Rudra*
