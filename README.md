# Chauhan Properties - Real Estate & NGO Website

A modern, elegant, and fully responsive website for Chauhan Properties - combining premium real estate services with meaningful charitable work.

## 🌟 Features

### Core Sections
1. **Hero Section**
   - Stunning full-screen hero with background image
   - Animated headline and call-to-action buttons
   - Smooth scroll indicator

2. **Statistics Counter**
   - Animated counters showing company achievements
   - Intersection Observer API for scroll-triggered animations

3. **About Us**
   - Company story, mission, and vision
   - Trust indicators (certified, transparent, trusted)
   - Information about NGO integration

4. **Services Section**
   - 6 comprehensive service cards
   - Featured "Most Popular" service highlight
   - Detailed service features with checkmarks
   - Interactive hover effects
   - Services include: Property Buying, Selling, Rental, Commercial Real Estate, Valuation, and Legal Advisory

5. **Why Choose Us**
   - 5 numbered reasons with detailed explanations
   - Client satisfaction statistics (98% rate)
   - Award badges (Industry Leader, Certified Experts, Award Winning)
   - Premium imagery with overlays

6. **Gallery Section**
   - Masonry-style property showcase
   - Interactive image grid with various sizes
   - Hover effects with property type descriptions
   - Call-to-action for inquiries

7. **NGO & Charity**
   - Dedicated section for charitable initiatives
   - Wedding support programs
   - Food distribution drives
   - Education and shelter assistance
   - QR code donation feature

8. **Testimonials**
   - Auto-rotating testimonial slider
   - 5-star ratings from happy clients
   - Manual navigation with dots

9. **Contact Section**
   - Modern contact form with validation
   - Expanded subject options (8 categories)
   - Contact details (address, phone, email, hours)
   - Google Maps integration
   - Social media links

10. **Footer**
    - Quick links and services
    - Contact information
    - Social media integration

### Interactive Features
- **Floating Chat Button** - Quick access to contact form
- **Gallery Interactions** - Clickable images with smooth transitions
- **Smooth Scrolling** - Enhanced navigation experience
- **Active Navigation** - Auto-highlight current section
- **Mobile Menu** - Responsive hamburger navigation
- **Form Validation** - Real-time form validation with 8 service categories
- **Donation Modal** - QR code for easy donations
- **Scroll Animations** - Fade-in and slide effects on scroll
- **Service Card Animations** - Staggered reveal on scroll
- **Why Choose Us Animations** - Slide-in numbered points
- **Lazy Loading** - Optimized image loading
- **Hover Effects** - Interactive cards and badges throughout

## 🎨 Design Highlights

