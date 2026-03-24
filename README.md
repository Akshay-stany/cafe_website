# Brew Haven - Modern Café Website

A beautiful, responsive, and modern website for an artisan coffee café called "Brew Haven". Built with HTML5, CSS3, and vanilla JavaScript for optimal performance and user experience.

## Features

### 🎨 Design
- **Warm & Inviting**: Earthy color palette with browns, beiges, and creams
- **Modern Aesthetic**: Clean, minimal design with Instagram-worthy visual appeal
- **Responsive**: Fully mobile-friendly with breakpoints for all device sizes
- **Smooth Animations**: Subtle transitions and hover effects throughout

### 📱 Responsive Design
- Desktop optimized (1200px max-width container)
- Tablet friendly (768px breakpoint)
- Mobile optimized (480px breakpoint)
- Touch-friendly buttons and navigation

### ✨ Sections Included

1. **Navigation Bar**
   - Sticky header with logo
   - Smooth scroll navigation links
   - Mobile hamburger menu with animation
   - Active link highlighting

2. **Hero Section**
   - Eye-catching banner with gradient background
   - Compelling tagline
   - Call-to-action buttons (Explore Menu, Visit Us)
   - Animated entrance

3. **About Us**
   - Café story and mission
   - Three feature cards highlighting values:
     - Sustainable sourcing
     - Expert baristas
     - Community focus

4. **Menu Section**
   - Four categories: Coffee, Tea, Snacks, Desserts
   - 24 items total with descriptions and prices
   - Hover effects on menu items
   - Responsive grid layout

5. **Gallery**
   - 6 visual gallery items
   - Beautiful gradient overlays representing different aspects
   - Hover zoom effect

6. **Contact Section**
   - Address, phone, email, and hours
   - Contact form with validation
   - Success message feedback
   - Responsive two-column layout

7. **Footer**
   - Social media links (Facebook, Instagram, Twitter, TikTok)
   - Quick navigation links
   - About section
   - Copyright and attribution

### 🚀 Interactive Features

- **Smooth Scrolling**: Click navigation links for smooth page scroll
- **Mobile Menu**: Hamburger menu with animated icon transformation
- **Form Validation**: Real-time validation and success feedback
- **Scroll Animations**: Elements fade in as they come into view
- **Parallax Effect**: Subtle desktop parallax on hero section
- **Ripple Button Effect**: Modern ripple animation on button clicks
- **Active Link Highlighting**: Navigation updates based on scroll position

### 🎯 Color Scheme

- **Primary Brown**: `#6F4E37` (Deep, warm)
- **Secondary Brown**: `#8B6F47` (Rich)
- **Light Brown**: `#A0826D` (Soft)
- **Beige**: `#D4A574` (Accent)
- **Cream**: `#F5F1EE` (Background)
- **Accent**: `#C9914F` (Calls-to-action)

### 📂 File Structure

```
LocalRepo/
├── index.html      # Main HTML structure
├── style.css       # Responsive styling with animations
├── script.js       # JavaScript interactivity
└── README.md       # This file
```

## Getting Started

### Installation

1. Clone or download the repository
2. Open `index.html` in your web browser
3. No build process or dependencies required!

### Browser Support

- Chrome/Edge (Latest)
- Firefox (Latest)
- Safari (Latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

### Change Café Information

Edit these sections in `index.html`:

**Address**: Look for "123 Coffee Street" in the Contact section
**Phone**: Change the phone number in info-card with `tel:` link
**Email**: Update "info@brewhaven.com" with your email
**Hours**: Modify opening hours in the Contact section

### Update Menu Items

Menu items are in the "Menu Section" of `index.html`. Each item follows this structure:

```html
<div class="menu-item">
    <div class="item-header">
        <span class="item-name">Item Name</span>
        <span class="item-price">$0.00</span>
    </div>
    <p class="item-description">Description here</p>
</div>
```

### Customize Colors

All colors are defined as CSS variables at the top of `style.css`:

```css
:root {
    --primary-brown: #6F4E37;
    --secondary-brown: #8B6F47;
    /* ... more colors ... */
}
```

### Add Social Media Links

Update the social links in the footer:

```html
<a href="https://facebook.com/brewhaven" class="social-icon">
    <i class="fab fa-facebook-f"></i>
</a>
```

### Add Gallery Images

Replace placeholder gallery items with actual images:

```html
<div class="gallery-item">
    <img src="your-image.jpg" alt="Description" class="gallery-image">
    <h3>Caption</h3>
</div>
```

## Performance

- **No external dependencies**: Uses Font Awesome CDN for icons only
- **Optimized CSS**: Single stylesheet with media queries
- **Vanilla JavaScript**: No framework overhead
- **Fast loading**: Minimal file sizes and efficient code
- **Accessible**: Semantic HTML and inclusive design

## SEO Optimization

- Semantic HTML5 structure
- Descriptive title and meta tags
- Proper heading hierarchy
- Alt text ready for images
- Mobile-friendly viewport settings

## Future Enhancements (Optional)

1. **Google Maps Integration**: Add embedded map in Contact section
2. **Online Ordering**: Connect to payment gateway
3. **Image Optimization**: Replace placeholder gradients with real photos
4. **Backend Forms**: Connect contact form to email service
5. **Blog Section**: Add café news and updates
6. **Menu PDF**: Downloadable full menu
7. **Reservation System**: Online booking
8. **Testimonials**: Customer reviews section

## Accessibility Features

- Semantic HTML structure
- ARIA-ready
- Keyboard navigation support
- Color contrast compliance
- Focus states for interactive elements
- Mobile-friendly touch targets (44px minimum)

## License

This template is free to use for personal and commercial projects.

## Credits

- Icons: [Font Awesome](https://fontawesome.com)
- Designed for modern café businesses
- Created with ❤️ for coffee lovers

---

**Brew Haven** - Your cozy sanctuary for exceptional coffee and authentic connections ☕
