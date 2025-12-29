# Configuration Guide

This guide covers all configuration options for the Portfolio Website project, including environment variables, database settings, and application configuration.

## 📋 Environment Variables

All configuration is managed through environment variables in the `.env` file.

### Core Configuration

#### MongoDB Settings

```env
# MongoDB Connection String
MONGODB_URI=mongodb://admin:YOUR_PASSWORD@mongodb:27017/aiyu?authSource=admin

# MongoDB Root Credentials (for Docker)
MONGO_ROOT_USERNAME=admin
MONGO_ROOT_PASSWORD=YOUR_SECURE_PASSWORD
```

**Notes**:
- For Docker: Use `mongodb` as hostname
- For local: Use `localhost` or `127.0.0.1`
- Password in `MONGODB_URI` must match `MONGO_ROOT_PASSWORD`
- Use strong, randomly generated passwords (32+ characters)

#### Admin Authentication

```env
# Admin Panel Credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!
```

**Requirements**:
- Username: 4-20 characters, alphanumeric
- Password: Minimum 12 characters, include uppercase, lowercase, numbers, special characters

#### Security Tokens

```env
# JWT Secret for authentication (64 characters recommended)
JWT_SECRET=your_64_character_random_hex_string

# Blog API Key for automated posting (32 characters recommended)
BLOG_API_KEY=your_32_character_random_hex_string
```

**Generate Secure Tokens**:
```bash
# JWT Secret
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Blog API Key
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

### SEO & Analytics

```env
# Base URL (your domain or localhost for development)
NEXT_PUBLIC_BASE_URL=https://yourdomain.com

# Author name for SEO and meta tags
NEXT_PUBLIC_AUTHOR_NAME=Your Full Name

# Google Analytics ID (optional)
NEXT_PUBLIC_GA_ID=G-XXXXXXXXXX

# Google Search Console verification (optional)
NEXT_PUBLIC_GSC_VERIFICATION=your_verification_code
```

### External Integrations

#### n8n Webhook (Contact Form)

```env
# n8n webhook URL for contact form submissions
NEXT_PUBLIC_N8N_WEBHOOK_URL=https://your-n8n-instance.com/webhook/contact
```

**Setup**:
1. Create an n8n workflow with a webhook trigger
2. Copy the webhook URL
3. Configure email notifications in n8n
4. Add URL to `.env` file

#### GitHub Integration

```env
# GitHub Personal Access Token (for repository statistics)
GITHUB_TOKEN=ghp_your_personal_access_token

# GitHub Username (for fetching repositories)
GITHUB_USERNAME=your-github-username
```

**How to get GitHub Token**:
1. Go to GitHub Settings → Developer settings → Personal access tokens
2. Generate new token (classic)
3. Select scopes: `public_repo`, `read:user`
4. Copy token and add to `.env`

### Docker Configuration

```env
# Docker MongoDB Configuration (docker-compose.yml)
MONGO_INITDB_ROOT_USERNAME=${MONGO_ROOT_USERNAME}
MONGO_INITDB_ROOT_PASSWORD=${MONGO_ROOT_PASSWORD}
MONGO_INITDB_DATABASE=aiyu
```

**Note**: These are automatically read from environment variables.

## 🗄️ Database Configuration

### MongoDB Collections

The application uses the following MongoDB collections:

- `configs` - Global configuration settings
- `projects` - Project portfolio items
- `blogs` - Blog posts and articles
- `gallery` - Gallery images and achievements
- `messages` - Contact form submissions
- `themes` - Custom theme configurations
- `skills` - Skills and technologies
- `experiences` - Work experience timeline

### Database Indexes

Automatically created indexes:

```javascript
// Projects
{ slug: 1 }          // Unique
{ tags: 1 }
{ createdAt: -1 }

// Blogs
{ slug: 1 }          // Unique
{ status: 1 }
{ createdAt: -1 }

