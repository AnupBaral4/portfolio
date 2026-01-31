# 🌟 Personal Portfolio Website

A modern, responsive, and interactive portfolio website built with HTML, CSS, and JavaScript.

## ✨ Features

- **Modern UI/UX Design** - Beautiful gradient backgrounds and smooth animations
- **Fully Responsive** - Works perfectly on desktop, tablet, and mobile
- **Smooth Scroll Animations** - Elements fade and slide in as you scroll
- **Interactive Components** - Hover effects, counters, and dynamic content
- **Contact Form** - Functional contact form with toast notifications
- **Product Showcase** - Detailed product presentation with features and pricing
- **Mobile Menu** - Hamburger menu for mobile devices

## 🚀 Quick Start

1. **Customize Your Information:**
   - Open `index.html`
   - Replace "Your Name" with your actual name (appears in 3 places)
   - Replace the profile image URL with your photo
   - Update contact information (email, phone, location)
   - Add your social media links

2. **Add Your Live Demo Link:**
   - Find the "Live Demo" button in the Products section
   - Replace `href="#"` with your actual demo URL
   - Example: `href="https://yourdemo.com"`

3. **Upload to Hosting:**
   - Upload all files (index.html, style.css, script.js) to your hosting
   - Or use GitHub Pages, Netlify, or Vercel for free hosting

## 📝 Customization Guide

### Change Your Photo
```html
<!-- Find this line in index.html -->
<img src="YOUR_PHOTO_URL_HERE" alt="Your Name" class="profile-image">
```

### Update Contact Info
```html
<!-- Email -->
<a href="mailto:your.email@example.com">your.email@example.com</a>

<!-- Phone -->
<a href="tel:+1234567890">+1 (234) 567-890</a>

<!-- WhatsApp -->
<a href="https://wa.me/1234567890">+1 (234) 567-890</a>
```

### Change Colors
Edit `style.css` at the top:
```css
:root {
    --primary: #06b6d4;      /* Main color */
    --secondary: #8b5cf6;    /* Secondary color */
    --dark: #0f172a;         /* Dark text */
}
```

### Add Live Demo Link
```html
<!-- Find this button in the Products section -->
<a href="https://your-live-demo-url.com" class="btn btn-primary btn-large">
    <span>Live Demo</span>
</a>
```

### Update Bio
Find the "About Me" section and update:
```html
<p class="about-description">
    Your bio here...
</p>
```

## 📱 Responsive Breakpoints

- **Desktop:** 1200px and above
- **Tablet:** 768px - 1199px
- **Mobile:** Below 768px

## 🎨 Sections

1. **Home** - Hero section with your photo and intro
2. **About** - Your bio, skills, and expertise
3. **Products** - Showcase your work/products
4. **Contact** - Contact form and social links

## 🌐 Hosting Options

### GitHub Pages (Free)
1. Create a repository named `username.github.io`
2. Upload all files
3. Enable GitHub Pages in settings
4. Your site will be live at `https://username.github.io`

### Netlify (Free)
1. Drag and drop your folder to Netlify
2. Get instant deployment
3. Custom domain support

### Vercel (Free)
1. Import from Git or drag folder
2. Automatic deployments
3. Fast global CDN

## 📄 Files Included

- `index.html` - Main HTML structure
- `style.css` - All styling and animations
- `README.md` - This file

## 🎯 Tips for Best Results

1. Use high-quality photos (minimum 600x600px)
2. Write clear, concise descriptions
3. Update social media links
4. Test on multiple devices
5. Add your actual work/projects
6. Keep content updated

## 💡 Common Questions

**Q: How do I change the gradient colors?**
A: Edit the `--gradient` variable in `style.css`

**Q: Can I add more sections?**
A: Yes! Copy a section's HTML structure and customize

**Q: How do I remove a section?**
A: Delete the section HTML and remove its nav link

**Q: Is it SEO friendly?**
A: Yes! Add meta tags for better SEO:
```html
<meta name="description" content="Your description">
<meta name="keywords" content="your, keywords">
```

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## 📞 Support

If you need help:
1. Check the code comments
2. Read this README thoroughly
3. Search online for HTML/CSS tutorials

## 📜 License

Free to use for personal and commercial projects.

---

**Made with ❤️ - Good luck with your portfolio!**
