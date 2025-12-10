# Git Website

A modern, responsive website showcasing Git version control system with interactive features and clean design.

## Features

- **Responsive Design**: Fully responsive layout that works on desktop, tablet, and mobile devices
- **Smooth Scrolling**: Seamless navigation between sections
- **Interactive Elements**: 
  - Click-to-copy command cards
  - Scroll-to-top button
  - Active navigation highlighting
  - Fade-in animations on scroll
- **Modern UI**: Clean, professional design with Git's official color scheme
- **Performance Optimized**: Lightweight code with CSS animations

## Project Structure

```
git-website/
├── index.html          # Main HTML file
├── css/
│   └── styles.css     # Stylesheet with responsive design
├── js/
│   └── script.js      # JavaScript for interactivity
└── README.md          # Project documentation
```

## Technologies Used

- HTML5
- CSS3 (with CSS Grid and Flexbox)
- Vanilla JavaScript (ES6+)
- No external dependencies or frameworks

## Features Breakdown

### Sections

1. **Hero Section**: Eye-catching header with call-to-action buttons
2. **Features Section**: Grid layout showcasing Git's key features
3. **Getting Started**: Terminal-style command examples
4. **Documentation**: Popular Git commands with descriptions
5. **Community**: Statistics about Git's global usage
6. **Footer**: Links and copyright information

### Interactive JavaScript Features

- Smooth scroll navigation
- Active link highlighting based on scroll position
- Copy-to-clipboard for Git commands
- Scroll-to-top button (appears after scrolling down)
- Terminal typing animation effect
- Intersection Observer for scroll animations

## Getting Started

### Prerequisites

- A modern web browser (Chrome, Firefox, Safari, Edge)
- Basic understanding of HTML/CSS/JavaScript (for modifications)

### Installation

1. Clone or download this repository
2. Open `index.html` in your web browser
3. That's it! No build process or dependencies required

### Local Development

Simply open `index.html` in your browser. For live reloading during development, you can use:

- **VS Code**: Use the "Live Server" extension
- **Python**: Run `python -m http.server 8000` in the project directory
- **Node.js**: Use `npx serve` or install any simple HTTP server

## Customization

### Colors

The color scheme is defined in CSS custom properties in `css/styles.css`:

```css
:root {
    --primary-color: #f05032;    /* Git orange */
    --secondary-color: #362701;  /* Dark brown */
    --text-color: #333;
    --light-bg: #f9f9f9;
    --dark-bg: #2c2c2c;
}
```

### Content

- Edit `index.html` to modify text content and structure
- Update `css/styles.css` to change styling and layout
- Modify `js/script.js` to add or change interactive features

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance

- No external dependencies
- Optimized CSS with minimal selectors
- Vanilla JavaScript (no heavy frameworks)
- Lazy loading images (if added)

## Future Enhancements

Potential features to add:

- [ ] Dark mode toggle
- [ ] Search functionality for commands
- [ ] Interactive Git command playground
- [ ] More detailed documentation pages
- [ ] Blog section for Git tips and tricks
- [ ] Animated Git workflow diagrams

## Contributing

Feel free to fork this project and submit pull requests for any improvements.

## License

This project is open source and available under the MIT License.

## Acknowledgments

- Inspired by the official Git website
- Color scheme based on Git's branding
- Icons and emojis for visual enhancement

## Contact

For questions or suggestions, please open an issue in the repository.

---

**Note**: This is a demonstration/educational project and is not affiliated with the official Git project.
