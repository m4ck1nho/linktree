# Social Link Hub

A minimalist, mobile-first link hub page built with pure HTML and CSS.

## Preview

![Preview](https://raw.githubusercontent.com/m4ck1nho/linktree/main/preview.png?v=2)

## Features

- Pure HTML & CSS - No JavaScript or frameworks
- Mobile-first responsive design
- Dark theme with glassmorphism UI
- Smooth hover animations
- Semantic HTML for accessibility

## Tech Stack

- HTML5
- CSS3 (Flexbox, CSS Variables, Backdrop Filter)

## Key CSS Techniques

| Feature | Property |
|---------|----------|
| Banner ratio | `aspect-ratio: 16 / 9` |
| Story highlights | `aspect-ratio: 9 / 16` |
| Glass effect | `backdrop-filter: blur(10px)` |
| Layout | Flexbox |

## Customization

Edit the CSS variables in `style.css`:

```css
:root {
    --color-bg: #000000;
    --color-accent: #1d9bf0;
    --color-text: #e7e9ea;
}
```

## Usage

1. Clone the repo
2. Edit `index.html` with your info and links
3. Replace images with your own
4. Deploy to GitHub Pages or any static host

## License

MIT
