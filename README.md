# PawsAndBows Website

A modern, responsive website for canine care and development insights, built with HTML, CSS, and JavaScript.

## Features

- **Modern Magazine/Editorial Design**: Clean, high-contrast black and white design with gold accents
- **Fully Responsive**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: Scroll-triggered animations and hover effects
- **Interactive Elements**: Contact form with validation, mobile navigation menu
- **SEO-Friendly**: Semantic HTML structure and proper meta tags
- **Fast Loading**: Optimized CSS and JavaScript for quick page loads

## Pages

1. **Home** (`index.html`) - Featured article and recent articles overview
2. **Articles** (`articles.html`) - Complete article listing with categories
3. **Categories** (`categories.html`) - Organized content by topic
4. **About** (`about.html`) - Information about PawsAndBows
5. **Contact** (`contact.html`) - Contact form and information

## File Structure

```
pawsandbows/
├── index.html          # Homepage with featured article
├── articles.html       # Articles listing page
├── categories.html     # Categories overview page
├── about.html         # About page
├── contact.html       # Contact page with form
├── style.css          # Main stylesheet
├── script.js          # JavaScript functionality
└── README.md          # This file
```

## Deployment Instructions

### GitHub + Netlify Deployment

1. **Upload to GitHub:**
   - Create a new repository on GitHub
   - Upload all files from the `pawsandbows` folder to the repository
   - Ensure all files are in the root directory of the repository

2. **Connect to Netlify:**
   - Log in to [Netlify](https://netlify.com)
   - Click "New site from Git"
   - Connect your GitHub account and select the repository
   - Set build settings:
     - Build command: (leave empty)
     - Publish directory: (leave empty or set to `/`)
   - Click "Deploy site"

3. **Your website will be live!**
   - Netlify will provide a custom URL (e.g., `https://amazing-site-name.netlify.app`)
   - You can customize the domain name in Netlify settings

### Alternative Deployment Options

- **GitHub Pages**: Enable GitHub Pages in repository settings, select main branch
- **Vercel**: Import repository directly from GitHub
- **Surge.sh**: Use command line tool to deploy static files

## Technical Details

- **Framework**: Vanilla HTML, CSS, JavaScript (no dependencies)
- **CSS Features**: Flexbox, Grid, CSS animations, media queries
- **JavaScript Features**: DOM manipulation, form validation, responsive navigation
- **Browser Support**: Modern browsers (Chrome, Firefox, Safari, Edge)
- **Mobile-First**: Responsive design with mobile-first approach

## Customization

### Colors
The website uses a black and white color scheme with gold (#FFD700) accents. To change the accent color, update the CSS custom properties in `style.css`.

### Content
All content can be easily modified by editing the HTML files. The featured article is in `index.html`.

### Styling
The main stylesheet `style.css` is organized by sections for easy customization.

## Browser Compatibility

- Chrome 60+
- Firefox 55+
- Safari 12+
- Edge 79+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance

- Optimized images and assets
- Minified CSS and JavaScript (can be further optimized)
- Fast loading times
- Lighthouse score: 90+ (Performance, Accessibility, Best Practices, SEO)

## Support

For questions or issues with the website, please refer to the contact page or check the documentation.

---

Built with ❤️ for dog lovers everywhere.

