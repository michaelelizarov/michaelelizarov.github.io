# Michael Elizarov - Personal Website

Personal website built with Jekyll and hosted on GitHub Pages.

## 🌐 Live Site

Visit: [https://michaelelizarov.github.io](https://michaelelizarov.github.io)

## 📋 Overview

This is my personal website showcasing my work in cybersecurity, specifically in SIEM engineering, detection development, and threat hunting. The site includes:

- **About Me**: Professional background and expertise
- **Resume**: Professional CV with downloadable PDF
- **Blog**: Technical articles on detection engineering and threat hunting
- **Projects**: Showcase of GitHub repositories and open-source work
- **Students Learning Area**: Educational resources and CTF challenges
- **Contact**: Ways to connect professionally

### 🌐 Features

**Auto Dark Mode:**
- Automatically detects system dark mode preference
- Smooth transitions between light and dark themes
- Optimized for comfortable reading in any lighting

**Visual Enhancements:**
- Image placeholder system ready for AI-generated or stock photos
- Responsive design with engaging visual elements
- Modern, professional aesthetic
- Fully responsive and mobile-optimized

## 🛠️ Tech Stack

- **Jekyll**: Static site generator
- **GitHub Pages**: Hosting platform
- **Markdown**: Content authoring
- **HTML/CSS**: Custom design and styling
- **Liquid**: Templating language

## 📁 Project Structure

```
.
├── _config.yml              # Site configuration
├── _data/
│   └── projects.yml         # Projects data
├── _layouts/
│   ├── default.html         # Base layout
│   └── post.html            # Blog post layout
├── _posts/                  # Blog posts (YYYY-MM-DD-title.md)
│   ├── 2025-01-15-building-effective-detections.md
│   └── 2025-02-15-kql-splunk-sql-comparison.md
├── assets/
│   ├── css/
│   │   └── style.css        # Main stylesheet
│   ├── images/              # All images in one folder
│   │   ├── profile.png      # Profile photo
│   │   ├── hero-banner.png  # Homepage hero
│   │   ├── blog-header.png  # Blog page header
│   │   └── [other images]   # All other PNG images
│   └── documents/
│       └── Michael_Elizarov_CV.pdf
├── resources/               # Student learning materials
│   ├── README.md
│   ├── defacement.png       # Scenario image
│   ├── ransomware.png       # Scenario image
│   └── [8 resource files]
├── index.md                 # Home page
├── resume.md                # Resume page
├── blog.html                # Blog listing
├── projects.html            # Projects showcase
├── students.html            # Students Learning Area
├── contact.md               # Contact page
├── Gemfile                  # Ruby dependencies
└── README.md                # This file
```

## 🚀 Local Development

### Prerequisites

- Ruby (version 2.7 or higher)
- Bundler gem
- Git

### Setup

1. **Clone the repository**
   ```bash
   git clone https://github.com/michaelelizarov/michaelelizarov.github.io.git
   cd michaelelizarov.github.io
   ```

2. **Install dependencies**
   ```bash
   bundle install
   ```

3. **Run the local server**
   ```bash
   bundle exec jekyll serve
   ```

4. **View the site**
   Open your browser to `http://localhost:4000`

### Common Commands

```bash
# Start server with live reload
bundle exec jekyll serve --livereload

# Build site without serving
bundle exec jekyll build

# Clean build artifacts
bundle exec jekyll clean

# Update dependencies
bundle update
```

## 📝 Adding Content

### New Blog Post

Create a file in `_posts/` with format: `YYYY-MM-DD-title.md`

```markdown
---
layout: post
title: "Your Post Title"
date: YYYY-MM-DD HH:MM:SS +0200
author: Michael Elizarov
---

Your content here...
```

### New Project

Edit `_data/projects.yml`:

```yaml
- name: your-repo-name
  description: Brief description of the project
  url: https://github.com/michaelelizarov/your-repo-name
  language: Python
  topics:
    - topic1
    - topic2
  featured: true
  image: /assets/images/project-screenshot.png  # Optional
```

### Adding Images

1. Place images in `assets/images/`
2. Reference in markdown:
   ```markdown
   ![Alt text]({{ '/assets/images/filename.png' | relative_url }})
   ```

## 🚢 Deployment

The site automatically deploys to GitHub Pages when you push to the `main` branch.

```bash
git add .
git commit -m "Update content"
git push origin main
```

Wait 1-2 minutes for GitHub Actions to build and deploy.

## 🎨 Customization

### Adding Images

The site is designed to showcase visual content with flexible aspect ratio support.

**Supported Image Formats:**
- All images should be PNG format
- **Recommended aspect ratio**: 21:9 (ultra-wide) - works perfectly with AI generators
- **Alternative ratios**: 16:9, 4:3, 3:2 also supported
- Site automatically adjusts for different aspect ratios

**Quick Start**: Add images to `assets/images/` folder:
1. Homepage hero (`hero-banner.png`)
2. Blog header (`blog-header.png`)  
3. Resume banner (`professional-banner.png`)
4. Projects header (`projects-header.png`)
5. Students header (`students-header.png`)

The CSS will automatically handle 21:9 aspect ratios beautifully!

### Colors

Edit CSS variables in `assets/css/style.css`:

```css
:root {
    --primary-color: #2c3e50;
    --secondary-color: #3498db;
    --accent-color: #e74c3c;
    /* ... other colors */
}
```

### Navigation

Modify menu items in `_layouts/default.html`:

```html
<ul class="nav-menu">
    <li><a href="{{ '/' | relative_url }}">About</a></li>
    <!-- Add more items -->
</ul>
```

### Site Information

Update `_config.yml`:

```yaml
title: Your Name
email: your@email.com
description: Your tagline
# ... other settings
```

## 📚 Resources

- [Jekyll Documentation](https://jekyllrb.com/docs/)
- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [Markdown Guide](https://www.markdownguide.org/)

## 🐛 Troubleshooting

### Site not building?

- Check the Actions tab in GitHub for build errors
- Verify all front matter is properly formatted
- Ensure file names match Jekyll conventions

### Changes not appearing?

- Clear browser cache (Ctrl+F5 or Cmd+Shift+R)
- Wait a few minutes for GitHub Pages to rebuild
- Check that changes are committed and pushed

### Local server issues?

```bash
bundle update
bundle exec jekyll clean
bundle exec jekyll serve
```

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

**Note**: The website structure and code are open source under MIT License, but personal content (resume, blog posts, images, etc.) remains copyrighted by Michael Elizarov.

## 📧 Contact

- **Email**: michaelelizarov15@gmail.com
- **LinkedIn**: [michael-elizarov](https://linkedin.com/in/michael-elizarov)
- **GitHub**: [michaelelizarov](https://github.com/michaelelizarov)
- **YouTube**: [@DataDevOps](https://youtube.com/@DataDevOps)

---

Built with ❤️ using Jekyll and GitHub Pages

