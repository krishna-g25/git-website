# WARP.md

This file provides guidance to WARP (warp.dev) when working with code in this repository.

## Project Overview

This is a static HTML/CSS/JavaScript website showcasing Git version control system. It's a pure frontend project with no build process, dependencies, or backend components.

## Development Commands

### Running the Website

Since this is a static site, simply open `index.html` in a browser. For live development with hot reload:

**Using Python (if available):**
```bash
python -m http.server 8000
```
Then navigate to `http://localhost:8000`

**Using Node.js (if available):**
```bash
npx serve
```

**Using VS Code:**
Install the "Live Server" extension and right-click on `index.html` → "Open with Live Server"

### Version Control

Standard Git commands apply. The project tracks:
- HTML, CSS, and JavaScript files
- README and documentation
- `.gitignore` configuration

## Code Architecture

### Technology Stack
- **Pure vanilla JavaScript** (ES6+) - no frameworks or libraries
- **CSS3** with CSS custom properties (CSS variables) for theming
- **HTML5** semantic markup
- **Zero build process** - no compilation, bundling, or transpilation needed

### File Structure
```
css/
  styles.css      # All styles including responsive design
js/
  script.js       # All interactive functionality
index.html        # Single-page application structure
```

### CSS Architecture

**CSS Variables** define the complete theme in `css/styles.css` (lines 8-17):
- `--primary-color: #f05032` (Git orange)
- `--secondary-color: #362701` (dark brown)
- `--text-color`, `--light-bg`, `--dark-bg`, `--white`
- `--border-radius`, `--transition`

All colors and spacing should reference these variables for consistency.

**Layout approach:**
- CSS Grid for multi-column layouts (feature cards, command cards)
- Flexbox for navigation and button groups
- Mobile-first responsive design with `@media (max-width: 768px)` breakpoint
- Sticky navigation header with `position: sticky`

### JavaScript Architecture

All JavaScript is contained in a single DOMContentLoaded event listener (`js/script.js`). The code is organized into distinct functional blocks:

1. **Smooth Scrolling Navigation** (lines 3-19): Intercepts anchor link clicks for smooth scrolling behavior

2. **Active Navigation State** (lines 21-42): Uses scroll position to highlight the current section in navigation

3. **Button Event Handlers** (lines 44-64): Primary button shows download alert, secondary button scrolls to documentation

4. **Scroll Animations** (lines 66-84): Intersection Observer API adds fade-in effects when elements enter viewport

5. **Terminal Typing Effect** (lines 86-94): Sequential opacity animation for terminal commands

6. **Copy-to-Clipboard** (lines 96-133): Click command cards to copy Git commands with visual feedback and tooltip

7. **Scroll-to-Top Button** (lines 135-181): Fixed button that appears after scrolling 300px down

### HTML Structure

Single-page layout with semantic sections:
- `<header>` with sticky navigation
- `<main>` containing five sections: hero, features, getting-started, documentation, community
- `<footer>` with links
- Each section has an `id` attribute for anchor navigation

### Key Design Patterns

**No external dependencies:** All functionality is self-contained. Avoid suggesting npm packages, CDN imports, or frameworks.

**Progressive enhancement:** JavaScript enhances the experience but the site is functional without it (static content is readable).

**CSS animations:** Use CSS transitions and keyframes (`@keyframes fadeInUp`) rather than JavaScript animation libraries.

**Event delegation:** While not currently used extensively, new interactive features should consider event delegation for dynamically added elements.

## Making Changes

### Adding New Sections
1. Add semantic HTML section with unique `id` in `index.html`
2. Add corresponding nav link in the navigation menu
3. Style the section in `css/styles.css` (follow existing section patterns)
4. No JavaScript changes needed for navigation - smooth scrolling works automatically

### Modifying Styles
- Always use CSS variables for colors and common values
- Follow the existing naming convention: `.section-name` for sections, `.component-card` for repeated elements
- Maintain mobile-responsive grid layouts with `grid-template-columns: repeat(auto-fit, minmax(XXXpx, 1fr))`
- Test responsive behavior at 768px breakpoint

### Adding Interactivity
- Add event listeners within the existing DOMContentLoaded handler in `js/script.js`
- Use `querySelector` and `querySelectorAll` for DOM selection
- Follow existing patterns for animations (CSS transitions + class toggling)
- Clipboard API is used for copy functionality - ensure HTTPS for production use

### Styling Conventions
- BEM-like naming: `.component-element` (e.g., `.terminal-header`, `.terminal-button`)
- Utility classes are not used - each component is fully styled
- Hover states use `transform` and `box-shadow` for depth effects
- Animation timing: `0.3s ease` for transitions, `0.5s-1s` for keyframe animations

## Browser Compatibility

Modern browsers only (ES6+ JavaScript, CSS Grid, Flexbox, Intersection Observer API, Clipboard API). No polyfills or fallbacks are included.

## Testing

No automated testing framework. Manual testing should verify:
- Responsive layout at mobile (< 768px), tablet, and desktop sizes
- Smooth scrolling functionality in all major browsers
- Copy-to-clipboard works (requires HTTPS in production)
- All animations and transitions work smoothly
- Scroll-to-top button appears/disappears correctly