### Color Palette
- **Primary:** Deep Navy Blue (#1a365d)
- **Secondary:** Gold (#d4af37)
- **Accent:** Darker Gold (#c9a02c)
- **Dark:** Darker Navy (#0f1c2e)
- **Light:** Off White (#f8f9fa)

### Typography
- **Font Family:** Poppins (Google Fonts)
- **Weights:** 300 (Light), 400 (Regular), 500 (Medium), 600 (Semi-Bold), 700 (Bold)

### Design Principles
- Clean and minimalist layouts
- Luxury aesthetic with gold accents
- Professional yet compassionate tone
- High-end visual hierarchy
- Smooth animations and transitions

## 📱 Responsive Design

The website is fully responsive and optimized for:
- **Desktop** (1200px+)
- **Laptop** (1024px - 1199px)
- **Tablet** (768px - 1023px)
- **Mobile** (320px - 767px)

### Mobile Features
- Hamburger navigation menu
- Stacked layouts for better readability
- Touch-friendly buttons and links
- Optimized images and performance

## 🚀 Technologies Used

- **HTML5** - Semantic markup
- **CSS3** - Modern styling (Grid, Flexbox, Animations)
- **JavaScript (ES6+)** - Interactive features
- **Font Awesome** - Icon library
- **Google Fonts** - Typography
- **Unsplash** - High-quality images

## 📋 File Structure

```
pro/
├── index.html          # Main HTML file
├── styles.css          # All CSS styles
├── script.js           # JavaScript functionality
└── README.md          # Project documentation
```

## 🔧 Installation & Setup

1. **Clone or Download** the project files
2. **Place files** in your XAMPP htdocs directory (or any web server)
3. **Open in browser**: `http://localhost/pro/`

No build process or dependencies required - just open and run!

## ✨ Key Functionalities

### 1. Navigation
- Fixed navbar with scroll effects
- Active link highlighting  
- Smooth scroll to sections
- Mobile-responsive hamburger menu
- Auto-hide on scroll down, show on scroll up

### 2. Service Showcasing
- 6 detailed service cards with features
- Featured service highlighting
- Interactive hover animations
- "Learn More" links to contact

### 3. Why Choose Us
- 5 numbered value propositions
- Interactive hover effects
- Client satisfaction statistics
- Award badge display

### 4. Gallery Section
- Masonry-style grid layout
- Variable image sizes (large, tall, normal)
- Click-to-contact functionality
- Smooth hover overlays with descriptions

### 5. Form Validation
- Name validation
- Email format check
- Phone number validation (10-digit Indian format)
- 8 service category options
- Required field checks
- Success/error notifications with animations

### 6. Testimonial Slider
- Auto-rotation every 5 seconds
- Manual navigation with dots
- Smooth fade transitions
- Keyboard accessible

### 7. Stats Animation
- Counter animation on scroll
- Intersection Observer API
- Smooth number increments

### 8. Multiple Scroll Animations
- Service cards: Staggered fade-in from bottom
- Why Choose items: Slide-in from left
- Sections: Fade-in on scroll
- Gallery items: Scale and overlay effects

## 🎯 SEO Optimizations

- Semantic HTML5 tags
- Meta descriptions and keywords
- Proper heading hierarchy (h1, h2, h3)
- Alt text for all images
- Clean URL structure
- Fast loading times

## ♿ Accessibility Features

- Keyboard navigation support
- ARIA labels and roles
- High contrast ratios
- Focus indicators
- Responsive text sizing
- Screen reader friendly

## 🌐 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 📞 Contact Information

**Address:** Near by Om Shanti Retreat Centre, Bilaspur Road, Bhora Kalan

**Phone:** +91 98137 01041

**Email:** info@chauhanproperties.com

**Hours:** Mon - Sat: 9:00 AM - 7:00 PM

## 🎨 Customization Guide

### Changing Colors
Edit CSS variables in `styles.css`:
```css
:root {
    --primary-color: #1a365d;
    --secondary-color: #d4af37;
    /* ... modify as needed */
}
```

### Adding Gallery Items
Add new gallery items in `index.html`:
```html
<div class="gallery-item">
    <img src="your-image.jpg" alt="Description">
    <div class="gallery-overlay">
        <h3>Title</h3>
        <p>Description</p>
    </div>
</div>
```

### Adding Services
Add new service cards in the services section:
```html
<div class="service-card">
    <div class="service-icon">
        <i class="fas fa-icon-name"></i>
    </div>
    <h3>Service Name</h3>
    <p>Description</p>
    <ul class="service-features">
        <li><i class="fas fa-check"></i> Feature 1</li>
    </ul>
    <a href="#contact" class="service-link">Learn More</a>
</div>
```

### Updating Images
Replace Unsplash URLs with your own images:
- Hero background
- Property images
- NGO section images
- About section images

## 🔒 Security Considerations

For production deployment:
- Implement server-side form validation
- Add CSRF protection
- Sanitize user inputs
- Use HTTPS
- Implement rate limiting
- Add reCAPTCHA for forms

## 📈 Performance Tips

- Optimize images (use WebP format)
- Enable browser caching
- Minify CSS/JS files
- Use CDN for libraries
- Implement lazy loading (already included)
- Enable Gzip compression

## 🤝 Contributing

This is a demo project. For customization:
1. Modify content in `index.html`
2. Adjust styles in `styles.css`
3. Add features in `script.js`

## 📄 License

This project is created for demonstration purposes.

## 🙏 Credits

- **Images:** Unsplash (royalty-free)
- **Icons:** Font Awesome
- **Fonts:** Google Fonts
- **Design:** Modern Web Design Principles

## 💡 Future Enhancements

Potential features to add:
- Backend integration (PHP/Node.js)
- Database for properties
- User authentication
- Admin panel
- Property search functionality
- Virtual tours
- WhatsApp integration
- Email notifications
- Payment gateway for donations
- Blog section
- Multi-language support

## 🐛 Known Issues

None at this time. Please report any bugs you encounter.

## 📝 Version History

**v2.0.0** (Current - Enhanced Edition)
- ✨ NEW: Services Section with 6 detailed service cards
- ✨ NEW: Why Choose Us section with 5 value propositions
- ✨ NEW: Masonry-style Gallery with interactive overlays
- 🔄 Improved navigation structure
- 🔄 Enhanced animations (service cards, why items)
- 🔄 Expanded contact form with 8 service categories
- 🎨 Better visual hierarchy and user engagement
- ⚡ Optimized performance and interactions
- 📱 Fully responsive across all sections

**v1.0.0**
- Initial release
- Basic property listings with filters
- All core features implemented
- Fully responsive design
- Cross-browser compatible

---

**Built with ❤️ for Chauhan Properties**

*Building Dreams, Changing Lives*

