# Customization Guide

## Quick Customization Checklist

This guide helps you quickly adapt the website for different clients or projects.

---

## 1. Company Branding

### Change Company Name

Search and replace `Polish IT Solutions` throughout `index.html`:

**Locations:**
- Line 38: Navigation logo text
- Line 9: Page title
- Line 322: About section
- Line 465: Footer heading

### Add Your Logo

**Option A: Use SVG**
Replace lines 31-37 in `index.html`:
```html
<svg class="h-10 w-10" viewBox="0 0 100 100" xmlns="http://www.w3.org/2000/svg">
    <!-- Your SVG code here -->
</svg>
```

**Option B: Use Image File**
```html
<img src="assets/images/logo.png" alt="Company Logo" class="h-10">
```

---

## 2. Color Scheme

The website uses **purple** as the primary color. To change:

### Find & Replace Colors:

```
purple-600 → blue-600
purple-700 → blue-700
purple-800 → blue-800
purple-100 → blue-100
purple-50 → blue-50
```

### Popular Color Schemes:

**Blue (Tech/Corporate):**
- Primary: `blue-600`
- Hover: `blue-700`
- Background: `blue-50`

**Green (Eco/Health):**
- Primary: `green-600`
- Hover: `green-700`
- Background: `green-50`

**Orange (Creative/Energy):**
- Primary: `orange-600`
- Hover: `orange-700`
- Background: `orange-50`

**Red (Bold/Modern):**
- Primary: `red-600`
- Hover: `red-700`
- Background: `red-50`

### Custom Colors (Advanced):

Add to Tailwind config in `<head>`:
```html
<script>
    tailwind.config = {
        theme: {
            extend: {
                colors: {
                    'brand': {
                        50: '#fef2f2',
                        500: '#ef4444',
                        600: '#dc2626',
                    }
                }
            }
        }
    }
</script>
```

---

## 3. Services Section

### Update Service Titles & Descriptions

**Service Card 1** (Lines 240-258):
```html
<h3>IT Project Management</h3>
<p>Expert project management services...</p>
```

### Change Icons

