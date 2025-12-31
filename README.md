# Apple Design System

A CSS framework extracted from [apps.apple.com](https://apps.apple.com), implementing Apple's App Store design language.

## ✨ Features

- 🎨 **Design Tokens** - Colors, typography, spacing, shadows, border-radius
- 🌓 **Dark Mode** - Automatic support via `prefers-color-scheme`
- ♿ **Accessibility** - High contrast mode support via `prefers-contrast`
- 🧊 **Material Effects** - Frosted glass (backdrop-filter blur)
- 🧩 **Components** - Buttons, cards, modals, forms, badges, spinners
- 🛠 **Utilities** - Flexbox, spacing, text alignment, truncation

---

## 📦 Installation

### Option 1: CDN (Recommended for quick start)

```html
<!-- Minified (recommended) -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/yourusername/apple-design-system@main/dist/apple-design-system.min.css">

<!-- Full version -->
<link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/yourusername/apple-design-system@main/dist/apple-design-system.css">
```

### Option 2: NPM

```bash
npm install apple-design-system
```

Then import in your CSS:
```css
@import "apple-design-system";
```

Or in JavaScript (with bundler):
```js
import "apple-design-system";
```

Or link directly in HTML:
```html
<link rel="stylesheet" href="node_modules/apple-design-system/dist/apple-design-system.css">
```

### Option 3: Download

Download the files from `dist/` folder and include in your project.

---

## 🚀 Quick Start

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="https://cdn.jsdelivr.net/gh/yourusername/apple-design-system@main/dist/apple-design-system.min.css">
</head>
<body>
  <div class="card p-6">
    <h1 class="title-1-emphasized">Hello World</h1>
    <p class="text-secondary mt-2">Welcome to Apple Design System</p>
    <a href="#" class="btn btn-primary mt-4">Get Started</a>
  </div>
</body>
</html>
```

---

## 📖 Usage Examples

### Buttons

```html
<a href="#" class="btn btn-primary">Get</a>
<a href="#" class="btn btn-secondary">Open</a>
<a href="#" class="btn btn-primary btn-sm">Small</a>
<a href="#" class="btn btn-primary btn-lg">Large</a>
```

### Cards

```html
<div class="card p-6">
  <h3 class="headline">Card Title</h3>
  <p class="text-secondary">Card content</p>
</div>

<div class="card card-hover p-6">Hover me!</div>
```

### Material (Frosted Glass)

```html
<div class="material rounded-lg p-6">
  Frosted glass effect
</div>
```

### Typography

```html
<h1 class="large-title-emphasized">Large Title</h1>
<h2 class="title-1">Title 1</h2>
<p class="body">Body text</p>
<p class="text-secondary">Secondary text</p>
<span class="caption text-tertiary">Caption</span>
```

### Forms

```html
<input type="text" placeholder="Enter text">

<label class="toggle">
  <input type="checkbox">
  <span class="toggle-slider"></span>
</label>

<div class="segmented-control">
  <button class="segmented-control-item active">All</button>
  <button class="segmented-control-item">Games</button>
</div>
```

### Badges

```html
<span class="badge badge-blue">NEW</span>
<span class="badge badge-gray">FREE</span>
<span class="badge badge-live">LIVE</span>
```

---

## 🎨 CSS Variables

### Colors

```css
/* System colors */
--system-red, --system-orange, --system-yellow
--system-green, --system-blue, --system-purple

/* Semantic colors */
--color-primary, --color-secondary, --color-tertiary

/* Brand color */
--key-color, --key-color-rgb
```

### Spacing

```css
--space-1: 4px;   --space-2: 8px;
--space-3: 12px;  --space-4: 16px;
--space-6: 24px;  --space-8: 32px;
--gutter: 25px;   /* 40px on desktop */
```

### Border Radius

```css
--radius-xs: 5px;   --radius-sm: 9px;
--radius-md: 12px;  --radius-lg: 17px;
--radius-xl: 24px;  --radius-full: 1000px;
```

### Typography Presets

```css
--large-title, --title-1, --title-2, --title-3
--headline, --body, --callout, --subhead
--footnote, --caption
/* Add -emphasized suffix for bold variants */
```

---

## 📁 Files

| File | Size | Description |
|------|------|-------------|
| `dist/apple-design-system.min.css` | ~15KB | Minified, production-ready |
| `dist/apple-design-system.css` | ~25KB | Full version |
| `tokens.css` | ~9KB | Design tokens only |
| `components.css` | ~15KB | Components only |

---

## 🛠 Development

```bash
# Install dependencies
npm install

# Build distribution files
npm run build

# Build all (bundle + minify)
npm run build:all
```

---

## 📄 License

Extracted for educational purposes only. All design elements © Apple Inc.
