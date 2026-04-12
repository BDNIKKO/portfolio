# Nicholas David Moppert | Portfolio Website

<div align="center">

### 🌐 **[View Live Site](https://bdnikko.github.io/portfolio/)** | 📁 **[GitHub Repository](https://github.com/BDNIKKO/portfolio)**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![jQuery](https://img.shields.io/badge/jQuery-0769AD?style=flat-square&logo=jquery&logoColor=white)

**Front End Foundations - Final Project**

</div>

---

## 💎 Assignment Requirements

Here's what was required and what I actually built.

| Requirement | Done? | What I Actually Built |
|------------|-------|----------------------|
| Flexbox layout | ✅ | Advanced Flexbox with responsive breakpoints |
| Name & job title | ✅ | 3D gold text with 6-layer drop shadows |
| Profile image | ✅ | Animated rotating ring effect |
| GitHub/LinkedIn icons | ✅ | 4 social platforms with jQuery hover magic |
| jQuery hover animations | ✅ | Transform, scale, rotate, glow on hover |
| Tech skills list | ✅ | 15 interactive cards with 3D flip effects |
| GitHub repos via AJAX | ✅ | Dynamic API integration filtering pinned repos |
| Sticky footer | ✅ | Glassmorphism footer that stays put |
| Email in footer | ✅ | Clickable mailto with icon |
| Custom CSS | ✅ | 700+ lines of modern, production-ready CSS |

---

## 📌 About the GitHub Projects Section

The assignment requires displaying repositories via AJAX—that's the technical goal here. I have prior projects from self-teaching before this course, so I'm using those for the demo. The real focus is on the **API integration itself**: making the AJAX request, fetching data, filtering it client-side, and rendering it dynamically. The specific projects shown are just data to demonstrate the functionality.

Still learning and improving—these projects represent where I was, not necessarily where I am now.

---

## ⚡ Design & Technical Implementation

### The Visual Approach
**Glassmorphism with purpose.** Frosted glass effects, dimensional typography, and animated gradient backgrounds. Wanted a clean, modern aesthetic that feels premium without being overwhelming.

### Technical Highlights

**Name with Depth**  
Six layered drop shadows create actual 3D depth. Not flat text with a blur—real dimensional typography with proper shadow physics.

**Animated Background**  
Three floating gradient orbs with parallax scrolling. Move your mouse, watch them flow. Performance-optimized with CSS transforms (GPU-accelerated).

**Smart API Integration**  
Fetches up to 100 repos from GitHub's API, then filters client-side to show only pinned projects. Everything updates dynamically.

**jQuery Hover Effects**  
Icons don't just scale—they lift, rotate, and cast shadows. Multi-property CSS transformations triggered by jQuery events.

**Glassmorphism Cards**  
`backdrop-filter: blur(20px)` with semi-transparent backgrounds. Modern, trending design pattern from 2025's top sites.

**Fully Responsive**  
Four breakpoints (1024px, 768px, 480px, mobile). Flexbox adapts seamlessly across devices from iPhone SE to 4K displays.

---

## 🛠️ Tech Stack

**Frontend**
- HTML5 (semantic, accessible)
- CSS3 (Flexbox, animations, gradients, glassmorphism, CSS variables)
- JavaScript ES6+ (arrow functions, template literals, async)
- jQuery 3.6.0 (DOM manipulation, AJAX, event handling)

**External**
- Font Awesome 6.4.0 (icons)
- Google Fonts (Outfit 900 for headings, Poppins for body)
- GitHub REST API (repository data)

**Design Techniques**
- Multi-layer drop shadows for 3D text
- CSS backdrop-filter for glass effect
- Gradient text with background-clip
- Keyframe animations
- Hardware-accelerated transforms
- Debounced scroll handlers

---

## 📁 Files

```
L10HandsOn/
├── index.html          # 178 lines, zero comments
├── styles.css          # 700+ lines, pure CSS
├── script.js           # Clean jQuery & vanilla JS
└── README.md           # You're reading it
```

---

## ⚙️ View the Site