// Messages
{ createdAt: -1 }
{ read: 1 }
```

### Connection Pooling

Default MongoDB connection settings:

```javascript
{
  maxPoolSize: 10,
  minPoolSize: 2,
  serverSelectionTimeoutMS: 5000,
  socketTimeoutMS: 45000,
}
```

## ⚙️ Application Configuration

### Global Config (Admin Panel)

Access via Admin Panel → Config → Global Settings

#### Site Information

```javascript
{
  siteName: "Your Portfolio",
  siteDescription: "Portfolio website description",
  siteKeywords: "developer, portfolio, projects",
  siteAuthor: "Your Name",
  siteUrl: "https://yourdomain.com"
}
```

#### SEO Settings

```javascript
{
  seoTitle: "Your Name | Portfolio",
  seoDescription: "Professional portfolio showcasing projects...",
  seoKeywords: ["web developer", "full stack", "react"],
  ogImage: "/images/og-image.jpg",
  twitterHandle: "@yourusername"
}
```

#### Analytics

```javascript
{
  googleAnalyticsId: "G-XXXXXXXXXX",
  enableAnalytics: true,
  trackOutboundLinks: true
}
```

#### Feature Flags

```javascript
{
  enableBlog: true,
  enableGallery: true,
  enableContactForm: true,
  enableGitHubIntegration: true,
  openToWork: true
}
```

### Header Configuration

Access via Admin Panel → Config → Header

```javascript
{
  logo: {
    text: "Aiyu",
    image: "/logo.png" // optional
  },
  navigation: [
    { label: "Home", href: "/" },
    { label: "About", href: "/about" },
    { label: "Projects", href: "/projects" },
    { label: "Blog", href: "/blog" },
    { label: "Gallery", href: "/gallery" },
    { label: "Contact", href: "/contact" }
  ],
  showThemeToggle: true
}
```

### Footer Configuration

Access via Admin Panel → Config → Footer

```javascript
{
  copyrightText: "© 2025 Your Name. All rights reserved.",
  version: "v1.0.0",
  socialLinks: [
    { platform: "github", url: "https://github.com/yourusername" },
    { platform: "linkedin", url: "https://linkedin.com/in/yourusername" },
    { platform: "twitter", url: "https://twitter.com/yourusername" }
  ],
  footerLinks: [
    { label: "Privacy Policy", href: "/privacy" },
    { label: "Terms of Service", href: "/terms" }
  ]
}
```

## 🎨 Theme Configuration

### Built-in Themes

21 pre-built themes available:

1. VS Code Dark
2. Ocean Blue
3. Forest Green
4. Sunset Orange
5. Royal Purple
6. Monochrome
7. Dracula
8. Nord
9. Cyberpunk
10. Gruvbox
11. Solarized
12. Catppuccin
13. Tokyo Night
14. Material Ocean
15. Synthwave
16. Forest
17. Sunset
18. Aurora
19. Coral Reef
20. Espresso
21. Midnight Blue

### Custom Theme Structure

```javascript
{
  name: "Custom Theme",
  colors: {
    primary: "#3B82F6",
    secondary: "#8B5CF6",
    accent: "#F59E0B",
    background: "#0F172A",
    surface: "#1E293B",
    text: "#F1F5F9",
    textSecondary: "#94A3B8",
    border: "#334155",
    success: "#10B981",
    warning: "#F59E0B",
    error: "#EF4444"
  },
  fonts: {
    heading: "Inter, sans-serif",
    body: "Inter, sans-serif",
    mono: "Fira Code, monospace"
  },
  spacing: {
    unit: "4px"
  },
  borderRadius: {
    sm: "4px",
    md: "8px",
    lg: "12px",
    xl: "16px"
  }
}
```

## 🔧 Next.js Configuration

### next.config.mjs

```javascript
const nextConfig = {
  images: {
    domains: ['localhost', 'yourdomain.com'],
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
  experimental: {
    serverActions: true,
  },
  webpack: (config) => {
    config.resolve.fallback = { fs: false, net: false, tls: false };
    return config;
  },
};
```

## 🐳 Docker Configuration

### docker-compose.yml

```yaml
version: '3.8'

services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=production
      - MONGODB_URI=${MONGODB_URI}
    depends_on:
      - mongodb
    security_opt:
      - no-new-privileges:true
    cap_drop:
      - ALL
    read_only: true
    tmpfs:
      - /tmp:noexec,nosuid,nodev,size=512m

  mongodb:
    image: mongo:6.0
    environment:
      - MONGO_INITDB_ROOT_USERNAME=${MONGO_ROOT_USERNAME}
      - MONGO_INITDB_ROOT_PASSWORD=${MONGO_ROOT_PASSWORD}
    volumes:
      - mongodb_data:/data/db

volumes:
  mongodb_data:
```

## 📱 Image Optimization

### Sharp Configuration

```javascript
{
  quality: 80,
  format: 'webp',
  maxWidth: 1920,
  maxHeight: 1080,
  fit: 'inside',
  withoutEnlargement: true
}
```

### Upload Limits

```javascript
{
  maxFileSize: 5 * 1024 * 1024, // 5MB
  allowedTypes: ['image/jpeg', 'image/png', 'image/webp', 'image/heic'],
  maxFiles: 10
}
```

## 🔒 Security Configuration

### Rate Limiting

```javascript
{
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  skipSuccessfulRequests: false,
  skipFailedRequests: false
}
```

### CORS Configuration

```javascript
{
  origin: process.env.NEXT_PUBLIC_BASE_URL,
  methods: ['GET', 'POST', 'PUT', 'DELETE'],
  credentials: true
}
```

### Content Security Policy

```javascript
{
  'default-src': ["'self'"],
  'script-src': ["'self'", "'unsafe-eval'", "'unsafe-inline'"],
  'style-src': ["'self'", "'unsafe-inline'"],
  'img-src': ["'self'", 'data:', 'https:'],
  'font-src': ["'self'", 'data:'],
  'connect-src': ["'self'", 'https://api.github.com']
}
```

## 📝 Validation Rules

### Project Validation

```javascript
{
  title: { required: true, minLength: 3, maxLength: 100 },
  description: { required: true, minLength: 10, maxLength: 500 },
  slug: { required: true, pattern: /^[a-z0-9-]+$/ },
  tags: { required: false, maxItems: 10 }
}
```

### Blog Validation

```javascript
{
  title: { required: true, minLength: 10, maxLength: 200 },
  content: { required: true, minLength: 100 },
  status: { enum: ['draft', 'published'] }
}
```

## 🔄 Backup Configuration

### Database Export

```javascript
{
  exportPath: './backups',
  includeCollections: ['projects', 'blogs', 'gallery', 'configs'],
  format: 'json',
  compress: true
}
```

### Scheduled Backups

```bash
# Cron job for daily backups
0 2 * * * cd /path/to/app && npm run backup
```

## 📊 Monitoring Configuration

### Health Check Endpoint

```javascript
// /api/health
{
  status: 'healthy',
  timestamp: '2025-12-29T08:00:00Z',
  database: 'connected',
  uptime: 86400
}
```

## 🔗 External API Configuration

### GitHub API

```javascript
{
  baseUrl: 'https://api.github.com',
  version: '2022-11-28',
  timeout: 5000,
  retries: 3
}
```

## 📚 Additional Resources

- **[Security Guide](Security-Guide)** - Security best practices
- **[API Documentation](API-Documentation)** - API endpoints and usage
- **[Deployment Guide](Deployment-Guide)** - Production deployment

---

**Next**: [Admin Panel Guide](Admin-Panel) →

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **[← Previous: Installation](Installation-Guide)** | **Next: [Admin Panel](Admin-Panel) →**
