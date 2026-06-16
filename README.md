# super.css

> **Pure CSS Utility Framework** · 108,000+ utility classes · Zero JavaScript · Zero Build Tools · Drop-in & Go

super.css is a comprehensive, utility-first CSS framework inspired by Tailwind CSS, daisyUI, and modern CSS design trends. It includes thousands of utility classes, ready-made components, theme support, animations, 3D effects, and much more — all in a single CSS file with zero dependencies.

---

## 📦 Installation

```html
<!-- Download super.css and link it in your <head> -->
<link rel="stylesheet" href="super.css">
```

That's it. No build tools, no npm, no JavaScript.

---

## 🚀 Quick Start

```html
<!DOCTYPE html>
<html lang="en" data-theme="light">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <link rel="stylesheet" href="super.css">
  <title>My super.css Site</title>
</head>
<body>
  <div class="flex justify-center items-center min-h-screen">
    <div class="card card-hover p-8 text-center">
      <h1 class="text-3xl font-900 text-gradient-primary">Hello, super.css!</h1>
      <p class="text-muted mt-2">Zero JS. Zero build. Pure speed.</p>
      <button class="btn btn-primary btn-pill mt-4">Get Started</button>
    </div>
  </div>
</body>
</html>
```

---

## 🎨 Themes (38 themes)

super.css ships with 38 built-in themes. Switch themes by setting `data-theme` on the `<html>` element:

```html
<html data-theme="dark">
<html data-theme="forest">
<html data-theme="ocean">
```

| Theme | data-theme | Description |
|-------|-----------|-------------|
| 🌞 Light | `light` | Default light theme |
| 🌙 Dark | `dark` | Default dark theme |
| 🌲 Forest | `forest` | Green-toned nature theme |
| 🌊 Ocean | `ocean` | Blue aquatic theme |
| 🌅 Sunset | `sunset` | Warm orange sunset |
| 🌌 Midnight | `midnight` | Deep purple night |
| 🍬 Candy | `candy` | Sweet pink/purple |
| 📺 Retro | `retro` | Vintage amber tones |
| 🧛 Dracula | `dracula` | Dark purple Dracula |
| ❄️ Winter | `winter` | Cool icy blue |
| 🤖 Cyberpunk | `cyberpunk` | Neon magenta/cyan |
| 🧁 Cupcake | `cupcake` | Soft pastel pink |
| 🐝 Bumblebee | `bumblebee` | Yellow/black bee |
| 💎 Emerald | `emerald` | Rich green gem |
| 🏢 Corporate | `corporate` | Clean business blue |
| 🌃 Synthwave | `synthwave` | Retro 80s neon |
| 💕 Valentine | `valentine` | Romantic red/pink |
| 🎃 Halloween | `halloween` | Orange/black spooky |
| 🌸 Garden | `garden` | Floral green/pink |
| 💧 Aqua | `aqua` | Cyan water tones |
| 🎵 Lo-Fi | `lofi` | Muted warm tones |
| 🖍️ Pastel | `pastel` | Soft pastels |
| 🧚 Fantasy | `fantasy` | Magical purple |
| 🔲 Wireframe | `wireframe` | Minimal grayscale |
| ⚫ Black | `black` | Pure black/white |
| 👑 Luxury | `luxury` | Gold/dark opulent |
| 🎯 CMYK | `cmyk` | Print primary colors |
| 🍂 Autumn | `autumn` | Fall orange/brown |
| 💼 Business | `business` | Professional blue |
| 🧪 Acid | `acid` | Lime green acid |
| 🍋 Lemonade | `lemonade` | Yellow citrus |
| 🌙 Night | `night` | Deep navy dark |
| ☕ Coffee | `coffee` | Warm brown coffee |
| 🌫️ Dim | `dim` | Muted dim theme |
| 🏔️ Nord | `nord` | Arctic bluish |
| 🍮 Caramel Latte | `caramellatte` | Warm caramel |
| 🕳️ Abyss | `abyss` | Deep dark abyss |
| 🧵 Silk | `silk` | Smooth elegant |

Each theme also supports a `[data-mode="dark"]` variant for its dark counterpart.

---

## 📱 Responsive Breakpoints

super.css uses 5 standard breakpoints with responsive prefix classes:

| Breakpoint | Min Width | Prefix | Example |
|-----------|-----------|--------|---------|
| Small | 640px | `sm:` | `sm:flex-row` |
| Medium | 768px | `md:` | `md:w-1/2` |
| Large | 1024px | `lg:` | `lg:grid-cols-3` |
| Extra Large | 1280px | `xl:` | `xl:p-8` |
| 2X Large | 1536px | `2xl:` | `2xl:text-4xl` |

