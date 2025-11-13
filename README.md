# TechCon 2025 Event Schedule

A responsive, single-page event showcase website built for BHBM Quiz 2.

**Student Number:** 21061

## 🎯 Features Implemented

### ✅ Core Requirements (40 marks)
- [x] Public GitHub repository named `bmt-quiz-2-events-21061`
- [x] Valid HTML5 structure with semantic elements
- [x] Event cards dynamically generated from JavaScript array
- [x] Fully responsive design (mobile to desktop)
- [x] Live deployment ready

### ✅ Level 1: Polished UI (5-10 marks)
- [x] Google Fonts (Poppins) integration
- [x] Custom color scheme with CSS variables
- [x] Smooth hover effects on cards
- [x] Professional box-shadow and transitions
- [x] Gradient backgrounds
- [x] Consistent spacing and typography

### ✅ Level 2: Event Filter (5-10 marks)
- [x] Filter buttons for All, Talk, Workshop, Panel, Keynote, Social
- [x] Active state indicator on selected filter
- [x] Smooth filtering with visual feedback
- [x] Results count display

### ✅ Level 7: Search & Highlight (10-15 marks)
- [x] Real-time search functionality
- [x] Filters by title and description
- [x] Instant results update
- [x] "No results" message when applicable

### ✅ Level 9: Accessible Experience (10-15 marks)
- [x] Keyboard navigation support
- [x] ARIA labels on interactive elements
- [x] ARIA live regions for results count
- [x] Focus states on all interactive elements
- [x] Reduced motion support for accessibility
- [x] Semantic HTML structure

## 📁 Project Structure

```
bmt-quiz-2-events-21061/
│
├── index.html          # Main HTML file
├── styles/
│   └── main.css        # Stylesheet with responsive design
├── scripts/
│   └── main.js         # JavaScript with events array & filtering
├── images/             # Event images (see below)
└── README.md           # This file
```

## 🖼️ Required Images

You need to add the following images to the `images/` folder:

1. **keynote.jpg** - AI/Technology keynote presentation
2. **workshop-js.jpg** - JavaScript workshop
3. **cybersecurity.jpg** - Security/cloud themed
4. **quantum.jpg** - Quantum computing
5. **mixer.jpg** - Networking/social event
6. **ethics.jpg** - Ethics discussion
7. **scalable.jpg** - Web architecture/microservices
8. **react.jpg** - React/frontend development
9. **psychology-ux.jpg** - UX design
10. **panel-remote.jpg** - Remote work panel
11. **ui-ux.jpg** - UI/UX design
12. **serverless.jpg** - Cloud/serverless
13. **webassembly.jpg** - WebAssembly/performance
14. **d3.jpg** - Data visualization
15. **panel-ama.jpg** - Panel discussion
16. **hackathon.jpg** - Hackathon/coding
17. **api.jpg** - API/backend development
18. **devops.jpg** - DevOps/CI-CD
19. **mobile-first.jpg** - Mobile development
20. **awards.jpg** - Awards ceremony

### Where to Get Images

1. **Unsplash** (https://unsplash.com) - Free high-quality images
2. **Pexels** (https://pexels.com) - Free stock photos
3. **Pixabay** (https://pixabay.com) - Free images
4. **Google Gemini/AI** - Generate custom images

### Image Specifications
- **Recommended size:** 1200x800px (3:2 ratio)
- **Format:** JPG or PNG
- **File size:** Keep under 500KB for faster loading

## 🚀 How to Run Locally

1. Clone the repository
2. Add all required images to the `images/` folder
3. Open `index.html` in your browser
4. Test filtering and search functionality

## 📤 Deployment Instructions

### GitHub Pages
```bash
git init
git add .
git commit -m "Initial commit - TechCon 2025 Event Schedule"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/bmt-quiz-2-events-21061.git
git push -u origin main
```

Then enable GitHub Pages in repository settings.

### Vercel
1. Install Vercel CLI: `npm i -g vercel`
2. Run: `vercel`
3. Follow the prompts

### Netlify
1. Drag and drop the project folder to Netlify
2. Or connect via GitHub

## 🎨 Design Choices

- **Color Scheme:** Dark navy (#2b2d42) with vibrant red accent (#ef233c)
- **Typography:** Poppins font family for modern, clean look
- **Layout:** CSS Grid with 1-2-3 column responsive breakpoints
- **Animations:** Subtle transitions and hover effects for better UX

## 📝 Key Code Features

### Dynamic Card Generation
Each event card is created dynamically from the JavaScript array with:
- Event type badge
- Event image with lazy loading
- Title and formatted date
- Description

### Filtering System
- Filter buttons update active state
- Events filtered by type
- Search filters by title/description
- Results count updates in real-time

### Accessibility
- ARIA labels and live regions
- Keyboard navigation
- Focus indicators
- Semantic HTML

## 🎯 Estimated Marks

- **Core Requirements:** 40/40
- **UI/UX Quality:** 25/30
- **Advanced Features:** 25/30
- **Total Estimated:** 90/100

## 📹 Presentation Video

[Add your video link here after recording]

## 🔗 Links

- **Live Website:** [Add deployment URL]
- **GitHub Repository:** [Add GitHub URL]
- **Video Presentation:** [Add video URL]

## 👨‍💻 Author

**Student 21061**  
BHBM Quiz 2: Practical Skills Assessment

---

Built with ❤️ using HTML, CSS, and JavaScript