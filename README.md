# Polish IT Solutions - Corporate Website

A modern, responsive corporate website built with HTML and Tailwind CSS for a Polish IT services company.

![Website Preview](https://img.shields.io/badge/Status-Ready-success)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?logo=tailwind-css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)

## 🚀 Features

- **Fully Responsive Design** - Mobile-first approach with smooth transitions
- **Modern UI/UX** - Clean, professional design with gradient backgrounds
- **SEO Optimized** - Semantic HTML, meta tags, and proper structure
- **Cookie Consent Banner** - GDPR-compliant cookie management
- **Working Contact Form** - Integrated with Formspree for email delivery
- **Smooth Animations** - Scroll-based animations and hover effects
- **Mobile Menu** - Hamburger menu for mobile devices
- **Fast Loading** - Minimal dependencies, optimized assets

## 📋 Sections

1. **Home/Hero** - Eye-catching introduction with clear CTAs
2. **Services** - Four main service cards:
   - IT Project Management
   - Application Development
   - IT Consultancy
   - Support Services
3. **About** - Company profile with statistics
4. **Contact** - Contact form and company information
5. **Footer** - Quick links, contact info, and legal pages

## 🛠️ Technologies Used

- **HTML5** - Semantic markup
- **Tailwind CSS** - Utility-first CSS framework (CDN)
- **JavaScript (Vanilla)** - Interactive features
- **Font Awesome** - Icon library
- **Google Fonts** - Inter font family
- **Formspree** - Form backend service

## 📦 Installation & Setup

### Option 1: Direct Opening
Simply open `index.html` in any modern web browser - no build process needed!

### Option 2: Local Server (Recommended)
For better development experience, use a local server:

```bash
# Using Python
python -m http.server 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then visit `http://localhost:8000` in your browser.

## ⚙️ Configuration

### 1. Contact Form Setup

The contact form uses Formspree. To activate it:

1. Go to [formspree.io](https://formspree.io) and create a free account
2. Create a new form and get your form ID
3. Open `index.html` and find line 306:
   ```html
   <form id="contact-form" action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
   ```
4. Replace `YOUR_FORM_ID` with your actual Formspree form ID

**Alternative**: Use other form services like:
- FormSubmit.co (no registration needed)
- Basin.com
- Getform.io

### 2. Company Information

Update the following in `index.html`:

- **Company Name**: Line 38 - Replace "Polish IT Solutions"
- **Logo**: Line 31-34 - Add your own SVG logo
- **Phone**: Line 423 - Update "+48 123 456 789"
- **Email**: Line 432 - Update "contact@polishitsolutions.com"
- **Address**: Line 441-442 - Update office address
- **Footer Info**: Lines 473-493

### 3. Images

Replace the placeholder image URL with your own:
- Line 329: Team photo (currently using Unsplash)
- Recommended size: 800x600px or larger

Free stock photo sources:
- [Unsplash](https://unsplash.com)
- [Pexels](https://pexels.com)
- [Pixabay](https://pixabay.com)

### 4. SEO Optimization

Update meta tags in `<head>` section (lines 6-9):
```html
<meta name="description" content="Your description here">
<meta name="keywords" content="your, keywords, here">
<meta name="author" content="Your Company Name">
<title>Your Company Name - Your Tagline</title>
```

### 5. Google Analytics (Optional)

Add before closing `</head>` tag:
```html
<!-- Google Analytics -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🌐 Deployment

### GitHub Pages (Free)

1. Create a new repository on GitHub
2. Push your code:
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/your-repo.git
   git push -u origin main
   ```
3. Go to Settings → Pages
4. Select `main` branch and `/root` folder
5. Your site will be live at `https://yourusername.github.io/your-repo/`

### Netlify (Free)

1. Sign up at [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Site goes live in seconds with custom URL

### Vercel (Free)

```bash
npm i -g vercel
vercel
```

### Other Options
- **Cloudflare Pages** - Free with unlimited bandwidth
- **Firebase Hosting** - Google's hosting solution
- **Render** - Modern cloud platform

## 📱 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Customization Tips

### Change Color Scheme

The site uses purple as the primary color. To change:

1. Find all instances of `purple-` in `index.html`
2. Replace with another Tailwind color (e.g., `blue-`, `green-`, `red-`)

Example:
```html
<!-- From -->
<button class="bg-purple-600 hover:bg-purple-700">

<!-- To -->
<button class="bg-blue-600 hover:bg-blue-700">
```

### Add More Services

Copy a service card block (lines 240-258) and modify:
- Icon class (Font Awesome)
- Title
- Description
- Features list

### Modify Hero Background

Current design uses a pattern overlay. To use an image:
```css
.hero-pattern {
    background-image: url('path/to/your/image.jpg');
    background-size: cover;
    background-position: center;
}
```

## 📄 File Structure

```
polish-it-company-website/
├── index.html              # Main HTML file
├── assets/
│   ├── css/               # (Empty - using Tailwind CDN)
│   ├── js/
│   │   └── main.js        # JavaScript functionality
│   └── images/            # Place your images here
└── README.md              # This file
```

## ✅ Pre-Launch Checklist

- [ ] Update all company information (name, phone, email, address)
- [ ] Configure Formspree form ID
- [ ] Replace placeholder images
- [ ] Update SEO meta tags
- [ ] Test contact form submission
- [ ] Test on mobile devices
- [ ] Check all links work
- [ ] Verify cookie consent banner
- [ ] Add Google Analytics (optional)
- [ ] Test in different browsers

## 🐛 Troubleshooting

**Contact form not working?**
- Make sure you've replaced `YOUR_FORM_ID` with actual Formspree ID
- Check browser console for errors
- Verify Formspree account is active

**Mobile menu not opening?**
- Check if `main.js` is loaded properly
- Open browser console to check for JavaScript errors

**Styles not loading?**
- Make sure you have internet connection (Tailwind CSS loads from CDN)
- Check if CDN link is not blocked

## 📝 License

This project is free to use for personal and commercial projects.

## 💼 For Upwork Clients

This website is:
- ✅ Production-ready
- ✅ Fully responsive
- ✅ SEO optimized
- ✅ GDPR compliant
- ✅ Easy to customize
- ✅ No complex dependencies
- ✅ Well-documented

**Delivery includes:**
- Complete source code
- Documentation (this README)
- Customization guide
- Deployment instructions
- Free minor revisions

## 🤝 Support

For questions or custom modifications, please contact through Upwork.

---

**Built with ❤️ for modern web standards**
