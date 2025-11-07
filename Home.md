# fluhartyml.github.io

**Personal portfolio showcasing AppleOS development projects**

---

## Overview

fluhartyml.github.io is the personal portfolio website of Michael Lee Fluharty, an AppleOS developer based in San Diego, California. The site serves as a comprehensive showcase of iOS, macOS, tvOS, and visionOS applications, featuring project descriptions, credentials, technical blog posts, and contact information.

Built with modern web technologies and hosted on GitHub Pages, the site provides a professional online presence for sharing work, connecting with the development community, and demonstrating expertise in the Apple ecosystem.

## Website Structure

### Main Pages

**Home (index.html)**
- Professional hero section with background image
- Developer bio and tagline
- Social media links
- Navigation to all sections

**Projects (projects.html)**
- Organized by category (App Store, Self Distribution, Under Development, Archived)
- Clickable project cards with descriptions
- Links to individual project showcase pages
- Screenshots and app store badges

**Credentials (credentials.html)**
- Educational background
- Professional experience
- Certifications and achievements
- Skills and technologies

**Blog (blog.html)**
- Multi-layered blog system ("OnionBlog")
- Four sections: Announcements, Support, Claude Sessions, Personal
- Gallery integration for personal photos
- Individual blog post pages

**Timeline (timeline.html)**
- Biographical timeline
- Career milestones
- Project history

**Contact (contact.html)**
- Email contact information
- Social media links
- GitHub profile
- Tawk.to live chat widget

### Featured Project Showcases

**Tally Matrix Clock (projects/tally-matrix-clock.html)**
- tvOS clock application
- Matrix-style illuminated display
- App Store download link

**TakeAChanceOnMe (projects/takeachanceonme.html)**
- Multi-platform random number generator
- Available on iOS, iPadOS, macOS, visionOS
- App Store download link

## Technical Implementation

### Technology Stack

**Frontend:**
- HTML5 with semantic markup
- CSS3 with modern features
- Vanilla JavaScript (minimal dependencies)
- Jekyll includes for templating

**Hosting:**
- GitHub Pages (custom domain: fluhartyml.github.io)
- CNAME file for custom domain support
- Automatic deployment on git push

**Design:**
- Responsive design (mobile-first)
- Fixed background with parallax effect
- 2x3 grid navigation system
- Dark theme optimized
- Accessibility considerations

### File Structure

```
fluhartyml.github.io/
├── _includes/
│   ├── _header.html          # MLF header component
│   ├── _nav.html              # 2x3 grid navigation
│   └── _footer.html           # Triangle F logo + Tawk.to
├── projects/
│   ├── tally-matrix-clock.html
│   └── takeachanceonme.html
├── posts/
│   ├── announcements/
│   ├── support/
│   ├── claude-sessions/
│   └── personal/
├── media/
│   └── blog/                  # Blog images and videos
├── index.html                 # Home page
├── projects.html              # Projects listing
├── credentials.html           # Professional background
├── blog.html                  # Blog directory
├── blog-announcements.html    # Announcements index
├── blog-support.html          # Support index
├── blog-claude.html           # Claude Sessions index
├── blog-personal.html         # Personal blog index
├── blog-personal-gallery.html # Photo gallery carousel
├── timeline.html              # Career timeline
├── contact.html               # Contact information
├── favicon.png                # Site icon
└── CNAME                      # Custom domain config
```

## OnionBlog System

### Architecture

The "OnionBlog" is a multi-layered blog system with four independent sections:

**Announcements**
- Product releases
- Major updates
- Important news
- Public-facing content

**Support**
- User guides
- Troubleshooting articles
- FAQs
- Getting started tutorials

**Claude Sessions**
- AI-assisted development logs
- Technical session summaries
- Project architecture notes
- Development workflows

**Personal**
- Personal thoughts and experiences
- Non-technical content
- Photo gallery integration
- Day-to-day observations

### Content Management

