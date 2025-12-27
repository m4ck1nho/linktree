# Social Link Hub

A minimalist, mobile-first link hub page built with pure HTML and CSS. Features a glassmorphism design with smooth animations.

## Preview

![Preview](https://raw.githubusercontent.com/m4ck1nho/linktree/main/preview.png)

## Features

- **Pure HTML & CSS** - No JavaScript or frameworks
- **Mobile-first** - Responsive design that works on all devices
- **Glassmorphism UI** - Modern translucent design with blur effects
- **Semantic HTML** - Proper use of HTML5 elements for accessibility
- **CSS Variables** - Easy customization through CSS custom properties
- **Smooth Animations** - Subtle hover effects and entrance animations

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

Edit the CSS variables in `style.css` to change colors:

```css
:root {
    --color-bg: #0f0f23;
    --color-accent: #a855f7;
    --color-accent-pink: #ec4899;
}
```

## Usage

1. Clone the repo
2. Edit `index.html` with your info and links
3. Replace images with your own
4. Deploy to GitHub Pages or any static host

## License

MIT