```html
<div class="flex flex-col md:flex-row lg:gap-8 xl:p-12">
  <!-- Responsive layout -->
</div>
```

---

## 🎭 State Variants (14 states)

Apply styles on different states and conditions:

| Variant | Prefix | Example |
|---------|--------|---------|
| Hover | `hover:` | `hover:bg-primary` |
| Focus | `focus:` | `focus:ring-2` |
| Active | `active:` | `active:scale-95` |
| Disabled | `disabled:` | `disabled:opacity-50` |
| Group Hover | `group-hover:` | `group-hover:opacity-100` |
| Focus Within | `focus-within:` | `focus-within:ring` |
| Focus Visible | `focus-visible:` | `focus-visible:outline` |
| Visited | `visited:` | `visited:text-purple` |
| Checked | `checked:` | `checked:bg-primary` |
| First Child | `first:` | `first:rounded-l` |
| Last Child | `last:` | `last:rounded-r` |
| Odd Child | `odd:` | `odd:bg-muted` |
| Even Child | `even:` | `even:bg-card` |
| Placeholder | `placeholder:` | `placeholder:text-muted` |

```html
<button class="bg-primary hover:bg-primary-hover focus:ring-2 active:scale-95 disabled:opacity-50">
  Interactive Button
</button>
```

---

## 🧩 Utility Classes

### Spacing (`p-`, `m-`, `gap-`)

Full margin and padding scale from 0 to 96, with directional variants (`t-`, `b-`, `l-`, `r-`, `x-`, `y-`).

```html
<div class="p-4 px-6 mt-8 mx-auto gap-4">
  <div class="mb-2">Spaced content</div>
</div>
```

### Typography (`text-`, `font-`, `leading-`, `tracking-`)

Font sizes from `text-xs` to `text-9xl`, font weights from `font-thin` to `font-900`, alignment, decoration, transforms.

```html
<p class="text-2xl font-bold tracking-wide leading-relaxed uppercase">
  Typography
</p>
```

### Layout (`flex`, `grid`, `display`, `position`)

Complete flexbox, grid, display, and positioning utilities.

```html
<div class="flex items-center justify-between">
  <div class="grid grid-cols-3 gap-4">
    <div class="col-span-2">Spans 2 columns</div>
  </div>
</div>
```

### Sizing (`w-`, `h-`, `min-`, `max-`)

Width and height utilities from `w-0` to `w-full`, `w-screen`, fractional widths, `min-h-screen`, `max-w-*`.

```html
<div class="w-full max-w-2xl min-h-screen">
  Sizing example
</div>
```

### Backgrounds (`bg-`, `bg-gradient-`)

Solid color backgrounds (`bg-primary`, `bg-red-500`) and gradient backgrounds (`bg-gradient-fire`, `bg-gradient-ocean`, `bg-gradient-sunset`, etc.).

```html
<div class="bg-primary text-white p-4">Solid</div>
<div class="bg-gradient-fire text-white p-4">Fire gradient</div>
```

### Text Colors (`text-`, `text-gradient-`)

Semantic text colors and gradient text effects.

```html
<span class="text-primary">Primary text</span>
<span class="text-gradient-rainbow">Rainbow text</span>
<span class="text-gradient-ocean">Ocean gradient text</span>
```

### Borders (`border-`, `rounded-`)

Border width, color, and border-radius utilities.

```html
<div class="border-2 border-primary rounded-xl">Bordered</div>
<div class="rounded-full">Pill shape</div>
```

### Effects (`shadow-`, `opacity-`, `blur-`, `filter-`)

Box shadows (sm through 2xl, colored shadows), opacity, backdrop blur, and filter utilities.

```html
<div class="shadow-lg shadow-primary opacity-90 blur-sm">Effects</div>
```

### Transforms (`scale-`, `rotate-`, `translate-`)

2D and 3D transform utilities.

```html
<div class="scale-105 rotate-3 translate-y-2 transform-gpu">
  Transformed
</div>
```

### Transitions & Animation

Utility classes for transitions and all 86+ animations.

```html
<div class="transition-all duration-300 ease-in-out">Smooth</div>
<div class="animate-fade-in animate-slide-up">Animated</div>
```

---

## 🧱 Components

### Navbar (14 variants)

Responsive navigation bar with glass, gradient, animated border, centered, and other styles.

```html
<nav class="navbar">
  <div class="navbar-brand">Brand</div>
  <div class="navbar-nav">
    <a class="navbar-link active">Home</a>
    <a class="navbar-link">About</a>
    <a class="navbar-link">Contact</a>
  </div>
</nav>
```