**🌐 Live Site:** [https://bdnikko.github.io/portfolio/](https://bdnikko.github.io/portfolio/)

The easiest way to view the portfolio is through the live GitHub Pages link above!

### Running Locally (Optional)

If you want to run it locally for development or grading:

```bash
cd L10HandsOn

# JavaScript way (with Node.js)
npx http-server -p 8000

# Or Python if that's your thing
python -m http.server 8000
```

Open `http://localhost:8000/index.html`

> **Note:** Python option included because I've self-taught Python outside this course. Both work identically—just different tools for the same job. You can also just double-click `index.html` and it'll work fine for this project.

---

## 🎨 Design Decisions

**Why Outfit Font?**  
Modern geometric sans-serif. Weight 900 gives that bold, confident look. Used by top tech companies. Makes the name pop.

**Why Glassmorphism?**  
Wanted to try a modern design trend. Creates visual depth without adding clutter. The frosted glass effect adds a premium feel.

**Why Gold Accents?**  
Military background. Gold represents achievement, excellence, quality. Pairs perfectly with dark purple/blue theme.

**Why Only 3 Pinned Repos?**  
Focused on showcasing curated work rather than everything. The API pulls all repos, then filters to just the pinned ones—keeps it clean and relevant.

**Why Animated Background?**  
Adds life without distraction. Parallax creates depth. Shows attention to detail. Optimized with `transform` (no repaints).

**Why No Bootstrap?**  
Wanted to build layout skills from scratch. Pure Flexbox is lighter and helped me understand CSS positioning better than relying on a framework.

---

## 💡 Extra Credit Features

Beyond the assignment requirements:

- **Dual-Mode Resume Button** - Sparkle animation on load, transforms to floating sticky button on scroll
- **Typewriter Effect** - Tagline types itself out on load (recursive function)
- **Parallax Scrolling** - Background shapes move at different speeds
- **Tooltips** - Social icons show labels on hover
- **Loading States** - Spinner while fetching repos
- **Error Handling** - Graceful failure if API is down
- **Performance** - GPU-accelerated animations
- **Accessibility** - Semantic HTML, proper ARIA labels
- **SEO Ready** - Meta tags, descriptive alt text

---

## 💡 What I Learned

**CSS is Powerful**  
No framework needed. Flexbox + CSS Grid + Variables = everything you need.

**jQuery Still Rocks for Quick Wins**  
Cross-browser compat out of the box. AJAX is cleaner than fetch for simple use cases.

**Design Takes Time**  
The code came together quickly. Getting the visual polish right took several iterations and careful adjustments.

**APIs Are Your Friend**  
Why hardcode repository data when you can pull it live? GitHub's API makes it straightforward.

---

## 🎨 A Note on CSS

I've been deep-diving CSS for about 1.5 years before this course—it's where my artistic side meets code. The glassmorphism, gradient text, layered drop shadows, and backdrop filters you see here come from that exploration. I love pushing CSS to create visual depth and polish. While this course taught the fundamentals (Flexbox, Grid, animations), I couldn't resist applying the advanced techniques I've been learning on my own.

## 🐛 The Resume Button Challenge

The floating resume button was a feature I really wanted—sparkles on page load, then follows you as you scroll. Sounds simple, right? Wrong.

**The Problem:** When I added `position: fixed` to make it stick, it wouldn't stay in place when scrolling. The button would scroll away with the page instead of staying fixed.

**The Investigation:** After testing and researching, I discovered that `backdrop-filter: blur()` on the header creates something called a "containing block" that breaks `position: fixed`. The button was positioning itself relative to the header, not the viewport.

**The Solution:** I had to get creative. On scroll, the JavaScript now:
1. Detects when the header scrolls out of view
2. Moves the button element from the header to the `<body>` 
3. This "escapes" the backdrop-filter containing block
4. Now `position: fixed` works correctly
5. When scrolling back up, it returns to the header

It took trial and error, lots of console logging positions, and reading CSS specs to figure it out. But that's the fun part—running into a real problem and researching your way to a solution.

---

## 📱 Responsive Breakpoints

- **Desktop** (1024px+): Full layout, 3-column grid
- **Tablet** (768-1023px): Adjusted spacing, 2-column grid  
- **Mobile** (480-767px): Single column, stacked
- **Tiny** (<480px): Compressed, touch-optimized

---

## ✨ Downloadable Resume

The resume button features a dual-mode design:
- **On Load**: Appears in the header with animated sparkle effects to draw attention
- **On Scroll**: Transforms into a floating sticky button in the top-right corner, staying accessible without blocking content
- **Mobile-Optimized**: Converts to a circular icon-only button on small screens

Click to download a PDF copy of my resume directly from the site.

---

## 🔧 Could Add Later

- Dark/light theme toggle
- Contact form with validation
- Project filtering by tech stack
- Analytics dashboard
- Service worker for offline mode

---

## 📞 Contact

**Nicholas David Moppert**

📧 moppertn@gmail.com  
💼 [LinkedIn](https://www.linkedin.com/in/nicholasmoppert/)  
🐙 [GitHub](https://github.com/BDNIKKO)  
📍 Wilmington, NC | Open to Remote + In-Person

---

## 📝 Course Info

**Course**: Front End Foundations  
**Project**: Personal Portfolio Website (Final)  
**Date**: January 2025

---

<div align="center">

**Built with 💜 and clean code**

© 2025 Nicholas David Moppert

</div>
