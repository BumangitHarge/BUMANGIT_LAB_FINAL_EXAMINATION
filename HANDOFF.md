## Project Overview
This is a static HTML/CSS/JavaScript website, an e-commerce site selling PC parts and pre-built PCs. The site targets students, gamers, and professionals.

## Layout Selection

### Overall Structure
The website uses a single-page layout for the home page (`index.html`) with the following sections:
- **Header**: Fixed navigation bar with logo, menu, cart, and mobile hamburger menu
- **Main Content**: 
  - Welcome section
  - Featured PC Builds (grid layout)
  - Product Categories (horizontal scrolling rows)
- **Footer**: Simple copyright notice

### Layout Decisions

#### Header Layout
- **Fixed positioning**: Stays at the top during scrolling for easy navigation
- **Responsive design**: Hamburger menu for mobile devices
- **Elements**: Logo (image + text), navigation links, cart status, hamburger toggle

#### Main Content Layout
- **Welcome Section**: Centered text introduction
- **Featured Builds**: CSS Grid layout (3 columns on desktop, responsive)
  - Each card contains: image, title, description, specs list, price, buy/add to cart buttons
- **Categories Section**: 
  - Vertical stacking of category rows
  - Each category has a title and horizontal product row
  - Products displayed in horizontal scrollable container with slider controls on desktop
  - Mobile: Stacked vertically

#### Footer Layout
- Simple centered text
- Minimal design to avoid distraction

### Styling Choices
- **Color Scheme**: Dark blue gradient background (#081b29 to #1a365d) with white text
- **Typography**: Poppins font family
- **Responsive**: Mobile-first approach with breakpoints
- **Interactive Elements**: Hover effects, smooth scrolling, notifications

### Key Features Implemented
- Cart functionality with localStorage
- Product sliders for categories (desktop only)
- Back-to-top button
- Mobile menu toggle
- Buy now / Add to cart buttons with notifications

### Files Structure
```
index.html          # Main home page
css/style.css       # All styles
images/             # Product and logo images
[Other pages: buildapc.html, upgrademypc.html, etc.]
```

### Browser Compatibility
- Modern browsers with CSS Grid and Flexbox support
- Mobile responsive