**Source of Truth:** Obsidian vault (Journal/OnionBlog/)
- Markdown files with self-documenting filenames
- Format: `YYYY MMM DD [Title][Section/Subsection].md`
- Claude Code CLI as publishing engine
- User writes in Obsidian, Claude converts to HTML

**Publishing Workflow:**
1. User writes content in Obsidian
2. User tells Claude to publish
3. Claude converts markdown → HTML
4. Claude copies media files
5. Claude updates index pages
6. User commits and pushes to GitHub
7. GitHub Pages automatically deploys

### Gallery System

**Full-Screen Carousel:**
- Grid preview of recent photos
- Full-screen viewing mode
- Swipe navigation (mobile) + arrow keys (desktop)
- Video support (auto-play muted, tap for sound)
- Image/GIF/video support
- Position counter (1/3, 2/3, etc.)

## Design Features

### Visual Identity

**Color Scheme:**
- Background: Professional portrait photo
- Accent: Purple (#667eea)
- Text: White with shadow for readability
- Navigation: 50% opacity for subtle presence

**Typography:**
- System fonts (-apple-system, BlinkMacSystemFont)
- Large hero text (3rem)
- Readable body text (1.1rem - 1.5rem)
- Monospace for code (if applicable)

**Layout:**
- Fixed background image
- Content in foreground layers
- Centered content with max-width: 1200px
- Responsive breakpoints for mobile

### Navigation

**2x3 Grid System:**
```
+-------------+-------------+
|   Projects  | Credentials |
+-------------+-------------+
|     Blog    |   Timeline  |
+-------------+-------------+
|   Contact   |             |
+-------------+-------------+
```

**Features:**
- 50% opacity for subtlety
- Hover effects
- Accessible keyboard navigation
- Mobile-responsive (stacks vertically)

### Mobile Optimization

**iOS Safari Fixes:**
- Hardware acceleration (translateZ(0))
- Fixed background positioning
- 100vh height handling
- Touch-friendly tap targets
- Optimized background-position (center top)

## Project Status

**Current Status:** Live and actively maintained
**URL:** https://fluhartyml.github.io
**Last Major Update:** November 2025 (OnionBlog system)
**Hosting:** GitHub Pages
**Domain:** fluhartyml.github.io (GitHub subdomain)

### Recent Updates (November 2025)

- Complete OnionBlog infrastructure
- Photo gallery carousel system
- Favicon (32x32 optimized avatar)
- iOS Safari compatibility fixes
- Jekyll includes system for modularity
- Project showcase pages for featured apps
- Tawk.to live chat integration

## Developer Background

**Michael Lee Fluharty**
- Retired Computer Electronics Repair Technician (Cummins Allison)
- Based in San Diego, California
- Apple Developer since 2009
- Focus: iOS, macOS, tvOS, visionOS development
- Philosophy: "Building apps because I can, not because I have to"

### Credentials

- **Education:** Various technical certifications
- **Experience:** Cummins Allison, San Diego
- **Certifications:** AKC Canine Good Citizen Evaluator (active, 4paws4patriots)
- **Community:** Open source contributor, AI-assisted development advocate

## Use Cases

### For Potential Employers
- View completed projects
- Assess technical skills
- Review credentials
- Contact directly

### For App Users
- Discover available apps
- Read support documentation
- Access troubleshooting guides
- Learn about updates

### For Fellow Developers
- Explore project architectures
- Read development session logs
- Learn about workflows
- Connect and collaborate

### For Personal Branding
- Professional online presence
- Showcase portfolio
- Share knowledge via blog
- Build reputation

## Quick Links

- [Getting Started](Getting-Started.md) - Setting up a similar portfolio
- [Features](Features.md) - Complete feature list
- [User Guide](User-Guide.md) - Content management guide
- [Development](Development.md) - Technical setup
- [Technical Details](Technical-Details.md) - Architecture deep dive

## Contact

- **Email:** michael@fluharty.com
- **Website:** https://www.fluharty.me
- **GitHub:** https://github.com/fluhartyml
- **Live Chat:** Available on website via Tawk.to

---

**Showcasing AppleOS development with style**
