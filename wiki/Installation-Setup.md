# Installation & Setup Guide

Get Docker Learner up and running in less than a minute! This guide covers all deployment options and initial configuration.

## 📋 Prerequisites

### Minimum Requirements
- **Browser**: Chrome 90+, Firefox 88+, Safari 14+, Edge 90+
- **Screen Resolution**: 1024x768 or higher (optimized for 1920x1080)
- **JavaScript**: Must be enabled
- **localStorage**: Must be enabled for progress tracking

### Docker Installation (for hands-on practice)
While the training platform runs entirely in your browser, you'll need Docker installed to practice the commands:

- **Windows**: [Docker Desktop for Windows](https://docs.docker.com/desktop/windows/install/)
- **macOS**: [Docker Desktop for Mac](https://docs.docker.com/desktop/mac/install/)
- **Linux**: [Docker Engine](https://docs.docker.com/engine/install/)

## 🚀 Quick Start

### Option 1: Direct Browser Access
1. Download `index.html` from the repository
2. Open the file in your web browser
3. Start learning immediately!

```bash
# Clone the repository
git clone https://github.com/yourusername/docker-learner.git

# Navigate to the directory
cd docker-learner

# Open in your default browser (macOS)
open index.html

# Open in your default browser (Linux)
xdg-open index.html

# Open in your default browser (Windows)
start index.html
```

### Option 2: GitHub Pages
Access the live version directly at:
```
https://yourusername.github.io/docker-learner/
```

### Option 3: Local Web Server
For a more production-like experience:

```bash
# Using Python 3
python3 -m http.server 8000

# Using Python 2
python -m SimpleHTTPServer 8000

# Using Node.js
npx http-server

# Using PHP
php -S localhost:8000
```

Then navigate to `http://localhost:8000`

## 🎨 Initial Configuration

### Theme Selection
The platform defaults to dark mode. To switch themes:
1. Click the theme toggle in the top-right corner
2. Your preference is saved automatically

### Progress Settings
- Progress is automatically saved to localStorage
- No account or registration required
- Data persists across browser sessions

### Keyboard Shortcuts
Enable enhanced navigation:
- `Alt + N` - Next lesson
- `Alt + P` - Previous lesson
- `Alt + M` - Module overview
- `Alt + S` - Search
- `Alt + C` - Copy last command

## 🔧 Advanced Setup

### Corporate Environments

#### Behind a Proxy
If accessing external resources through the platform:
```javascript
// No proxy configuration needed for the training platform itself
// Configure Docker separately for command execution
```

#### Offline Usage
The platform works completely offline once loaded:
1. Save the complete webpage (Ctrl+S / Cmd+S)
2. Choose "Webpage, Complete" format
3. Open the saved HTML file anytime

### Custom Deployment

#### Docker Container
Deploy the training platform in a container:

```dockerfile
# Dockerfile
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
```

```bash
# Build and run
docker build -t docker-learner .
docker run -d -p 8080:80 docker-learner
```

#### Cloud Deployment

**AWS S3 Static Hosting**
```bash
# Upload to S3
aws s3 cp index.html s3://your-bucket/

# Enable static website hosting
aws s3 website s3://your-bucket/ --index-document index.html
```

**Netlify Drop**
1. Visit [Netlify Drop](https://app.netlify.com/drop)
2. Drag and drop the `index.html` file
3. Get instant URL for sharing

**Vercel**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel --prod
```

## 📱 Mobile & Tablet Setup

### Responsive Mode
The platform automatically adjusts for tablet screens (768px+):
- Collapsible sidebar for more content space
- Touch-optimized command copying
- Swipe navigation between lessons

### Mobile Browsers (Limited Support)
While optimized for desktop learning, basic functionality works on mobile:
- Use landscape orientation for best experience
- Pinch to zoom for code blocks
- Long-press for command copying

## 🔐 Security Considerations

### Content Security Policy
For enterprise deployments, configure CSP headers:
```html
<meta http-equiv="Content-Security-Policy" 
      content="default-src 'self'; 
               script-src 'self' 'unsafe-inline'; 
               style-src 'self' 'unsafe-inline';">
```

### Data Privacy
- All progress data stored locally in browser
- No external API calls or tracking
- No cookies or third-party scripts
- Complete offline capability

## 🐛 Troubleshooting

### Common Issues

#### Progress Not Saving
- Check if localStorage is enabled
- Clear browser cache and reload
- Try incognito/private mode to test

#### Styling Issues
- Force refresh: Ctrl+F5 (Windows/Linux) or Cmd+Shift+R (Mac)
- Check browser zoom level (reset to 100%)
- Disable browser extensions temporarily

#### JavaScript Errors
Open browser console (F12) and check for:
- Script blocking extensions
- Corporate firewall restrictions
- Browser compatibility issues

### Browser-Specific Setup

#### Chrome/Edge
1. Enable JavaScript: Settings → Privacy → Site Settings → JavaScript
2. Allow localStorage: Settings → Privacy → Cookies → Allow sites to save data

#### Firefox
1. Enable JavaScript: about:config → javascript.enabled → true
2. Check tracking protection: Settings → Privacy → Standard mode

#### Safari
1. Enable JavaScript: Preferences → Security → Enable JavaScript
2. Allow localStorage: Preferences → Privacy → Uncheck "Block all cookies"

## 📊 Verify Installation

### System Check
The platform includes a built-in system check:
1. Open the platform
2. Click "System Check" in the sidebar
3. Verify all components show green status

### Docker Verification
Test your Docker installation:
```bash
# Check Docker version
docker --version

# Verify Docker daemon
docker info

# Run test container
docker run hello-world
```

## 🔄 Updates

### Getting Latest Version
```bash
# Pull latest changes
git pull origin main

# Or download latest release
curl -O https://github.com/yourusername/docker-learner/releases/latest/download/index.html
```

### Migration Guide
When updating from older versions:
1. Export your progress (Settings → Export Progress)
2. Replace the HTML file
3. Import your progress (Settings → Import Progress)

## 💡 Tips for Best Experience

1. **Use a modern browser** - Latest Chrome or Firefox recommended
2. **Full-screen mode** - Press F11 for distraction-free learning
3. **Multiple monitors** - Keep platform on one screen, terminal on another
4. **Bookmark lessons** - Use browser bookmarks for quick access
5. **Regular breaks** - Platform saves progress automatically

## 🆘 Getting Help

- **Wiki Home**: [Back to main page](Home)
- **Usage Guide**: [Learn platform features](Usage-Guide)
- **FAQ**: [Common questions](FAQ)
- **Issues**: [Report problems](https://github.com/yourusername/docker-learner/issues)
- **Discussions**: [Community forum](https://github.com/yourusername/docker-learner/discussions)

---

**Ready to start learning?** Open the platform and begin with Module 1!

*Installation issues?* Check our [Troubleshooting Guide](Troubleshooting) or [open an issue](https://github.com/yourusername/docker-learner/issues/new).