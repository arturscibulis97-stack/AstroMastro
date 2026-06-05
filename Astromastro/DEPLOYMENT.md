# Deployment Guide

## ✅ What's Fixed

1. **Fixed i18n export errors** - Restructured translations to properly export `ui` object
2. **English-only setup** - Removed Turkish language support, defaulting to English
3. **All content cleaned** - Removed Turkish blog posts and pages
4. **Build now succeeds** - Project builds without errors
5. **Works standalone** - Can be served as a static site anywhere

## 🚀 Deployment Options

### Option 1: Cloudflare Pages (Recommended)

#### Prerequisites
- Cloudflare account with Pages enabled
- GitHub repository connected to Cloudflare
- API token from Cloudflare

#### Setup

1. **Connect to Cloudflare Pages:**
   - Go to [Cloudflare Dashboard](https://dash.cloudflare.com/)
   - Select **Pages** → **Create a project** → **Connect to Git**
   - Select your GitHub repository
   - Use these build settings:
     - **Framework preset**: Astro
     - **Build command**: `npm run build`
     - **Build output directory**: `dist`
     - **Node.js version**: 22.12.0

2. **Configure Secrets (for GitHub Actions):**
   - Go to your GitHub repository → **Settings** → **Secrets and variables** → **Actions**
   - Add these secrets:
     - `CLOUDFLARE_API_TOKEN`: Your Cloudflare API token
     - `CLOUDFLARE_ACCOUNT_ID`: Your Cloudflare Account ID

3. **Deploy:**
   - Push to main branch
   - GitHub Actions will automatically build and deploy

### Option 2: Static Hosting (Any Provider)

The `dist/` folder contains a fully static site. Deploy it to:
- **Vercel**: Drag and drop the `dist` folder or connect Git
- **Netlify**: Connect Git or drag and drop
- **GitHub Pages**: Use GitHub Actions workflow
- **AWS S3 + CloudFront**
- **Any static file hosting**

#### Build locally and deploy:
```bash
npm run build
# Upload dist/ folder to your hosting
```

### Option 3: Run Locally

```bash
# Development server
npm run dev

# Build and preview
npm run build
npm run preview
```

## 📋 Project Structure

```
src/
├── i18n/
│   ├── ui.ts (English translations only)
│   └── utils.ts
├── content/
│   ├── blog/en/ (English posts)
│   └── pages/en/ (English pages)
├── components/
├── layouts/
└── pages/

dist/ (Build output - ready to deploy)
```

## 🔧 Configuration

### astro.config.mjs
- Site: `https://b4bemi.org`
- i18n: English only (`defaultLocale: "en"`)
- MDX enabled for blog posts
- Icons integration for SVG icons

## 📝 Content Structure

All content is in `src/content/`:
- **Blog posts**: `src/content/blog/en/`
- **Pages**: `src/content/pages/en/`

Add new content following the existing structure.

## ✨ Features

- Minimal, fast, and accessible
- Fully static site (no server needed)
- SEO optimized with RSS feeds
- Dark theme with syntax highlighting
- Responsive design
- Zero runtime JavaScript (except icons)

## 🐛 Troubleshooting

**Build fails?**
```bash
npm run build
# Check error messages
```

**Node version issues?**
```bash
# Requires Node.js 22.12.0+
node --version
```

**Local dev not working?**
```bash
npm install
npm run dev
```
