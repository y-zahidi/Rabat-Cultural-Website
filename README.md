<picture><source media="(max-width: 600px) and (prefers-color-scheme: dark)" srcset="assets/zellige/banner-mobile-dark.svg"><source media="(max-width: 600px)" srcset="assets/zellige/banner-mobile-light.svg"><source media="(prefers-color-scheme: dark)" srcset="assets/zellige/banner-dark.svg"><img src="assets/zellige/banner-light.svg" width="100%" alt="Rabat Cultural Website. A guide to Rabat, built on a custom WordPress block theme. WordPress, PHP, CSS."></picture>

> A content-led WordPress block-theme case study for Rabat, combining long-form local information, accessible interface design, performance work, and maintainable editorial patterns.

## Case file

**Live site:** <https://rabatculture.lovestoblog.com>

This project is a digital tourism platform for Rabat. Its design starts with specific, useful content rather than generic destination cards: the medina, neighborhoods, beaches, transport, history, practical information, and local activities are organized into eight editorial sections.

The repository is a **portfolio mirror**. The complete theme source is not published; the public material focuses on architecture, design decisions, selected code samples, screenshots, and measurable presentation choices.

## What I built and led

| Area | Evidence |
|:--|:--|
| **Content system** | Approximately 80,000 words organized into eight thematic sections. |
| **Theme architecture** | WordPress 6.4+ full-site-editing block theme with approximately 50 custom patterns. |
| **Interface** | HTML5, CSS3, vanilla JavaScript, responsive layouts, and reusable editorial components. |
| **Performance** | Lazy loading, WebP fallbacks, deferred JavaScript, and critical-CSS treatment. |
| **Accessibility** | Semantic structure, keyboard navigation, and a WCAG 2.1 AA target. |
| **SEO** | Clean URLs, Open Graph metadata, semantic markup, and structured data on key pages. |

## Design system

The visual language uses a warm editorial palette, a display serif for cultural context, and a neutral sans-serif for navigation and utility content. Reusable block patterns keep the visual system consistent while allowing a content editor to work without editing PHP templates.

```css
:root {
  --color-primary:   #B8302A;
  --color-secondary: #2C6E49;
  --color-accent:    #3A5F7D;
  --color-gold:      #C9A961;
  --font-display:    'Playfair Display', serif;
  --font-body:       'Inter', sans-serif;
}
```

## Selected implementation

```php
function rabat_register_block_patterns() {
    register_block_pattern_category(
        'rabat-patterns',
        ['label' => __('Rabat Patterns', 'rabat')]
    );

    register_block_pattern('rabat/hero-section', [
        'title'       => __('Hero Section', 'rabat'),
        'description' => __('Large hero with background image', 'rabat'),
        'categories'  => ['rabat-patterns'],
        'content'     => '<!-- wp:cover --> ... <!-- /wp:cover -->',
    ]);
}
```

## Visual evidence

| Desktop experience | Mobile experience |
|:--:|:--:|
| ![Rabat Cultural Website desktop](screenshots/homepage-desktop.png) | ![Rabat Cultural Website mobile](screenshots/homepage-mobile.png) |

Additional examples are available in [`screenshots/`](screenshots/), including the shopping page and interaction states.

## What this proves

This case study demonstrates content architecture, component reuse, responsive interface work, accessibility-aware implementation, performance optimization, and deployment ownership. It also shows how to lead a small team project while documenting individual responsibility honestly.

## Roadmap

- [x] Eight thematic sections and full editorial content.
- [x] Full-site-editing block theme and reusable patterns.
- [ ] Event calendar with category filtering.
- [ ] Interactive map using Leaflet and OpenStreetMap.
- [ ] Arabic, French, and English content layers.
- [ ] Newsletter and RSS feed for cultural events.

## Contribution boundary

This began as a school assignment with a small team. I led the theme, performance, accessibility, deployment, and most of the long-form content. The full theme source is not included in this portfolio mirror.

## References

- [Live website](https://rabatculture.lovestoblog.com)
- [Portfolio](https://y-zahidi.github.io)
- [GitHub profile](https://github.com/y-zahidi)
- [LinkedIn](https://www.linkedin.com/in/yassir-zahidi/)

---

<sub>**More software and data:** [HTMLCamp](https://github.com/y-zahidi/HTMLCamp) · [eduflow-lms](https://github.com/y-zahidi/eduflow-lms) · [FacturationPro](https://github.com/y-zahidi/FacturationPro-Enterprise) · [Water Stress Morocco](https://github.com/y-zahidi/water-stress-morocco-analytics) · [Linux MOTD Dashboard](https://github.com/y-zahidi/linux-motd-dashboard-showcase) · [everything else](https://github.com/y-zahidi)</sub>
