# 🚀 SSR React TypeScript Application

A production-ready Server-Side Rendered React application built with TypeScript, Vite, and Express.

## ✨ Features

- **Server-Side Rendering (SSR)** with React 18
- **TypeScript** for type safety
- **Vite** for fast development and optimized builds
- **Express** server with production optimizations
- **Error Boundaries** with comprehensive error handling
- **Loading States** with beautiful animations
- **Docker Support** for containerized deployment
- **Health Checks** for monitoring
- **Source Maps** for debugging
- **Security Headers** and best practices
- **🎯 Full Accessibility Support** - WCAG 2.1 AA compliant
  - Screen reader compatibility
  - Keyboard navigation
  - High contrast support
  - Focus management
  - ARIA labels and live regions
  - Touch-friendly mobile interface

## 🛠️ Development

### Prerequisites
- Node.js 18+
- npm or yarn

### Setup
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Type checking
npm run type-check

# Linting
npm run lint
```

### Development URLs
- **App**: http://localhost:5173
- **Health Check**: http://localhost:5173/health

## 🏗️ Production Build

```bash
# Build for production
npm run build

# Start production server
npm run start

# Build and start (preview)
npm run preview
```

### Production URLs
- **App**: http://localhost:3000
- **Health Check**: http://localhost:3000/health

## 📦 Build Output

```
dist/
├── client/                 # Client-side assets
│   ├── index.html         # HTML template
│   └── assets/            # Optimized JS, CSS, images
│       ├── index-[hash].js    # Main bundle (~161KB)
│       └── index-[hash].css   # Styles (~13KB)
└── server/                # Server-side bundle
    └── entry-server.js    # SSR entry point (~35KB)
```

## 🐳 Docker Deployment

### Local Docker
```bash
# Build and run with npm scripts
npm run docker:build
npm run docker:run

# Or use docker-compose
npm run docker:compose
```

### Manual Docker Commands
```bash
# Build image
docker build -t ssr-react-app .

# Run container
docker run -p 3000:3000 \
  -e NODE_ENV=production \
  -e PORT=3000 \
  ssr-react-app

# With docker-compose
docker-compose up --build
```

## 🌐 Cloud Deployment

### Quick Deploy Options

#### **Vercel** (Recommended for simplicity)
```bash
npm i -g vercel
vercel --prod
```

#### **Railway**
```bash
npm i -g @railway/cli
railway login
railway link
railway up
```

#### **Render**
1. Connect GitHub repository
2. Build Command: `npm run build`
3. Start Command: `npm run start`
4. Environment: `NODE_ENV=production`

### Container Platforms

#### **AWS ECS/Fargate**
```bash
# Build and push to ECR
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin [ECR_URI]
docker tag ssr-react-app:latest [ECR_URI]/ssr-react-app:latest
docker push [ECR_URI]/ssr-react-app:latest
```

#### **Google Cloud Run**
```bash
gcloud builds submit --tag gcr.io/[PROJECT_ID]/ssr-react-app
gcloud run deploy --image gcr.io/[PROJECT_ID]/ssr-react-app --platform managed
```

#### **Azure Container Instances**
```bash
az container create \
  --resource-group myResourceGroup \
  --name ssr-react-app \
  --image ssr-react-app:latest \
  --dns-name-label ssr-react-unique \
  --ports 3000
```

## 🔧 Configuration

### Environment Variables

```bash
# Required
NODE_ENV=production
PORT=3000

# Optional API Configuration
API_BASE_URL=https://your-api.com
API_KEY=your-api-key