| Variant | Class | Description |
|---------|-------|-------------|
| Default | `navbar` | Standard navbar |
| Glass | `navbar-glass` | Frosted glass effect |
| Gradient | `navbar-gradient` | Gradient background |
| Border Animated | `navbar-border-animated` | Rotating border animation |
| Centered | `navbar-centered` | Centered nav links |
| Highlight | `navbar-highlight` | Highlighted active link |
| Minimal | `navbar-minimal` | Minimal style |
| Floating | `navbar-floating` | Floating with shadow |
| Sticky | `navbar-sticky` | Sticky positioned |
| Dark Glass | `navbar-dark-glass` | Dark frosted glass |
| Transparent | `navbar-transparent` | Transparent background |
| Glass Primary | `navbar-glass-primary` | Primary-colored glass |
| Corner Scoop | `navbar-corner-scoop` | Scooped corners |
| Border Animated Reverse | `navbar-border-animated-reverse` | Reverse rotation |

### Buttons

Comprehensive button system with sizes, variants, and effects.

```html
<button class="btn btn-primary">Primary</button>
<button class="btn btn-secondary btn-lg btn-pill">Large Pill</button>
<button class="btn btn-gradient btn-block">Full Width</button>
```

| Class | Description |
|-------|-------------|
| `btn` | Base button |
| `btn-primary` | Primary color |
| `btn-secondary` | Secondary color |
| `btn-accent` | Accent color |
| `btn-ghost` | Ghost/minimal |
| `btn-outline` | Outline style |
| `btn-glass` | Glassmorphism |
| `btn-soft` | Soft background |
| `btn-gradient` | Gradient fill |
| `btn-neu` | Neumorphism |
| `btn-glow` | Glow effect |
| `btn-glow-border` | Glowing border |
| `btn-portfolio` | Portfolio style |
| `btn-white` | White button |
| `btn-success` | Success state |
| `btn-error` | Error state |
| `btn-warning` | Warning state |
| `btn-info` | Info state |
| `btn-sm` | Small size |
| `btn-lg` | Large size |
| `btn-pill` | Fully rounded |
| `btn-rounded` | Rounded corners |
| `btn-block` | Full width |
| `btn-icon` | Icon button |

### Cards

```html
<div class="card p-4">Default card</div>
<div class="card card-hover p-4">Hover to elevate</div>
<div class="card card-glass p-4">Frosted glass</div>
```

| Class | Description |
|-------|-------------|
| `card` | Base card |
| `card-hover` | Elevates on hover |
| `card-glass` | Glassmorphism card |
| `card-gradient` | Gradient background |
| `card-border` | Top border accent |
| `card-flat` | No shadow |
| `card-elevate` | Lifts on hover |
| `card-3d` | 3D transform on hover |

### Badges & Tags

```html
<span class="badge badge-primary">New</span>
<span class="badge badge-pill badge-secondary">Pill</span>
<span class="tag">Tag</span>
<span class="tag tag-primary">Primary Tag</span>
```

### Alerts

```html
<div class="alert alert-primary">📌 Primary message</div>
<div class="alert alert-success alert-soft">✅ Soft success</div>
<div class="alert alert-error">❌ Error</div>
<div class="alert alert-warning">⚠️ Warning</div>
<div class="alert alert-info">ℹ️ Info</div>
```

### Forms

```html
<input class="input" placeholder="Default">
<input class="input input-sm" placeholder="Small">
<input class="input input-lg" placeholder="Large">
<input class="input input-error" placeholder="Error">
<input class="input input-success" placeholder="Success">
<input class="input input-glass" placeholder="Glass">
<textarea class="textarea" rows="3"></textarea>
<select class="select"><option>Option</option></select>
<select class="select-enhanced"><option>Enhanced</option></select>
<label><input type="checkbox" class="checkbox"> Check</label>
<label><input type="radio" class="radio" name="r"> Radio</label>
<label><input type="checkbox" class="switch" checked> Toggle</label>
<label><input type="checkbox" class="switch-enhanced" checked> Enhanced toggle</label>
<input type="file" class="file-input">
<input type="color" class="input-color">
<fieldset class="fieldset">...</fieldset>
```

### Avatars

```html
<div class="avatar avatar-xs bg-primary text-white">XS</div>
<div class="avatar avatar-sm">S</div>
<div class="avatar">M</div>
<div class="avatar avatar-lg">L</div>
<div class="avatar avatar-xl">XL</div>
<div class="avatar avatar-2xl">2X</div>
```

### Skeleton Loaders

```html
<div class="skeleton h-4 w-48"></div>
<div class="skeleton skeleton-avatar"></div>
<div class="skeleton skeleton-text w-64"></div>
<div class="skeleton skeleton-block w-48 h-24"></div>
```

### Progress Bars & Radial Progress

