# Figma Slides Embed with Custom Navigation

Custom wrappers for Figma slide embeds that add navigation arrows and repositionable preview panels.

## Files

- **`figma-slides-embed.html`** - Full-featured version with preview panel (right side or bottom)
- **`figma-slides-simple.html`** - Minimal version with arrows and dot indicators at bottom

## Features

- Navigation arrows overlaid on the slides
- Keyboard navigation (← → arrow keys)
- Slide counter display
- Preview panel (right side or bottom position)
- Mobile-friendly responsive design

## Setup Instructions

### 1. Get Your Slide Node IDs

Each slide in Figma has a unique node ID. To find them:

1. Open your Figma file
2. Click on each slide in the left panel
3. Look at the URL - it will show something like `?node-id=2001-12`
4. The `2001-12` part is your node ID

### 2. Update the Configuration

In `figma-slides-embed.html`, update the `slideConfig` object:

```javascript
const slideConfig = {
  baseUrl: 'https://embed.figma.com/slides/YOUR_FILE_ID/Your-File-Name',
  slides: [
    { nodeId: '2001-12', title: 'Slide 1 Title' },
    { nodeId: '2001-13', title: 'Slide 2 Title' },
    // Add all your slides...
  ]
};
```

In `figma-slides-simple.html`, update the `slides` array:

```javascript
const slides = [
  '2001-12', // Slide 1
  '2001-13', // Slide 2
  // Add all your node IDs...
];
```

### 3. Change Preview Panel Position

In `figma-slides-embed.html`, you can switch between:

**Right Side (default):**
```css
.viewer-container {
  display: flex;
  flex-direction: row;
}
```

**Bottom:**
```css
.viewer-container {
  display: flex;
  flex-direction: column;
}
```

Also uncomment the corresponding `.slide-previews` and `.preview-list` styles for bottom layout (marked in the CSS comments).

## Embedding in Your Portfolio

### Option 1: Direct HTML
Copy the entire HTML file content into your portfolio page.

### Option 2: Iframe
Host the HTML file and embed it:
```html
<iframe src="figma-slides-embed.html" width="100%" height="750" frameborder="0"></iframe>
```

### Option 3: Extract Components
Copy just the CSS and JavaScript into your existing portfolio and adapt the HTML structure.

## Customization

### Arrow Button Styles
```css
.nav-arrow {
  background: rgba(255, 255, 255, 0.9);  /* Arrow background */
  width: 50px;                            /* Arrow size */
  height: 50px;
}
```

### Hide Figma's Built-in UI
Add `&hide-ui=1` to the embed URL to remove Figma's default controls:
```
?node-id=2001-12&embed-host=share&hide-ui=1
```

### Slide Counter Position
Modify `.slide-counter` CSS to reposition the "1 / 7" counter.

## Notes

- The navigation works by changing the iframe `src` attribute to load different slides
- Due to browser security, you cannot directly control the Figma embed via JavaScript messages
- Each slide change triggers a new iframe load, so there may be a brief loading moment
