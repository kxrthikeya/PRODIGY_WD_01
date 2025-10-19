# PRODIGY_WD_01

A minimal demo showcasing a dynamic, professional navbar with scrollspy, responsive hamburger menu, section-based theming, and smooth fade-in animations.

## Features
- Dynamic navbar background and accent color per section.
- Scrollspy that highlights the active nav link.
- Shrinkable navbar when scrolling.
- Responsive hamburger menu for small screens.
- Smooth section fade-in on scroll.

## Files
- [index.html](index.html)
- [README.md](README.md)

## Key implementation points
- Navbar DOM element: [`navbar`](index.html)
- Navigation links and highlight logic: [`links`](index.html)
- Mobile menu element: [`hamburger`](index.html) and [`navLinks`](index.html)
- Sections and fade-in logic: [`sections`](index.html)
- Section theming data object: [`sectionData`](index.html)

## How to run
1. Open the demo in your browser by opening [index.html](index.html).
   - In the devcontainer you can run:
     ```
     $BROWSER file://$[index.html](http://_vscodecontentref_/0)
     ```
2. Scroll the page or click nav links to see the dynamic behaviors.

## Notes for development
- Styling and variables live in the <style> block inside [index.html](index.html).
- Interactive behavior is implemented by the inline script in [index.html](index.html); modify the variables listed above to adjust behavior or theming.

## License
Simple demo — adapt and reuse as needed.