```html
<div class="progress w-full">
  <div class="progress-bar bg-primary" style="width:70%"></div>
</div>
<div class="progress progress-sm">
  <div class="progress-bar bg-success" style="width:90%"></div>
</div>
<div class="radial-progress text-primary" style="--value:75">75%</div>
```

### Tooltips

```html
<div class="tooltip tooltip-top" data-tip="Top tooltip">Hover top</div>
<div class="tooltip tooltip-bottom" data-tip="Bottom">Hover bottom</div>
<div class="tooltip tooltip-left" data-tip="Left">Hover left</div>
<div class="tooltip tooltip-right" data-tip="Right">Hover right</div>
```

### Toast & Toast Stack

```html
<div class="toast">Default toast</div>
<div class="toast toast-top">Top toast</div>
<div class="toast toast-success">✅ Success</div>
<div class="toast toast-error">❌ Error</div>
```

### Tabs

```html
<div class="tabs">
  <a class="tab tab-active">Active</a>
  <a class="tab">Tab 2</a>
  <a class="tab" disabled>Disabled</a>
</div>
<div class="tabs tabs-pills">
  <a class="tab tab-active">Pill 1</a>
  <a class="tab">Pill 2</a>
</div>
```

### Breadcrumb

```html
<nav class="breadcrumb">
  <a>Home</a>
  <a>Category</a>
  <span>Current</span>
</nav>
```

### Pagination

```html
<div class="pagination">
  <span class="pagination-item disabled">«</span>
  <span class="pagination-item active">1</span>
  <span class="pagination-item">2</span>
  <span class="pagination-item">3</span>
  <span class="pagination-item">»</span>
</div>
```

### Accordion

```html
<div class="accordion">
  <div class="accordion-item">
    <button class="accordion-header">Section 1</button>
    <div class="accordion-body">Content 1</div>
  </div>
  <div class="accordion-item">
    <button class="accordion-header">Section 2</button>
    <div class="accordion-body">Content 2</div>
  </div>
</div>
```

### Collapse

```html
<div class="collapse">
  <input type="checkbox" class="collapse-toggle">
  <div class="collapse-header">Toggle me</div>
  <div class="collapse-body">Hidden content</div>
</div>
```

### Drawer

```html
<div class="drawer">
  <input id="drawer" type="checkbox" class="drawer-toggle">
  <div class="drawer-content">
    <label for="drawer" class="btn btn-primary">Open</label>
  </div>
  <div class="drawer-side">
    <label for="drawer" class="drawer-overlay"></label>
    <div class="drawer-menu">Sidebar content</div>
  </div>
</div>
```

### Dock

```html
<div class="dock">
  <div class="dock-item active">
    <svg><!-- icon --></svg>
    <span class="dock-label">Home</span>
  </div>
  <div class="dock-item">
    <svg><!-- icon --></svg>
    <span class="dock-label">Search</span>
  </div>
</div>
```

### Countdown

```html
<div class="countdown">
  <div class="countdown-value text-primary text-3xl font-bold">42</div>
  <div class="countdown-label text-xs">days</div>
</div>
```

### Diff

```html
<div class="diff">
  <div class="diff-item-1">Old content</div>
  <div class="diff-item-2">New content</div>
  <div class="diff-handle"></div>
</div>
```

### Indicator

```html
<div class="indicator">
  <div class="card p-4">Notifications</div>
  <span class="indicator-item badge badge-primary">3</span>
</div>
```

### Join (grouped buttons)

```html
<div class="join">
  <button class="btn btn-primary btn-sm">Left</button>
  <button class="btn btn-primary btn-sm">Center</button>
  <button class="btn btn-primary btn-sm">Right</button>
</div>
```

### Rating

```html
<div class="rating">
  <span class="rating-star active">★</span>
  <span class="rating-star active">★</span>
  <span class="rating-star">★</span>
  <span class="rating-star">★</span>
  <span class="rating-star">★</span>
</div>
```

### Swap

```html
<label class="swap swap-rotate text-2xl">
  <input type="checkbox">
  <span class="swap-on">😎</span>
  <span class="swap-off">😴</span>
</label>
```

### Stack

```html
<div class="stack" style="height:100px;">
  <div class="bg-primary text-white p-4 rounded-lg">Layer 1</div>
  <div class="bg-secondary text-white p-4 rounded-lg">Layer 2</div>
  <div class="bg-accent text-white p-4 rounded-lg">Layer 3</div>
</div>
```

### Status

```html
<span class="status status-primary"></span>
<span class="status status-success"></span>
<span class="status status-warning"></span>
<span class="status status-error"></span>
```

### Chat Bubbles

