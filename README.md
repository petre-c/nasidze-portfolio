# Tamar Nasidze - Portfolio Website

A modern, responsive portfolio website for Tamar (Tamo) Nasidze - Music Producer, Conductor, and Sound Artist.

## Features

### Design & UX
- **Modern, Clean Design**: Professional aesthetic with elegant typography using Playfair Display and Inter fonts
- **Fully Responsive**: Optimized for all devices - desktop, tablet, and mobile
- **Smooth Animations**: Subtle fade-in effects, hover states, and scroll-based animations
- **Sticky Navigation**: Easy navigation that stays accessible while scrolling
- **Custom Color Scheme**: Elegant gold accents (#d4af37) on dark backgrounds

### Pages

#### 1. Home / About (`index.html`)
- Hero section with background image
- Comprehensive biography with structured content
- Embedded SoundCloud player featuring "Archetypes"
- Featured work preview cards
- Call-to-action sections

#### 2. Work (`work.html`)
- Filterable project showcase (All, Production, Conducting, Sound Art, Collaborations)
- Project cards with descriptions
- Direct links to SoundCloud
- Collaboration call-to-action

#### 3. Gallery (`gallery.html`)
- Masonry-style image grid
- Lightbox functionality for image viewing
- YouTube channel integration
- Lazy loading for performance

#### 4. Contact (`contact.html`)
- Contact form with validation
- Location and contact information
- Large social media links (SoundCloud, YouTube, Spotify)
- Professional contact methods display

### Technical Features

- **No Framework Dependencies**: Pure HTML, CSS, and JavaScript
- **Performance Optimized**:
  - Lazy loading images
  - Minimal external dependencies
  - Efficient CSS with CSS variables
  - Optimized animations
- **SEO Friendly**:
  - Semantic HTML5
  - Proper meta tags
  - Descriptive alt texts
- **Accessibility**:
  - ARIA labels
  - Keyboard navigation support
  - Focus states
  - Screen reader friendly

### Social Media Integration

All your platforms are linked throughout the site:
- **SoundCloud**: https://soundcloud.com/tamo-nasidze
- **YouTube**: https://www.youtube.com/channel/UCF3ZAjbA_KUM333OgHew93A
- **Spotify**: https://open.spotify.com/artist/57nhB1TdikMhjfOR1m9UIu

## File Structure

```
TamarNasidze/
├── index.html              # Home page
├── work.html               # Work showcase
├── gallery.html            # Gallery
├── contact.html            # Contact page
├── styles.css              # Main styles
├── work-styles.css         # Work page specific styles
├── gallery-styles.css      # Gallery page specific styles
├── contact-styles.css      # Contact page specific styles
├── script.js               # Main JavaScript
├── work-script.js          # Work page filtering
└── README.md               # This file
```

## Customization

### Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #1a1a1a;
    --secondary-color: #d4af37;
    --accent-color: #c19a6b;
    /* ... */
}
```

### Content
- Update text directly in HTML files
- Replace placeholder images with your own photos
- Add more work items by copying existing card structures

### Adding New Work Items
In `work.html`, copy a `.work-card` div and modify:
```html
<article class="work-card" data-category="production">
    <!-- Your content here -->
</article>
```

### Adding Gallery Images
In `gallery.html`, add new `.gallery-item` divs:
```html
<div class="gallery-item">
    <img src="your-image.jpg" alt="Description" loading="lazy">
    <div class="gallery-overlay">
        <h3>Title</h3>
        <p>Description</p>
    </div>
</div>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## Deployment

### Option 1: GitHub Pages (Free)
1. Create a GitHub repository
2. Push these files to the repository
3. Go to Settings > Pages
4. Select main branch as source
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Option 2: Netlify (Free)
1. Sign up at netlify.com
2. Drag and drop this folder to Netlify
3. Get instant deployment with custom domain support

### Option 3: Traditional Hosting
1. Upload all files to your web hosting via FTP
2. Ensure `index.html` is in the root directory
3. Access via your domain

## Future Enhancements

Consider adding:
- Blog section for music production insights
- Newsletter signup integration
- E-commerce for sample packs or merchandise
- Event calendar for performances
- Embedded music player with playlist
- Dark mode toggle
- Multi-language support (Georgian/English)

## Credits

- **Design & Development**: *Collaboration by Claude*
- **Content**: Tamar Nasidze
- **Fonts**: Google Fonts (Playfair Display, Inter)
- **Icons**: Custom SVG icons

## License

All rights reserved © 2025 Tamar Nasidze

---

For questions or support with this website, contact Tamar Nasidze through the contact form or social media channels.
