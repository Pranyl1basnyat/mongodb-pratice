# Pranil Technopreneur Website

Professional, responsive, and SEO-friendly website for Pranil Technopreneur - a technology company based in Kritpur, Nepal.

## Company Information

- **Company Name:** Pranil Technopreneur
- **Location:** Kritpur, Nepal
- **Email:** contact@praniltechnopreneur.com

## Services Offered

1. **App Development** - Native iOS/Android and cross-platform mobile applications
2. **Website Development** - Responsive, SEO-optimized websites and e-commerce solutions
3. **Digital Marketing** - SEO, PPC, social media marketing, and analytics
4. **AI/ML Integration** - Real-life AI/ML solutions for business automation and insights

## Technology Stack

- **Framework:** Next.js 14
- **Styling:** Custom CSS with modern design principles
- **Deployment:** Static export ready for Netlify, Vercel, or GitHub Pages
- **SEO:** Comprehensive meta tags, Open Graph, and structured data

## Project Structure

```
pranil-technopreneur/
├── components/
│   └── Layout.js          # Main layout with navigation and footer
├── pages/
│   ├── _app.js           # Next.js app configuration
│   ├── index.js          # Home page
│   ├── about.js          # About page
│   ├── services.js       # Services page
│   └── contact.js        # Contact page with form
├── styles/
│   └── globals.css       # Global styles and responsive design
├── public/
│   ├── favicon.ico       # Favicon and branding assets
│   └── ...               # Other static assets
├── content/
│   └── home.md           # Markdown content files
├── next.config.js        # Next.js configuration
├── package.json          # Dependencies and scripts
└── README.md            # This file
```

## Getting Started

### Prerequisites
- Node.js 16+ installed
- npm or yarn package manager

### Installation

1. **Clone or download the project**
   ```bash
   cd pranil-technopreneur
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Run development server**
   ```bash
   npm run dev
   ```

4. **Open in browser**
   ```
   http://localhost:3000
   ```

### Available Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run start` - Start production server
- `npm run export` - Export static files for deployment

## Deployment

### Netlify Deployment
1. Build the project: `npm run build && npm run export`
2. Upload the `out` folder to Netlify
3. Configure custom domain if needed

### Vercel Deployment
1. Connect your repository to Vercel
2. Vercel will automatically detect Next.js and deploy
3. Configure environment variables if needed

### GitHub Pages Deployment
1. Uncomment `basePath` in `next.config.js`
2. Build and export: `npm run build && npm run export`
3. Push the `out` folder to `gh-pages` branch

## Customization Guide

### Colors and Branding
Edit the CSS variables in `styles/globals.css`:
```css
:root {
  --primary-blue: #2563eb;    /* Main brand color */
  --secondary-blue: #1e40af;  /* Secondary brand color */
  --light-blue: #dbeafe;      /* Light accent color */
  /* ... other colors */
}
```

### Content Updates
- Edit page content directly in the respective files in `pages/`
- Update company information in `content/home.md`
- Modify contact details in `components/Layout.js` and `pages/contact.js`

### Adding New Pages
1. Create new file in `pages/` directory
2. Import and use the `Layout` component
3. Add navigation link in `components/Layout.js`

### SEO Optimization
- Update meta tags in each page's `Layout` component
- Modify structured data in `components/Layout.js`
- Add sitemap.xml and robots.txt in `public/` folder

## Features

### Design Features
- ✅ Modern, professional design with blue and white color scheme
- ✅ Fully responsive layout for all devices
- ✅ Clean typography using Inter font
- ✅ Smooth animations and hover effects
- ✅ Accessible design with proper focus states

### SEO Features
- ✅ Comprehensive meta tags for each page
- ✅ Open Graph tags for social media sharing
- ✅ Structured data markup for search engines
- ✅ Semantic HTML structure
- ✅ Fast loading times with optimized assets

### Technical Features
- ✅ Static site generation for fast performance
- ✅ Mobile-first responsive design
- ✅ Contact form with validation
- ✅ Easy deployment to major platforms
- ✅ Clean, maintainable code structure

## Content Highlights

### Home Page
- Welcoming introduction to Pranil Technopreneur
- Emphasis on Kritpur location and innovative solutions
- Overview of all four services
- Call-to-action sections

### About Page
- Company mission and vision
- Expertise in technology and location advantages
- Team values and local community connection
- Technical capabilities and industry experience

### Services Page
- Detailed descriptions of all four services:
  - App Development (iOS, Android, Cross-platform)
  - Website Development (Custom, E-commerce, SEO)
  - Digital Marketing (SEO, PPC, Social Media)
  - AI/ML Integration (Predictive Analytics, NLP, Computer Vision)
- Technology stacks and methodologies
- Development process explanation

### Contact Page
- Complete contact information including Kritpur location
- Interactive contact form with validation
- Business hours and social media links
- FAQ section for common inquiries

## Future Enhancements

### Suggested Additions
- **Portfolio Section:** Showcase completed projects and case studies
- **Blog/News:** Regular updates about technology trends and company news
- **Client Testimonials:** Customer reviews and success stories
- **Team Page:** Meet the team behind Pranil Technopreneur
- **Career Page:** Job opportunities and company culture

### Technical Improvements
- **CMS Integration:** Add headless CMS for easy content management
- **Analytics:** Implement Google Analytics and conversion tracking
- **Performance:** Add image optimization and lazy loading
- **Internationalization:** Multi-language support for broader reach

## Support and Maintenance

### Regular Updates
- Keep dependencies updated for security
- Monitor website performance and loading times
- Update content regularly to maintain SEO rankings
- Test contact form functionality periodically

### Backup and Security
- Regular backups of website files and content
- SSL certificate for secure connections
- Monitor for security vulnerabilities
- Keep Next.js and dependencies updated

## Contact for Support

For technical support or customization requests:
- **Email:** contact@praniltechnopreneur.com
- **Location:** Kritpur, Nepal

---

**Pranil Technopreneur** - Innovative Technology Solutions from Kritpur 🚀