```html
<div class="chat chat-start">
  <div class="chat-avatar">A</div>
  <div class="chat-bubble">Hello!</div>
</div>
<div class="chat chat-end">
  <div class="chat-avatar">B</div>
  <div class="chat-bubble">Hi there!</div>
</div>
```

### Mockups

```html
<!-- Browser Mockup -->
<div class="mockup-browser">
  <div class="mockup-browser-toolbar">
    <div class="mockup-browser-dots">
      <span class="mockup-browser-dot"></span>
      <span class="mockup-browser-dot"></span>
      <span class="mockup-browser-dot"></span>
    </div>
    <div class="mockup-browser-url">https://super.css</div>
  </div>
  <div class="mockup-browser-body">Content</div>
</div>

<!-- Code Mockup -->
<div class="mockup-code">
  <pre class="mockup-code-line">const x = 42;</pre>
  <pre class="mockup-code-line mockup-code-highlight">console.log(x);</pre>
</div>

<!-- Phone Mockup -->
<div class="mockup-phone">
  <div class="mockup-phone-camera"></div>
  <div class="mockup-phone-screen">App content</div>
</div>

<!-- Window Mockup -->
<div class="mockup-window">
  <div class="mockup-window-header">Terminal</div>
  <div class="mockup-window-body">$ npm start</div>
</div>
```

### Marquee

```html
<div class="marquee">
  ✨ super.css — 108K+ utility classes, zero JS, zero build! ✨
</div>
```

### Timeline

```html
<ul class="timeline">
  <li class="timeline-item">
    <div class="timeline-marker"></div>
    <div class="timeline-content">Event 1</div>
  </li>
  <li class="timeline-item timeline-active">
    <div class="timeline-marker"></div>
    <div class="timeline-content">Event 2</div>
  </li>
</ul>
```

### Steps

```html
<ul class="steps">
  <li class="step step-active">Step 1</li>
  <li class="step">Step 2</li>
  <li class="step step-error">Step 3</li>
</ul>
```

### Stats

```html
<div class="stat">
  <div class="stat-label">Downloads</div>
  <div class="stat-value text-primary">1,234</div>
  <div class="stat-desc">↗︎ 12% increase</div>
</div>
```

### Menu

```html
<ul class="menu">
  <li class="menu-item menu-active"><a>Dashboard</a></li>
  <li class="menu-item"><a>Settings</a></li>
  <li class="menu-disabled"><a>Disabled</a></li>
</ul>
```

### Ribbon

```html
<div class="ribbon ribbon-primary">NEW</div>
<div class="ribbon ribbon-secondary ribbon-right">SALE</div>
```

### KBD (Keyboard)

```html
<kbd class="kbd">⌘</kbd>
<kbd class="kbd">K</kbd>
<kbd class="kbd">⌥</kbd>
<kbd class="kbd">⌫</kbd>
```

### Modal

```html
<input type="checkbox" id="my-modal" class="modal-toggle">
<label for="my-modal" class="btn">Open Modal</label>
<label for="my-modal" class="modal">
  <label class="modal-content">
    <h3 class="font-bold text-lg">Modal Title</h3>
    <p>Modal content here</p>
  </label>
</label>
```

### Dropdown

```html
<div class="dropdown">
  <label class="btn btn-primary">Dropdown</label>
  <div class="dropdown-menu">
    <a class="dropdown-item">Item 1</a>
    <a class="dropdown-item">Item 2</a>
  </div>
</div>
```

### Blob Shapes

```html
<div class="blob bg-primary text-white w-32 h-32 flex items-center justify-center">
  B
</div>
```

### Masonry Layout

```html
<div class="masonry masonry-cols-3 gap-4">
  <div class="masonry-item">Item 1</div>
  <div class="masonry-item">Item 2</div>
</div>
```

### Carousel

```html
<div class="carousel">
  <div class="carousel-item">Slide 1</div>
  <div class="carousel-item">Slide 2</div>
  <div class="carousel-item">Slide 3</div>
</div>
```

### Line Clamp

```html
<p class="line-clamp-2">Truncated to 2 lines...</p>
<p class="line-clamp-3">Truncated to 3 lines...</p>
```

### Hero

```html
<div class="hero min-h-64 bg-primary text-white">
  <div class="hero-content text-center">
    <h1 class="text-4xl font-900">Hero Title</h1>
    <p>Hero subtitle</p>
  </div>
</div>
```

### FAB (Floating Action Button)

```html
<button class="fab fab-primary">+</button>
<button class="fab fab-secondary fab-lg">✕</button>
```

### Filter

```html
<div class="filter">
  <button class="filter-btn active">All</button>
  <button class="filter-btn">Category</button>
</div>
```

### Text Rotate

```html
<div class="text-rotate text-2xl font-bold" data-words='["Developer","Designer","Creator"]'>
  I am a <span class="text-rotate-word text-primary">Developer</span>
</div>
```

