# Deployment Guide

## Pre-Deployment Checklist

- [ ] All pages created and tested
- [ ] Animations smooth on all devices
- [ ] Forms validated and functional
- [ ] Navigation links working
- [ ] Images optimized
- [ ] Code linted
- [ ] TypeScript errors cleared
- [ ] Build completes without warnings
- [ ] SEO meta tags added
- [ ] Performance metrics checked

## Local Development

### Installation
```bash
cd frontend
npm install
```

### Development Server
```bash
npm run dev
```
Open http://localhost:5173 in your browser.

### Building
```bash
npm run build
```
Output: `frontend/dist/`

### Preview Production Build
```bash
npm run preview
```

## Deployment Options

### Option 1: Vercel (Recommended)

1. **Connect Repository**
   ```bash
   npm i -g vercel
   vercel
   ```

2. **Configure**
   - Framework: Vite
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

3. **Deploy**
   ```bash
   vercel --prod
   ```

### Option 2: Netlify

1. **Connect Repository**
   - Push code to GitHub/GitLab/Bitbucket
   - Go to netlify.com
   - Click "New site from Git"
   - Select repository

2. **Configure Build**
   - Build command: `npm run build`
   - Publish directory: `dist`
   - Node version: 18+

3. **Deploy**
   - Auto-deploy on git push

### Option 3: Docker

**Dockerfile**
```dockerfile
# Build stage
FROM node:18-alpine as builder
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine
WORKDIR /app
RUN npm install -g serve
COPY --from=builder /app/dist ./dist
EXPOSE 3000
CMD ["serve", "-s", "dist", "-l", "3000"]
```

**Build and Run**
```bash
docker build -t xyzon-website .
docker run -p 3000:80 xyzon-website
```

### Option 4: AWS S3 + CloudFront

1. **Build**
   ```bash
   npm run build
   ```

2. **Upload to S3**
   ```bash
   aws s3 sync dist/ s3://your-bucket-name/
   ```

3. **Setup CloudFront**
   - Origin: S3 bucket
   - Default Root Object: index.html
   - Error page: index.html (for SPA routing)

## Performance Optimization

### Before Deployment

1. **Code Splitting**
   - Already configured in vite.config.ts
   - Separate chunks for dependencies

2. **Image Optimization**
   - Use WebP format
   - Implement lazy loading
   - Responsive images

3. **CSS Optimization**
   - Tailwind purges unused styles
   - Minimal CSS output

4. **Bundle Analysis**
   ```bash
   npm run build -- --analyze
   ```

### SEO Configuration

**Update meta tags in `index.html`:**
```html
<meta name="description" content="Your description">
<meta name="keywords" content="xyzon, innovation, technology">
<meta property="og:title" content="Xyzon Innovations">
<meta property="og:description" content="Description">
<meta property="og:image" content="https://...">
<meta property="og:url" content="https://xyzon.com">
<meta name="twitter:card" content="summary_large_image">
```

### Core Web Vitals

Target metrics:
- **LCP** (Largest Contentful Paint): < 2.5s
- **FID** (First Input Delay): < 100ms
- **CLS** (Cumulative Layout Shift): < 0.1

## Environment Variables

**`.env` (Production)**
```env
VITE_API_URL=https://api.xyzon.com
VITE_ANALYTICS_ID=your-analytics-id
```

**`.env.local` (Development)**
```env
VITE_API_URL=http://localhost:3000
```

## CI/CD Pipeline

### GitHub Actions Example

**`.github/workflows/deploy.yml`**
```yaml
name: Deploy

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      - uses: actions/setup-node@v2
        with:
          node-version: '18'
      - run: cd frontend && npm install
      - run: cd frontend && npm run build
      - uses: actions/upload-artifact@v2
        with:
          name: dist
          path: frontend/dist
      - name: Deploy
        # Add your deployment command
```

## Security Headers

**For Netlify** (`_headers` file in `public/`):
```
/*
  X-Content-Type-Options: nosniff
  X-Frame-Options: SAMEORIGIN
  X-XSS-Protection: 1; mode=block
  Referrer-Policy: strict-origin-when-cross-origin
  Permissions-Policy: geolocation=(), microphone=(), camera=()
```

## DNS & Domain Setup

1. **Domain Registration**
   - Register at GoDaddy, Namecheap, or similar

2. **Point to CDN**
   - Update DNS nameservers
   - Or add CNAME records

3. **SSL Certificate**
   - Automatic with Vercel/Netlify
   - Manual with AWS/Docker

## Post-Deployment

### Monitoring

- **Sentry** for error tracking
- **Google Analytics** for traffic
- **Lighthouse** for performance
- **Uptime Robot** for availability

### Maintenance

- Regular security updates
- Dependency updates
- Performance monitoring
- Backup strategy

## Rollback Process

```bash
# Keep previous build for quick rollback
npm run build
git tag v1.0.0
git push origin v1.0.0
```

## Common Issues

### Issue: 404 on page refresh
**Solution**: Configure server for SPA routing
```nginx
location / {
  try_files $uri $uri/ /index.html;
}
```

### Issue: Slow initial load
**Solution**: Implement code splitting and lazy loading

### Issue: CORS errors
**Solution**: Configure backend CORS headers

## Support & Resources

- [Vite Deployment Docs](https://vitejs.dev/guide/static-deploy.html)
- [Vercel Docs](https://vercel.com/docs)
- [Netlify Docs](https://docs.netlify.com/)
- [AWS Deployment](https://aws.amazon.com/s3/)

## Performance Benchmarks

Current benchmarks:
- Build time: ~10-15s
- Bundle size: ~150-200KB (gzipped)
- Initial page load: < 2s
- Time to Interactive: < 3.5s

---

**Last Updated**: April 2026
**Maintained by**: Xyzon Innovations
