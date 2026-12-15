# 🚀 Quick Start Guide

## Step 1: Open the Project

1. Navigate to your project folder: `BHAVYA PORTFOLIO`
2. Open `index.html` directly in your browser, or
3. Use a local server:
   ```bash
   python -m http.server 8000
   # or
   npx http-server
   ```

## Step 2: Customize in 5 Minutes

### Essential Updates:

**A. Profile Section** (`index.html`)
- [ ] Change "Bhavya" to your name (appears in navigation and hero)
- [ ] Update designation: "Full Stack Web Developer" → your title
- [ ] Replace `assets/images/profile.jpg` with your photo

**B. About Section**
- [ ] Update the about text with your background
- [ ] Modify stats (5+ Projects, 2+ Years, etc.)

**C. Skills Section**
- [ ] Replace skill badges with your actual skills
- [ ] Keep 4 categories or modify as needed

**D. Projects Section**
- [ ] Add your project images to `assets/images/`
- [ ] Update project titles and descriptions
- [ ] Add GitHub and demo links

**E. Contact Section**
- [ ] Change email address
- [ ] Change phone number
- [ ] Update social media links
- [ ] Add your resume to `assets/documents/resume.pdf`

## Step 3: Quick Customization Tips

### Change Colors
Edit `css/styles.css` (line 9-14):
```css
--primary-color: #667eea;        /* Your main color */
--secondary-color: #764ba2;      /* Your accent color */
```

### Add More Projects
In `index.html`, duplicate this block:
```html
<div class="project-card">
    <!-- Copy and modify -->
</div>
```

### Add More Skills
Duplicate skill categories in `html/index.html`:
```html
<div class="skill-category">
    <!-- Copy and modify -->
</div>
```

## Step 4: Test Everything

- [ ] Open in Chrome/Firefox
- [ ] Test mobile view (F12 → Toggle Device Toolbar)
- [ ] Click all navigation links
- [ ] Test contact form
- [ ] Check resume download link
- [ ] Verify all images load

## Step 5: Deploy

### Easy Options:
1. **GitHub Pages** - Free, straightforward
2. **Netlify** - Free, auto-deploy
3. **Vercel** - Free, fast deployment

See README.md for detailed deployment instructions.

## File Quick Reference

```
📂 Your Folder
├── 📄 index.html              ← Main file (edit your content here)
├── 📁 css
│   └── styles.css            ← Colors, fonts, design
├── 📁 js
│   └── script.js             ← Interactions (usually don't need to edit)
├── 📁 assets
│   ├── 📁 images             ← Your photos and project images
│   └── 📁 documents          ← Your resume.pdf
└── 📄 README.md              ← Full documentation
```

## Common Tasks

### Change Font Size
In `styles.css`, find the section and modify font-size values.

### Add New Section
1. Copy an existing section in `index.html`
2. Add to navigation menu
3. Update ID to match nav link
4. Style as needed

### Fix Colors Not Showing
1. Clear browser cache (Ctrl+Shift+Delete)
2. Hard refresh (Ctrl+F5)
3. Check CSS variables in `:root` section

### Images Not Loading
1. Check file paths in HTML
2. Verify images are in `assets/images/`
3. Use forward slashes: `assets/images/photo.jpg` (not backslashes)

## Troubleshooting

**Form not working?**
- It validates locally but doesn't send emails yet
- See README.md for how to add email functionality

**Mobile menu not opening?**
- JavaScript is working, might be a CSS issue
- Check browser console for errors (F12)

**Layout broken on mobile?**
- Clear browser cache and hard refresh
- Check that CSS file is properly linked

**Images look blurry?**
- Use high-resolution images (at least 2x size)
- Optimize images before uploading

## Next Steps

1. ✅ Personalize your content
2. ✅ Add your images and resume
3. ✅ Test across devices
4. ✅ Deploy to the internet
5. ✅ Share your portfolio!

## Need Help?

1. Check `README.md` for detailed documentation
2. Check browser console for JavaScript errors (F12)
3. See `IMAGES_GUIDE.md` for image specifications
4. Review the code comments in files

---

**You're ready to go! 🎉**

Start by editing `index.html` with your information. Good luck! 🚀