### Validator

```html
<div class="validator">
  <input class="input" required pattern="[a-z]+">
  <span class="validator-hint">Enter lowercase letters only</span>
</div>
```

### Loading (Spinners)

```html
<div class="spinner"></div>
<div class="spinner spinner-lg spinner-secondary"></div>
<div class="loading-ring"></div>
<div class="loading-ring loading-ring-success loading-ring-lg"></div>
<div class="loading-dots"><span></span><span></span><span></span></div>
<div class="loading-bars"><span></span><span></span><span></span><span></span></div>
```

---

## 💎 RTX Ray Tracing Effects

Ray-traced style CSS effects using gradients, reflections, and env maps.

```html
<div class="rtx">Standard RTX</div>
<div class="rtx-gloss">Glossy shine</div>
<div class="rtx-chrome">Chrome finish</div>
<div class="rtx-chrome-text">Chrome text effect</div>
<div class="rtx-reflect">Reflection effect</div>
<div class="rtx-env-map">Environment map</div>
<div class="rtx-light">Light source</div>
<div class="rtx-specular">Specular highlight</div>
<div class="rtx-metal">Metallic finish</div>
<div class="rtx-rim-light">Rim lighting</div>
```

---

## ⚡ VFX Hover Effects

Kinetic hover effects for interactive elements.

```html
<div class="vfx-glow-hover">Glows on hover</div>
<div class="vfx-lift">Lifts on hover</div>
<div class="vfx-shimmer">Shimmer overlay</div>
<div class="vfx-color-shift">Shifts color</div>
<div class="vfx-rotate-hover">Rotates on hover</div>
<div class="vfx-skew-hover">Skews on hover</div>
<div class="vfx-bright-hover">Brightens</div>
<div class="vfx-saturate-hover">Saturates</div>
<div class="vfx-gray-hover">Turns grayscale</div>
<div class="vfx-hue-hover">Hue rotation</div>
<div class="vfx-drop-shadow-hover">Drop shadow</div>
<div class="vfx-outline-hover">Outline on hover</div>
<div class="vfx-blend-hover">Blend mode</div>
<div class="vfx-border-glow">Glowing border</div>
<div class="vfx-scale-glow">Scale + glow</div>
<div class="vfx-ripple">Ripple effect</div>
```

---

## 🧊 3D Effects

```html
<!-- Flip Card -->
<div class="flip-card" style="height:160px;">
  <div class="flip-card-inner">
    <div class="flip-card-front bg-primary text-white">Front</div>
    <div class="flip-card-back bg-secondary text-white">Back</div>
  </div>
</div>

<!-- Enhanced 3D Flip -->
<div class="flip-card-enhanced">
  <div class="flip-card-enhanced-inner">
    <div class="flip-card-enhanced-front">Hover → Flip</div>
    <div class="flip-card-enhanced-back">Back side!</div>
  </div>
</div>

<!-- 3D Card (perspective tilt) -->
<div class="perspective-3d">
  <div class="card-3d bg-primary text-white p-6">Hover me!</div>
</div>

<!-- Parallax -->
<div class="parallax parallax-mid bg-primary text-white p-8 rounded-lg">
  Parallax depth
</div>

<!-- Glassmorphism -->
<div class="glass p-6 rounded-xl">Frosted glass</div>

<!-- Holographic -->
<div class="holo p-4 rounded-lg">Holographic</div>

<!-- Neumorphism -->
<div class="neu p-4 rounded-lg">Neumorphic</div>

<!-- 3D Float Animation -->
<div class="animate-float-3d-enhanced bg-primary text-white w-20 h-20 rounded-xl">
  3D
</div>
```

---

## 🌈 Gradient Text & Backgrounds

### Gradient Backgrounds

```html
<div class="bg-gradient-fire text-white p-4">Fire</div>
<div class="bg-gradient-ocean text-white p-4">Ocean</div>
<div class="bg-gradient-forest text-white p-4">Forest</div>
<div class="bg-gradient-sunset text-white p-4">Sunset</div>
<div class="bg-gradient-ice p-4">Ice</div>
<div class="bg-gradient-midnight text-white p-4">Midnight</div>
<div class="bg-gradient-candy text-white p-4">Candy</div>
<div class="bg-gradient-neon text-white p-4">Neon</div>
```

### Gradient Text

```html
<span class="text-gradient-primary">Primary</span>
<span class="text-gradient-secondary">Secondary</span>
<span class="text-gradient-accent">Accent</span>
<span class="text-gradient-rainbow">Rainbow</span>
<span class="text-gradient-sunset">Sunset</span>
<span class="text-gradient-ocean">Ocean</span>
<span class="text-gradient-forest">Forest</span>
<span class="text-gradient-fire">Fire</span>
```