# Monitoring (optional)
SENTRY_DSN=your-sentry-dsn
```

### Production Features

- ✅ **Security Headers**: X-Frame-Options, X-XSS-Protection, etc.
- ✅ **Static Asset Caching**: 1 year for assets, 1 day for HTML
- ✅ **Gzip Compression**: Automatic compression for text assets
- ✅ **Health Checks**: `/health` endpoint for monitoring
- ✅ **Error Handling**: Graceful fallbacks for SSR failures
- ✅ **Rate Limiting**: Configured in Nginx proxy
- ✅ **Source Maps**: Available for debugging

## 📊 Monitoring

### Health Check
```bash
curl https://your-domain.com/health
```

Response:
```json
{
  "status": "healthy",
  "timestamp": "2025-11-02T20:45:00.000Z",
  "version": "1.0.0"
}
```

### Recommended Monitoring Tools
- **Error Tracking**: Sentry, Bugsnag
- **Logging**: Winston, Pino
- **APM**: New Relic, DataDog
- **Uptime**: Pingdom, UptimeRobot

## 🏗️ Architecture

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   Nginx Proxy   │────│  Express Server │────│  React SSR App  │
│  (Rate Limiting)│    │  (Production)   │    │  (TypeScript)   │
└─────────────────┘    └─────────────────┘    └─────────────────┘
         │                       │                       │
         │                       │                       │
    ┌────▼────┐              ┌───▼───┐              ┌────▼────┐
    │ Static  │              │Health │              │ Client  │
    │ Assets  │              │Check  │              │ Hydrate │
    └─────────┘              └───────┘              └─────────┘
```

## 🚨 Troubleshooting

### Common Issues

1. **Module not found in production**
   ```bash
   # Ensure dependencies are in production dependencies
   npm install --save package-name
   ```

2. **CSS not loading**
   ```bash
   # Check static asset paths
   ls -la dist/client/assets/
   ```

3. **SSR errors**
   ```bash
   # Check server logs
   docker logs ssr-react-app
   ```

4. **Memory issues**
   ```bash
   # Increase Node.js memory limit
   NODE_OPTIONS="--max-old-space-size=4096" npm run start
   ```

### Debug Commands
```bash
# Local production test
npm run preview

# Check bundle sizes
npm run build && du -sh dist/*

# Container logs
docker logs -f ssr-react-app

# Health check
curl -v http://localhost:3000/health
```

## 📁 Project Structure

```
src/
├── types.ts              # TypeScript definitions
├── App.tsx              # Main application component
├── UniversalBooking.tsx # Booking component
├── ErrorBoundary.tsx    # Error handling
├── ErrorPageComponent.tsx # Error UI
├── LoadingComponent.tsx  # Loading states
├── entry-client.tsx     # Client hydration
├── entry-server.tsx     # SSR entry
└── *.css               # Component styles

# Build & Deploy
├── server.ts            # Development server
├── server.prod.ts       # Production server
├── Dockerfile          # Container definition
├── docker-compose.yml  # Multi-service setup
├── nginx.conf          # Reverse proxy config
└── DEPLOYMENT.md       # Detailed deployment guide
```

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Run tests: `npm run type-check`
5. Build: `npm run build`
6. Submit a pull request

## 📄 License

MIT License - see LICENSE file for details

---

## ♿ Accessibility

This application is built with comprehensive accessibility support following WCAG 2.1 AA guidelines.

### 🧪 Testing Accessibility

```bash
# Run full accessibility test suite
npm run accessibility:test

# Lighthouse accessibility audit
npm run accessibility:audit

# axe-core accessibility testing
npm run accessibility:axe
```

### 🎯 Accessibility Features

- **Screen Reader Support**: Compatible with NVDA, JAWS, VoiceOver, TalkBack
- **Keyboard Navigation**: Full keyboard access with visible focus indicators
- **ARIA Implementation**: Proper landmarks, live regions, and descriptive labels
- **Visual Accessibility**: High contrast support, reduced motion options
- **Mobile Accessibility**: Touch-friendly interface with 44px minimum touch targets
- **Form Accessibility**: Proper labeling and error announcements

See [ACCESSIBILITY.md](./ACCESSIBILITY.md) for detailed documentation.

---

## 🚀 Quick Start Commands

```bash
# Development
npm install && npm run dev

# Production Local Test
npm run preview

# Docker Deployment
npm run docker:compose

# Cloud Deployment (Vercel)
npx vercel --prod

# Accessibility Testing
npm run accessibility:test
```

**🎉 Your SSR React TypeScript application is ready for production!**
