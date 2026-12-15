# Bhavya Portfolio - Placeholder Images Guide

## Required Images

This document guides you on replacing placeholder images with your actual content.

### 1. Profile Picture
- **Location:** `assets/images/profile.jpg`
- **Size:** 150x150px (will be scaled)
- **Format:** JPG or PNG
- **Style:** Professional headshot
- **Tips:** 
  - Use good lighting
  - Smile and make eye contact
  - Keep background simple/professional
  - Make sure your face is clearly visible

### 2. Project Images
- **Location:** `assets/images/project1.jpg`, `project2.jpg`, `project3.jpg`
- **Size:** 300x200px (will be scaled to fit cards)
- **Format:** JPG or PNG
- **Type:** Screenshots or mockups of your projects
- **Tips:**
  - Use actual project screenshots
  - Ensure good visibility of key features
  - Maintain consistent style/theme
  - You can add more projects by duplicating cards

### 3. Resume
- **Location:** `assets/documents/resume.pdf`
- **Format:** PDF only
- **Tips:**
  - Keep resume updated
  - Use professional formatting
  - Include contact information
  - Highlight key achievements

## How to Add Images

### Using VS Code:
1. Right-click on the `assets/images/` folder
2. Select "Reveal in File Explorer"
3. Copy your image files into the folder
4. Update the HTML src attributes if needed

### Using File Explorer:
1. Navigate to your project folder
2. Go to `assets/images/`
3. Paste your image files
4. Update HTML if using different filenames

## Image Optimization Tips

- **Compress images** for faster loading (use TinyPNG, ImageOptim)
- **Use appropriate formats:** JPG for photos, PNG for graphics
- **Maintain aspect ratios** to avoid distortion
- **Test on mobile** to ensure images look good on all devices

## Placeholder Content to Replace

When you're ready to customize:

1. **Name:** Search for "Bhavya" in `index.html`
2. **Title/Designation:** Search for "Full Stack Web Developer"
3. **Skills:** Update all skill sections
4. **Projects:** Add your own projects
5. **Education:** Update with your degrees
6. **Certifications:** Add your certifications
7. **Contact:** Update email, phone, social media links
8. **Colors:** Modify CSS variables in `styles.css`

## File Organization

```
assets/
├── images/
│   ├── profile.jpg          ← Replace with your photo
│   ├── project1.jpg         ← Replace with project screenshot
│   ├── project2.jpg         ← Replace with project screenshot
│   └── project3.jpg         ← Replace with project screenshot
└── documents/
    └── resume.pdf           ← Add your resume
```

## Quick Checklist

- [ ] Add profile picture (`profile.jpg`)
- [ ] Add project images (`project1.jpg`, `project2.jpg`, `project3.jpg`)
- [ ] Add resume PDF (`resume.pdf`)
- [ ] Update personal information in HTML
- [ ] Update skills
- [ ] Update projects with your work
- [ ] Update education
- [ ] Update certifications
- [ ] Update contact information
- [ ] Test on mobile and desktop
- [ ] Deploy to hosting

Good luck with your portfolio! 🚀