---

## 🔄 RTL Support

Full right-to-left support for Arabic, Hebrew, Persian, and other RTL languages. Add `dir="rtl"` or `rtl` class to any container.

```html
<html dir="rtl" data-theme="light">
<!-- Content automatically mirrors for RTL -->
```

---

## 🎞️ Animations (86+)

super.css includes 86 unique `@keyframes` animations. Add them with the `animate-` prefix:

| Animation Name | Class | Description |
|---------------|-------|-------------|
| `fade-in` | `animate-fade-in` | Fade in from transparent |
| `fade-out` | `animate-fade-out` | Fade out to transparent |
| `slide-up` | `animate-slide-up` | Slide up from below |
| `slide-down` | `animate-slide-down` | Slide down from above |
| `slide-left` | `animate-slide-left` | Slide left |
| `slide-right` | `animate-slide-right` | Slide right |
| `scale-in` | `animate-scale-in` | Scale from 0 to 1 |
| `scale-out` | `animate-scale-out` | Scale to 0 |
| `spin` | `animate-spin` | 360° rotation |
| `ping` | `animate-ping` | Ping radar effect |
| `pulse` | `animate-pulse` | Soft opacity pulse |
| `bounce` | `animate-bounce` | Vertical bounce |
| `shake` | `animate-shake` | Horizontal shake |
| `flip` | `animate-flip` | 3D Y-axis flip |
| `wiggle` | `animate-wiggle` | Gentle wiggle |
| `slide-up-fade` | `animate-slide-up-fade` | Slide up with fade |
| `slide-down-fade` | `animate-slide-down-fade` | Slide down with fade |
| `zoom-in` | `animate-zoom-in` | Zoom in from 0 |
| `zoom-out` | `animate-zoom-out` | Zoom out |
| `flash` | `animate-flash` | Quick flash |
| `head-shake` | `animate-head-shake` | Head shake |
| `jello` | `animate-jello` | Jello wobble |
| `heartbeat` | `animate-heartbeat` | Heart pulse |
| `roll-in` | `animate-roll-in` | Roll in from left |
| `roll-out` | `animate-roll-out` | Roll out to right |
| `light-speed-in` | `animate-light-speed-in` | Lightspeed entrance |
| `light-speed-out` | `animate-light-speed-out` | Lightspeed exit |
| `rotate-in` | `animate-rotate-in` | Rotate in |
| `rotate-out` | `animate-rotate-out` | Rotate out |
| `flip-in-x` | `animate-flip-in-x` | Flip in on X axis |
| `flip-in-y` | `animate-flip-in-y` | Flip in on Y axis |
| `flip-out-x` | `animate-flip-out-x` | Flip out on X axis |
| `flip-out-y` | `animate-flip-out-y` | Flip out on Y axis |
| `float-3d` | `animate-float-3d` | 3D floating |
| `float-slow` | `animate-float-slow` | Slow float up/down |
| `float-fast` | `animate-float-fast` | Fast float |
| `float` | `animate-float` | Gentle floating |
| `marquee` | `animate-marquee` | Scrolling marquee |
| `shimmer` | `animate-shimmer` | Shimmer sweep |
| `pulse-ring` | `animate-pulse-ring` | Ring pulse wave |
| `pulse-glow` | `animate-pulse-glow` | Glow pulse |
| `border-spin` | `animate-border-spin` | Spinning gradient border |
| `glitch` | `animate-glitch` | Glitch effect |
| `typewriter` | `animate-typewriter` | Typewriter typing |
| `blink` | `animate-blink` | Cursor blink |
| `tracking-in` | `animate-tracking-in` | Letter spacing expand |
| `text-pop-up` | `animate-text-pop-up` | Text pops up |
| `swirl-in` | `animate-swirl-in` | Swirl entrance |
| `vibrate` | `animate-vibrate` | Rapid vibration |
| `gradient-shift` | `animate-gradient-shift` | Gradient position shift |
| `holo-shift` | `animate-holo-shift` | Holographic shift |
| `morph` | `animate-morph` | Shape morphing |
| `bg-shift` | `animate-bg-shift` | Background position shift |
| `breathe` | `animate-breathe` | Gentle breathing scale |
| `drift` | `animate-drift` | Floating drift |
| `flicker` | `animate-flicker` | Light flicker |
| `neon-pulse` | `animate-neon-pulse` | Neon glow pulse |
| `rainbow-text` | `animate-rainbow-text` | Rainbow color cycling |
| `wave` | `animate-wave` | Hand wave |
| `spin-slow` | `animate-spin-slow` | Slow rotation |
| `spin-reverse` | `animate-spin-reverse` | Reverse rotation |
| `ping-large` | `animate-ping-large` | Large ping wave |
| `slide-loop` | `animate-slide-loop` | Looping slide |
| `slide-in-left` | `animate-slide-in-left` | Slide in from left |
| `slide-in-right` | `animate-slide-in-right` | Slide in from right |
| `slide-in-up` | `animate-slide-in-up` | Slide in from below |
| `bounce-in` | `animate-bounce-in` | Bounce in entrance |
| `flip-in` | `animate-flip-in` | Flip in entrance |
| `heart-beat` | `animate-heart-beat` | Heartbeat pulse |
| `glow-rotate` | `animate-glow-rotate` | Glow hue rotation |
| `jiggle` | `animate-jiggle` | Gentle jiggle |
| `wobble` | `animate-wobble` | Side-to-side wobble |
| `ripple` | `animate-ripple` | Ripple ring |
| `float-3d-enhanced` | `animate-float-3d-enhanced` | Enhanced 3D float |
| `tilt-3d` | `animate-tilt-3d` | 3D tilt |
| `rtx-shine` | `animate-rtx-shine` | Ray-traced shine |
| `toast-slide-in` | `animate-toast-slide-in` | Toast notification slide |
| `nav-spin` | `animate-nav-spin` | Nav spinner |
| `skeleton-loading` | `animate-skeleton` | Skeleton shimmer |
| `loading-dot` | — | Loading dots bounce |
| `loading-bar` | — | Loading bars scale |
| `text-rotate` | — | Text rotation animation |
| `btn-glow-spin` | — | Button glow spin |
| `typing-words` | — | Typing words cycle |
| `typing-blink` | — | Typing cursor blink |
| `vfx-shimmer` | — | VFX shimmer overlay |
| `vfx-ripple-effect` | — | VFX ripple wave |

