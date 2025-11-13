# 🚀 Deployment Guide - TechCon 2025

## Prerequisites
- GitHub account
- Git installed on your computer
- All 20 images added to the `images/` folder

## Step 1: Download Images

1. Open `download-placeholders.html` in your browser
2. Click "Download" under each image
3. Save all 20 images to the `images/` folder
4. OR download real images from Unsplash for better quality

## Step 2: Test Locally

1. Open `index.html` in your browser
2. Verify all 20 event cards appear
3. Test filter buttons (All, Talk, Workshop, Panel, Keynote, Social)
4. Test search functionality
5. Check responsive design (resize browser window)

## Step 3: Create GitHub Repository

### Option A: Using GitHub Website
1. Go to https://github.com/new
2. Repository name: `bmt-quiz-2-events-21061`
3. Description: "TechCon 2025 Event Schedule - BHBM Quiz 2"
4. Make it **Public**
5. DON'T initialize with README (we already have one)
6. Click "Create repository"

### Option B: Using Git Commands
```bash
# Navigate to your project folder
cd "C:\Users\Thurshikan\Desktop\usha\bmt-quiz-2-events-21061"

# Initialize Git
git init

# Add all files
git add .

# Commit
git commit -m "Initial commit: TechCon 2025 Event Schedule with filtering and search"

# Add remote (replace YOUR_USERNAME with your GitHub username)
git remote add origin https://github.com/YOUR_USERNAME/bmt-quiz-2-events-21061.git

# Push to GitHub
git branch -M main
git push -u origin main
```

## Step 4: Deploy to GitHub Pages

### Method 1: Using GitHub Website
1. Go to your repository on GitHub
2. Click "Settings"
3. Scroll to "Pages" in the left sidebar
4. Under "Source", select "main" branch
5. Click "Save"
6. Wait 1-2 minutes
7. Your site will be live at: `https://YOUR_USERNAME.github.io/bmt-quiz-2-events-21061/`

### Method 2: Using Git Commands
```bash
# Already done if you pushed to main branch
# GitHub Pages will automatically deploy from main
```

## Step 5: Deploy to Vercel (Alternative)

1. Install Vercel CLI:
```bash
npm install -g vercel
```

2. Login to Vercel:
```bash
vercel login
```

3. Deploy:
```bash
cd "C:\Users\Thurshikan\Desktop\usha\bmt-quiz-2-events-21061"
vercel
```

4. Follow the prompts:
   - Setup and deploy? **Y**
   - Which scope? (Select your account)
   - Link to existing project? **N**
   - Project name: `bmt-quiz-2-events-21061`
   - Directory: `./`
   - Override settings? **N**

5. Your site is live! Vercel will give you a URL.

## Step 6: Deploy to Netlify (Alternative)

### Method 1: Drag & Drop
1. Go to https://app.netlify.com/drop
2. Drag your entire project folder
3. Done! Get your URL

### Method 2: Using Netlify CLI
```bash
# Install Netlify CLI
npm install -g netlify-cli

# Navigate to project
cd "C:\Users\Thurshikan\Desktop\usha\bmt-quiz-2-events-21061"

# Deploy
netlify deploy

# Follow the prompts
# For production deployment:
netlify deploy --prod
```

## Step 7: Submit Your Links

After deployment, you'll have:

1. **GitHub Repository URL:**  
   `https://github.com/YOUR_USERNAME/bmt-quiz-2-events-21061`

2. **Live Website URL** (choose one):
   - GitHub Pages: `https://YOUR_USERNAME.github.io/bmt-quiz-2-events-21061/`
   - Vercel: `https://bmt-quiz-2-events-21061.vercel.app/`
   - Netlify: `https://bmt-quiz-2-events-21061.netlify.app/`

## Step 8: Create Presentation Video

### What to Cover in Your Video (2-3 minutes):

1. **Introduction** (15 seconds)
   - "Hi, I'm Student 21061"
   - "This is my TechCon 2025 Event Schedule project"

2. **Live Demo** (60 seconds)
   - Show the live website
   - Demonstrate filter buttons
   - Demonstrate search functionality
   - Show responsive design (resize browser)
   - Highlight hover effects

3. **Code Walkthrough** (60 seconds)
   - Open `index.html` - explain structure
   - Open `main.js` - explain event array and filtering logic
   - Open `main.css` - explain responsive grid and styling

4. **Features Implemented** (30 seconds)
   - Level 1: Polished UI with Google Fonts
   - Level 2: Event filtering
   - Level 7: Real-time search
   - Level 9: Accessibility features

### Tools for Recording:
- **OBS Studio** (Free, recommended)
- **Loom** (Free, easy)
- **Canva** (with screen recording)
- **Windows Game Bar** (Win + G)

### Upload To:
- YouTube (unlisted)
- Google Drive (make sure link is public)
- Canva

## Step 9: Fill Out Quiz Form

Submit these 3 links:
1. ✅ GitHub Repository URL
2. ✅ Live Website URL
3. ✅ Video Presentation URL

**Important:** Make sure all links are PUBLIC and accessible!

## Troubleshooting

### Images Not Showing?
- Check that all 20 images are in the `images/` folder
- Check filenames match exactly (case-sensitive)
- Check browser console for errors (F12)

### Filters Not Working?
- Open browser console (F12)
- Check for JavaScript errors
- Make sure `main.js` is loading

### GitHub Pages Not Deploying?
- Wait 2-3 minutes after enabling Pages
- Check repository is public
- Clear browser cache

### Git Errors?
```bash
# If you get "fatal: not a git repository"
git init

# If you get "remote already exists"
git remote remove origin
git remote add origin YOUR_URL

# If you get merge conflicts
git pull origin main --allow-unrelated-histories
```

## Final Checklist

- [ ] All 20 images in `images/` folder
- [ ] Website works locally
- [ ] All filters work (All, Talk, Workshop, Panel, Keynote, Social)
- [ ] Search works
- [ ] Responsive on mobile and desktop
- [ ] Pushed to GitHub
- [ ] Deployed to live URL
- [ ] Video recorded and uploaded
- [ ] All 3 links submitted to quiz form
- [ ] Links are PUBLIC and working

## Good Luck! 🎉

Remember: The viva is about explaining YOUR code. Make sure you understand:
- How the events array works
- How the filter function works
- How the search function works
- How the responsive grid works

---

**Need Help?**  
Re-read the code comments in `main.js` and `main.css`.  
Test each feature step by step.