# Portfolio Website - Image Setup Guide

## How to Add Your Image

### Option 1: Local Image File (Recommended)
1. **Save your photo** in the same folder as your portfolio files (`/Users/shubhangisingh/Desktop/portt/`)
2. **Rename your image** to something simple like `profile.jpg` or `photo.png`
3. **Update the HTML** - Change line 70 in `index.html`:
   ```html
   <img src="profile.jpg" alt="Shubhangi Singh" />
   ```

### Option 2: Online Image Hosting
1. **Upload your photo** to a free service like:
   - [Imgur](https://imgur.com)
   - [Google Photos](https://photos.google.com)
   - [Dropbox](https://dropbox.com)
2. **Get the image URL** (should end with .jpg, .png, etc.)
3. **Update the HTML** - Replace `your-image.jpg` with your actual image URL

### Option 3: Base64 Encoded Image
1. **Convert your image** to Base64 using an online converter
2. **Replace the src** with the Base64 string:
   ```html
   <img src="data:image/jpeg;base64,/9j/4AAQSkZJRgABAQAAAQ..." alt="Shubhangi Singh" />
   ```

## Image Requirements
- **Size**: 400x400 pixels or larger (will be automatically resized)
- **Format**: JPG, PNG, or WebP
- **Quality**: High resolution for best results
- **Style**: Professional headshot works best

## Current Setup
The portfolio is currently set to use `your-image.jpg` - just replace this filename with your actual image file.

## File Structure
```
/Users/shubhangisingh/Desktop/portt/
├── index.html
├── styles.css
├── script.js
├── your-image.jpg (your photo goes here)
└── README.md
```