---

## 🎭 Mask Shapes

CSS mask utilities for clipping elements into shapes.

```html
<div class="mask-circle bg-primary text-white w-16 h-16">C</div>
<div class="mask-squircle bg-secondary text-white w-16 h-16">S</div>
<div class="mask-hexagon bg-accent text-white w-16 h-16">H</div>
<div class="mask-star bg-warning text-white w-16 h-16">★</div>
<div class="mask-triangle bg-error text-white w-16 h-16">△</div>
<div class="mask-heart bg-red-500 text-white w-16 h-16">♥</div>
<div class="mask-diamond bg-success text-white w-16 h-16">◇</div>
```

---

## 📐 Logical Properties

CSS logical properties for better internationalization support using `inset-`, `margin-inline-`, `padding-block-`, etc.

```html
<div class="inset-0 margin-inline-auto padding-block-4">Logical spacing</div>
```

---

## 📦 Container Queries

super.css supports container query utilities for responsive component-driven layouts.

```html
<div class="@container">
  <div class="@lg:p-4 @md:text-lg">Responds to container size</div>
</div>
```

---

## 🖌️ Custom Scrollbar

Custom scrollbar styling with thin, colored, and rounded variants.

```html
<div class="scrollbar-thin scrollbar-rounded scrollbar-primary">
  Scrollable content
</div>
```

---

## 📊 Statistics

| Metric | Value |
|--------|-------|
| Total Utility Classes | 108,000+ |
| File Size | 6.7MB |
| Lines of CSS | 130,563 |
| Unique `@keyframes` Animations | 86 |
| Built-in Themes | 38 |
| Responsive Breakpoints | 5 (sm, md, lg, xl, 2xl) |
| State Variants | 14 |
| Color Palette Shades | 22 colors × 10 shades (220+ variables) |
| Mask Shapes | 7 |
| CSS Custom Properties | 200+ |

---

## 🗂️ Project Structure

```
css-local-library/
├── super.css          # The full framework (~130K lines, 6.7MB)
├── index.html         # Feature showcase & demo page
├── playground.html    # Interactive playground for testing classes
├── pages/             # Additional page examples
└── README.md          # This file
```

---

## 🔧 Browser Support

| Browser | Support |
|---------|---------|
| Chrome 90+ | ✅ Full |
| Firefox 88+ | ✅ Full |
| Safari 14+ | ✅ Full |
| Edge 90+ | ✅ Full |
| Opera 76+ | ✅ Full |
| Chrome Android | ✅ Full |
| Safari iOS 14+ | ✅ Full |

The framework uses modern CSS features including CSS Custom Properties (variables), `backdrop-filter`, `color-mix()`, `aspect-ratio`, `@container`, and CSS masks. It gracefully degrades in older browsers.

---

## 📝 License

MIT License — free for personal and commercial use.

---

*super.css — Designed to be the last CSS framework you'll ever need. ✨*
