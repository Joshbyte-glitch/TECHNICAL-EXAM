# HTML/CSS Webpage from PSD Design

## Project Overview
This project converts the "The SIMPLE DESIGN" PSD layout into a fully responsive HTML/CSS webpage using Bootstrap 5.

## Project Structure
```
TECHNICAL EXAM/
├── index.html          # Main HTML file
├── styles.css          # Custom CSS styles
├── images/             # Images folder (extract from PSD)
│   ├── banner-hero.jpg     # Main hero banner image
│   ├── banner-1.jpg        # First design card image
│   └── banner-2.jpg        # Second design card image
└── README.md           # This file
```

## How to Extract Images from PSD File

Since we're using only HTML/CSS without additional tools, follow these steps to extract the images:

### Option 1: Using Adobe Photoshop (Recommended)
1. Open `html_css_layout.psd` in Photoshop
2. Export each image layer:
   - **Hero Banner**: Look for the image in the hero section (right side of the hero)
     - Go to File → Export As → Save as `banner-hero.jpg` in the images folder
   - **Card Image 1**: The image showing ammunition/bullets
     - Save as `banner-1.jpg` in the images folder
   - **Card Image 2**: The image showing a gun/weapon
     - Save as `banner-2.jpg` in the images folder

### Option 2: Using Online PSD Viewer
1. Go to https://www.photopea.com/ or https://psdonline.com/
2. Upload the `html_css_layout.psd` file
3. Export each layer or image as JPG format
4. Save images to the images folder with the filenames mentioned above

### Option 3: Using GIMP (Free Alternative)
1. Download and install GIMP: https://www.gimp.org/
2. Open the PSD file in GIMP
3. Export each layer as JPG using File → Export As
4. Save to the images folder

## Image Specifications
- **banner-hero.jpg**: Hero section banner (Recommended: 1200x400px or wider)
- **banner-1.jpg**: First card image (Recommended: 600x400px)
- **banner-2.jpg**: Second card image (Recommended: 600x400px)

## Key Features
✅ Fully responsive design (mobile, tablet, desktop)
✅ Built with Bootstrap 5 framework
✅ Clean, semantic HTML structure
✅ Modern CSS with gradients and transitions
✅ Mobile-first approach
✅ Smooth hover effects on buttons and cards
✅ Optimized for all screen sizes

## Color Scheme
- **Primary Green**: #b8d800 (SIMPLE - logo, buttons, accents)
- **Secondary**: #a0c600 (gradient accent)
- **Dark**: #1a1a1a (navigation, footer)
- **Light**: #f9f9f9 (section backgrounds)
- **Text**: #666 (body text)
- **Gray**: #999 (secondary text)

## Typography
- **Font Family**: Arial, sans-serif
- **Logo Font Size**: 28px (desktop)
- **Section Titles**: 28px, bold, uppercase
- **Body Text**: 12px (justified)

## Responsive Breakpoints
- **Desktop**: 992px and above (lg)
- **Tablet**: 768px - 991px (md)
- **Mobile**: Below 768px (sm)
- **Extra Small Mobile**: Below 576px (xs)

## How to Use

1. **Extract Images**: Follow the instructions above to extract the 3 required images
2. **Place Images**: Save all extracted images in the `images/` folder
3. **Open in Browser**: Open `index.html` in any modern web browser
4. **Test Responsiveness**: Resize your browser window or use developer tools (F12) to test mobile/tablet views

## Browser Compatibility
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile, etc.)

## CSS Framework: Bootstrap 5
The webpage uses Bootstrap 5 via CDN for:
- Responsive grid system
- Navigation bar with mobile toggle
- Utility classes for spacing and alignment
- Built-in responsive breakpoints

## Customization

### Change Colors
Edit `styles.css`:
```css
/* Find these color values and change them */
.logo-simple {
    color: #b8d800;  /* Change this to your color */
}

.btn-view-here {
    background: linear-gradient(135deg, #b8d800 0%, #a0c600 100%);  /* Change gradient */
}
```

### Add More Sections
Follow the same structure as existing sections:
```html
<section class="your-section-class" id="section-id">
    <div class="container">
        <!-- Your content -->
    </div>
</section>
```

### Modify Typography
Edit font sizes in `styles.css` media queries to adjust for different screen sizes.

## Performance Notes
- External CSS framework (Bootstrap CDN) for faster loading
- Optimized media queries for responsive design
- Minimal custom CSS (only what's needed)
- Image optimization recommended: export from PSD in web-friendly format (JPG/WebP)

## Future Enhancements
- Add JavaScript functionality for animations
- Implement lazy loading for images
- Add form validation for contact section
- Add more interactive features
- Implement SEO optimizations

---

**Created Date**: June 11, 2026
**Status**: Ready for production after images are extracted
