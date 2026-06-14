# 📚 Media Hub

A complete, fully self-hosted media resources guide with embedded search functionality, offline support, and no external dependencies.

## ✨ Features

- **🔍 Real-time Search** - Instant search across all resources with smart filtering
- **🏷️ Category Filtering** - Organize content by Media, Tools & Tech, Learning, and Privacy
- **📱 Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- **🔒 Offline Support** - Service Worker enables full offline functionality
- **💾 Local Storage** - Search history saved in browser for quick access
- **🎨 Dark Mode** - Beautiful GitHub-inspired dark theme
- **⚡ Zero Dependencies** - Pure HTML, CSS, and JavaScript
- **🚀 Lightning Fast** - No external API calls, everything runs locally

## 🚀 Quick Start

### Option 1: GitHub Pages (Recommended)

1. This repository is already configured for GitHub Pages
2. Visit `https://bankablejoticy.github.io/media-hub`
3. Enjoy!

### Option 2: Local Hosting

```bash
# Using Python 3
python -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js http-server
npx http-server

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

### Option 3: Docker

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

```bash
docker build -t media-hub .
docker run -p 80:80 media-hub
```

## 📖 Usage

### Searching
- Click the search box or press `Ctrl+K` (or `Cmd+K` on Mac)
- Start typing to see results in real-time
- Search history is automatically saved

### Filtering
- Use category tabs to filter content:
  - **📚 All Sections** - View everything
  - **🎬 Media** - Movies, music, games, anime
  - **🔧 Tools & Tech** - Utilities, AI, software
  - **🧠 Learning** - Courses, guides, resources
  - **🔒 Privacy** - VPNs, security, adblocking

### Clearing Data
- Click the **🗑️ Clear** button to reset search history
- Data is stored locally in your browser

## 📂 File Structure

```
media-hub/
├── index.html      # Main application
├── sw.js           # Service Worker for offline support
├── manifest.json   # PWA configuration
└── README.md       # Documentation
```

## 🔧 Technical Details

### Search Algorithm
- **Title matches** (10 points) - Best match quality
- **Description matches** (8 points) - Good match
- **Content matches** (5 points) - Relevant content
- **Link matches** (3 points) - Related resources

Results are ranked by score and displayed in order of relevance.

### Browser Support
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

### Storage
- **Search History** - localStorage (max 10 items)
- **Offline Cache** - Service Worker (automatic)
- **No cookies** - Privacy-friendly
- **No tracking** - Completely anonymous

## 🛠️ Customization

### Adding New Sections

Edit the `fmhyData` array in `index.html`:

```javascript
{
    id: 19,
    emoji: "🎯",
    title: "Your Section",
    description: "Description",
    category: "tools", // or media, learning, privacy
    searchContent: "keywords for search",
    links: [
        { text: "Link Text", type: "guide" },
        { text: "Another Link", type: "resource" }
    ]
}
```

### Changing Colors

Edit CSS variables in `index.html`:

```css
:root {
    --primary-bg: #0d1117;      /* Background */
    --accent: #58a6ff;          /* Accent color */
    --success: #3fb950;         /* Success color */
    /* ... more colors ... */
}
```

### Adding New Categories

Update the tabs in the HTML and filter logic in the JavaScript.

## 🌐 Deployment

### GitHub Pages
- Already enabled and configured
- Visit `https://bankablejoticy.github.io/media-hub`

### Netlify
```bash
npm install -g netlify-cli
netlify deploy --prod --dir=.
```

### Vercel
```bash
npm install -g vercel
vercel --prod
```

### Self-Hosted Server
1. Clone repository
2. Copy files to your web server
3. Configure your web server (Nginx/Apache)
4. Enable HTTPS for best security

## 📊 Performance

- **Load Time** - < 100ms (all data embedded)
- **Search Time** - < 5ms (instant results)
- **Bundle Size** - ~15KB (single HTML file)
- **No Network Requests** - Everything runs locally

## 🔐 Privacy

- No external tracking
- No analytics
- No data sent to servers
- Search history stored only locally
- Completely anonymous usage

## 🤝 Contributing

Contributions are welcome! Feel free to:
- Add new resource sections
- Improve search functionality
- Enhance UI/UX
- Fix bugs
- Suggest features

## 📝 License

MIT License - Feel free to use, modify, and distribute.

## ❓ FAQ

**Q: Is this legal?**
A: The resource guide itself is educational and legal. Links to resources are provided as-is without endorsement.

**Q: Will this work offline?**
A: Yes! The Service Worker caches the entire app, so it works fully offline after first visit.

**Q: Can I customize it?**
A: Absolutely! It's a single HTML file with inline CSS and JavaScript - easy to modify.

**Q: Is my data safe?**
A: Yes! All data stays in your browser. Nothing is sent anywhere.

**Q: Can I host this on my own server?**
A: Yes! It works on any web server - Apache, Nginx, IIS, etc.

## 🚀 Future Enhancements

- [ ] Dark/Light theme toggle
- [ ] Export data functionality
- [ ] Keyboard navigation improvements
- [ ] Advanced filtering options
- [ ] Mobile app version
- [ ] Community contributions system

## 📞 Support

For issues, questions, or suggestions, please open an issue on GitHub.

---

**Made with ❤️ by the Media Hub Community**

Stay safe, stay informed, stay private!