Use [Font Awesome](https://fontawesome.com/icons) icons:

Current icons:
- `fa-tasks` - Project Management
- `fa-code` - Development
- `fa-lightbulb` - Consultancy
- `fa-headset` - Support

Popular alternatives:
- `fa-rocket` - Launch/Growth
- `fa-chart-line` - Analytics
- `fa-shield-alt` - Security
- `fa-cloud` - Cloud Services
- `fa-mobile-alt` - Mobile
- `fa-database` - Database

### Add/Remove Services

**To add a 5th service:**
1. Copy lines 292-310 (Service Card 4)
2. Paste after line 310
3. Change icon color class (e.g., `bg-pink-100`, `text-pink-600`)
4. Update title, description, and features

**To remove a service:**
- Delete entire service card block (including the outer `<div>`)

---

## 4. Contact Information

### Update Contact Details

**Phone** (Lines 423, 490):
```html
+48 123 456 789
```

**Email** (Lines 432, 491):
```html
contact@polishitsolutions.com
```

**Address** (Lines 441-442, 492):
```html
ul. Przykładowa 123<br>
00-001 Warsaw, Poland
```

### Contact Form Setup

**Line 306** - Replace with your Formspree ID:
```html
<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">
```

**Alternative Services:**

**FormSubmit.co** (No registration):
```html
<form action="https://formsubmit.co/your@email.com" method="POST">
```

**Getform.io:**
```html
<form action="https://getform.io/f/YOUR_FORM_ID" method="POST">
```

---

## 5. Images & Media

### Hero Section Background

Current: Pattern overlay

**Change to image:**
```css
.hero-pattern {
    background-image: url('assets/images/hero-bg.jpg');
    background-size: cover;
    background-position: center;
}
```

### About Section Image

**Line 329** - Current placeholder:
```html
<img src="https://images.unsplash.com/photo-1522071820081-009f0129c71c?w=800">
```

**Replace with your image:**
```html
<img src="assets/images/team.jpg" alt="Our Team">
```

### Recommended Image Sources:

**Free:**
- [Unsplash](https://unsplash.com) - High-quality photos
- [Pexels](https://pexels.com) - Free stock photos
- [Pixabay](https://pixabay.com) - Free images & vectors

**Search Keywords:**
- "IT team working"
- "office collaboration"
- "technology professionals"
- "modern office"
- "business meeting"

---

## 6. Text Content

### Hero Section

**Headline** (Line 179):
```html
<h1>Innovative IT Solutions<br>for Your Business</h1>
```

**Subheadline** (Line 182):
```html
<p>We deliver cutting-edge technology services...</p>
```

### About Section

**Main Text** (Lines 322-330):
Update company description to match your client's story.

**Statistics** (Lines 332-339):
```html
<div class="text-4xl font-bold text-purple-600 mb-2">100+</div>
<div class="text-gray-600">Projects Completed</div>
```

### Call-to-Action Buttons

Update button text based on client preference:
- "Get Started"
- "Request Quote"
- "Book Consultation"
- "Learn More"
- "Contact Sales"

---

## 7. SEO Optimization

### Meta Tags (Lines 6-9)

```html
<meta name="description" content="Professional IT services company in Poland offering IT Project Management, Application Development, IT Consultancy, and Support Services.">
<meta name="keywords" content="IT services, Poland, project management, software development, IT consulting">
<meta name="author" content="Polish IT Solutions">
<title>Polish IT Solutions - Professional IT Services</title>
```

### Best Practices:
- **Description:** 150-160 characters
- **Keywords:** 5-10 relevant terms
- **Title:** Under 60 characters

### Add Open Graph Tags (for social sharing):

```html
<!-- Open Graph / Facebook -->
<meta property="og:type" content="website">
<meta property="og:url" content="https://yourwebsite.com/">
<meta property="og:title" content="Polish IT Solutions">
<meta property="og:description" content="Professional IT services company">
<meta property="og:image" content="https://yourwebsite.com/og-image.jpg">

<!-- Twitter -->
<meta property="twitter:card" content="summary_large_image">
<meta property="twitter:url" content="https://yourwebsite.com/">
<meta property="twitter:title" content="Polish IT Solutions">
<meta property="twitter:description" content="Professional IT services company">
<meta property="twitter:image" content="https://yourwebsite.com/og-image.jpg">
```

---

## 8. Footer Customization

### Legal Pages Links (Lines 502-506)

Update or add:
```html
<a href="/privacy-policy.html">Privacy Policy</a>
<a href="/terms-of-service.html">Terms of Service</a>
<a href="/cookie-policy.html">Cookie Policy</a>
```

### Social Media Links (Optional)

Add before line 502:
```html
<div class="flex space-x-4 mb-4 md:mb-0">
    <a href="https://facebook.com/yourpage" class="text-gray-400 hover:text-white transition">
        <i class="fab fa-facebook text-xl"></i>
    </a>
    <a href="https://linkedin.com/company/yourcompany" class="text-gray-400 hover:text-white transition">
        <i class="fab fa-linkedin text-xl"></i>
    </a>
    <a href="https://twitter.com/yourhandle" class="text-gray-400 hover:text-white transition">
        <i class="fab fa-twitter text-xl"></i>
    </a>
</div>
```

---

## 9. Language Localization

### For Polish Language

Replace English text with Polish:

**Navigation:**
```html
Home → Strona główna
Services → Usługi
About → O nas
Contact → Kontakt
```

**Buttons:**
```html
Get in Touch → Skontaktuj się
Send Message → Wyślij wiadomość
Our Services → Nasze usługi
```

**Form Labels:**
```html
Full Name → Imię i nazwisko
Email Address → Adres e-mail
Phone Number → Numer telefonu
Message → Wiadomość
```

### Multi-language Toggle (Advanced)

Add language switcher in navigation:
```html
<div class="flex items-center space-x-2">
    <button onclick="switchLanguage('en')" class="text-gray-700 hover:text-purple-600">EN</button>
    <span class="text-gray-400">|</span>
    <button onclick="switchLanguage('pl')" class="text-gray-700 hover:text-purple-600">PL</button>
</div>
```

---

## 10. Performance Optimization

### Optimize Images

Before uploading, compress images:
- Use [TinyPNG](https://tinypng.com/) or [Squoosh](https://squoosh.app/)
- Recommended format: WebP or optimized JPG
- Max size: 200KB per image

### Add Image Lazy Loading

```html
<img src="image.jpg" loading="lazy" alt="Description">
```

### Minify Code (Production)

Use online tools:
- [HTML Minifier](https://www.willpeavy.com/tools/minifier/)
- [JavaScript Minifier](https://javascript-minifier.com/)

---

## 11. Common Client Requests

### Add WhatsApp Button

Add floating button before closing `</body>`:
```html
<a href="https://wa.me/48123456789" target="_blank" 
   class="fixed bottom-6 right-6 bg-green-500 text-white w-14 h-14 rounded-full shadow-lg flex items-center justify-center hover:bg-green-600 transition z-50">
    <i class="fab fa-whatsapp text-2xl"></i>
</a>
```

### Add Live Chat Widget

Add before closing `</body>`:
```html
<!-- Tawk.to Live Chat -->
<script type="text/javascript">
var Tawk_API=Tawk_API||{};
(function(){
var s1=document.createElement("script"),s0=document.getElementsByTagName("script")[0];
s1.async=true;
s1.src='https://embed.tawk.to/YOUR_PROPERTY_ID/YOUR_WIDGET_ID';
s1.charset='UTF-8';
s1.setAttribute('crossorigin','*');
s0.parentNode.insertBefore(s1,s0);
})();
</script>
```

### Add Google Maps

Replace address text in Contact section:
```html
<iframe 
    src="https://www.google.com/maps/embed?pb=YOUR_EMBED_CODE" 
    width="100%" 
    height="300" 
    style="border:0;" 
    allowfullscreen="" 
    loading="lazy">
</iframe>
```

---

## 12. Quick A/B Testing

### Test Different Headlines

```html
<!-- Version A -->
<h1>Innovative IT Solutions for Your Business</h1>

<!-- Version B -->
<h1>Transform Your Business with Expert IT Services</h1>

<!-- Version C -->
<h1>Your Trusted IT Partner in Poland</h1>
```

### Test Different CTAs

```html
<!-- Direct -->
<button>Get Started</button>

<!-- Value-focused -->
<button>Get Free Consultation</button>

<!-- Urgency -->
<button>Book Your Spot Today</button>
```

---

## Need More Help?

- Check `README.md` for technical details
- See `DEPLOYMENT.md` for publishing guide
- Use browser DevTools to inspect and experiment
- Test changes locally before deploying

**Pro Tip:** Always keep a backup before making major changes!
