# Installation Guide

This guide will walk you through the process of installing and setting up the Portfolio Website project on your local machine or server.

## 📋 Prerequisites

Before you begin, ensure you have the following installed:

### For Docker Installation (Recommended)
- **Docker Engine**: 20.10+ ([Install Docker](https://docs.docker.com/get-docker/))
- **Docker Compose**: v2.0+ (included with Docker Desktop)
- **System Requirements**: 
  - 2GB+ available RAM
  - 1 CPU core minimum
  - 5GB disk space

### For Manual Installation
- **Node.js**: 18.17+ or 20.0+ ([Download Node.js](https://nodejs.org/))
- **npm**: 9.0+ (comes with Node.js)
- **MongoDB**: 6.0+ running locally or remote instance ([MongoDB Installation](https://docs.mongodb.com/manual/installation/))

## 🐳 Docker Installation (Recommended)

The fastest and most secure way to run this application is using Docker. Everything is pre-configured!

### Step 1: Clone the Repository

```bash
git clone https://github.com/aiyu-ayaan/Aiyu.git
cd Aiyu
```

### Step 2: Configure Environment Variables

Copy the example environment file:

```bash
cp .env.example .env
```

### Step 3: Generate Secure Credentials

**IMPORTANT**: Never use default passwords! Generate strong, random credentials:

```bash
# Generate JWT Secret (64 characters)
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"

# Generate MongoDB Password (32 characters)
node -e "console.log('MONGO_ROOT_PASSWORD=' + require('crypto').randomBytes(32).toString('hex'))"

# Generate Blog API Key (32 characters)
node -e "console.log('BLOG_API_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
```

### Step 4: Update .env File

Edit `.env` and update these critical variables:

```env
# MongoDB Configuration
MONGODB_URI=mongodb://admin:YOUR_GENERATED_PASSWORD@mongodb:27017/aiyu?authSource=admin
MONGO_ROOT_USERNAME=admin
MONGO_ROOT_PASSWORD=YOUR_GENERATED_PASSWORD  # Must match password in MONGODB_URI!

# Admin Credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!  # Change this! (min 12 chars)

# JWT Secret (paste generated value)
JWT_SECRET=your_64_character_generated_secret

# Blog API Key (paste generated value)
BLOG_API_KEY=your_32_character_generated_key

# SEO Configuration
NEXT_PUBLIC_BASE_URL=http://localhost:3000  # Or your domain
NEXT_PUBLIC_AUTHOR_NAME=Your Name  # Your name for SEO

# Optional: n8n Webhook for contact form
NEXT_PUBLIC_N8N_WEBHOOK_URL=https://your-n8n-instance/webhook/contact
```

### Step 5: Build and Start the Application

```bash
# Build with security hardening
npm run docker:build

# Start all services (app + MongoDB)
npm run docker:up

# View logs
npm run docker:logs
```

### Step 6: Verify Security (CRITICAL)

```bash
npm run docker:verify
```

All security checks must pass! This verifies:
- ✅ /tmp directory is non-executable (crypto miner prevention)
- ✅ Read-only filesystem is enabled
- ✅ Resource limits are active
- ✅ Container is running as non-root user

### Step 7: Seed Initial Data (REQUIRED - First Time Only)

🚨 **CRITICAL STEP**: Before accessing the site, you MUST seed the database with initial data:

**Option 1: Using Browser**
1. Open your browser
2. Navigate to: `http://localhost:3000/api/seed`
3. Wait for response: `{"message": "Database seeded successfully"}`

**Option 2: Using curl**
```bash
curl http://localhost:3000/api/seed
```

**What does this do?**
This endpoint populates your database with:
- ✅ Default home page content (name, roles, code snippets)
- ✅ Sample projects with descriptions and links
- ✅ About section (bio, skills, experiences, education)
- ✅ Header navigation links
- ✅ Social media links
- ✅ Initial configuration settings

**⚠️ IMPORTANT WARNINGS**:
- **Run this ONLY ONCE** during initial setup
- Running it again will **DELETE ALL YOUR DATA** and reset to defaults
- If you accidentally run it again, restore from backup
- After seeding, you can customize everything via Admin Panel

**Expected Response**:
```json
{
  "message": "Database seeded successfully"
}
```

**If you get an error**:
- Verify MongoDB is running: `docker ps | grep mongodb`
- Check database connection in logs: `npm run docker:logs`
- Ensure `MONGODB_URI` is correct in `.env`

### Step 8: Access Your Portfolio

- **Main Site**: [http://localhost:3000](http://localhost:3000)
- **Admin Panel**: [http://localhost:3000/admin](http://localhost:3000/admin)
  - Username: `admin` (or your configured username)
  - Password: Your `ADMIN_PASSWORD` from `.env`

## 💻 Manual Installation

If you prefer to run the project without Docker:

### Step 1: Install Dependencies

```bash
# Clone the repository
git clone https://github.com/aiyu-ayaan/Aiyu.git
cd Aiyu

# Install Node.js dependencies
npm install
```

### Step 2: Setup MongoDB

You need a running MongoDB instance. Choose one of the following options:

#### Option A: Local MongoDB

```bash
# Install MongoDB Community Edition
# https://docs.mongodb.com/manual/installation/

# Start MongoDB service
mongod --dbpath /path/to/your/data/directory
```

#### Option B: MongoDB Atlas (Cloud)

1. Create a free cluster at [MongoDB Atlas](https://www.mongodb.com/cloud/atlas)
2. Get your connection string
3. Update `.env` file with the connection string

### Step 3: Configure Environment

```bash
cp .env.example .env
```

Update `.env` for local development:

```env
# For LOCAL MongoDB (not Docker)
MONGODB_URI=mongodb://localhost:27017/aiyu

# Admin Credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!

# Generate these with crypto
JWT_SECRET=your_generated_jwt_secret
BLOG_API_KEY=your_generated_blog_api_key

# SEO Configuration
NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_AUTHOR_NAME=Your Name
```

### Step 4: Generate Secure Secrets

```bash
# Generate JWT Secret
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"

# Generate Blog API Key
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"
```

Copy the generated values into your `.env` file.

### Step 5: Run Development Server

```bash
npm run dev
```

The application will start at [http://localhost:3000](http://localhost:3000) with hot-reload enabled (Turbopack).

### Step 6: Seed Initial Data (REQUIRED)

🚨 **IMPORTANT**: Seed the database with initial data:

```bash
# Start the dev server first
npm run dev

# Then in another terminal or browser, visit:
curl http://localhost:3000/api/seed
```

**Expected Response**: `{"message": "Database seeded successfully"}`

### Step 7: Build for Production

```bash
npm run build
npm run start
```

## 🔍 Verification Steps

After installation, verify everything is working:

1. **Seed the database**: Visit `http://localhost:3000/api/seed` and confirm success message
2. **Access the main site**: [http://localhost:3000](http://localhost:3000)
3. **Login to admin panel**: [http://localhost:3000/admin](http://localhost:3000/admin)
4. **Check database connection**: View logs for MongoDB connection success
5. **Test image uploads**: Upload an image in the gallery section
6. **Create a test project**: Add a project in the admin panel
7. **Verify contact form**: Submit a test message

## 🎯 Post-Installation Steps

Once installed, follow these steps to customize your portfolio:

1. **Seed Database** (REQUIRED): Visit `http://localhost:3000/api/seed` to populate initial data
2. **Login to Admin Panel**: Navigate to `/admin` and login with your credentials
3. **Update Home Content**: Edit hero section, tagline, and "Open to Work" status
4. **Configure About Page**: Add your biography, skills, and experience
5. **Add Projects**: Create project entries with descriptions, images, and links
6. **Setup GitHub Integration**: Add GitHub token to fetch repository statistics
7. **Choose a Theme**: Select or customize a theme that matches your brand
8. **Configure SEO**: Update meta tags, analytics, and sitemap settings
9. **Setup Contact Form**: Configure n8n webhook (optional)

## 🛠️ Available Scripts

After installation, you can use these npm scripts:

```bash
# Development
npm run dev              # Start development server with Turbopack
npm run build            # Build production bundle
npm run start            # Start production server
npm run lint             # Run ESLint

# Docker Operations
npm run docker:build     # Build Docker images
npm run docker:up        # Start Docker containers
npm run docker:down      # Stop Docker containers
npm run docker:logs      # View container logs
npm run docker:restart   # Restart containers
npm run docker:clean     # Remove containers and volumes

# Security & Maintenance
npm run security-check   # Run security checks
npm run docker:verify    # Verify Docker security configuration
npm run emergency:cleanup # Emergency cleanup script (if compromised)
```

## 🚨 Troubleshooting

### Docker Issues

**Problem**: Docker containers won't start
```bash
# Check Docker is running
docker --version
docker-compose --version

# View container logs
npm run docker:logs

# Restart containers
npm run docker:restart
```

**Problem**: Port 3000 already in use
```bash
# Find process using port 3000
netstat -ano | findstr :3000  # Windows
lsof -i :3000                 # Mac/Linux

# Kill the process or change port in docker-compose.yml
```

### MongoDB Issues

**Problem**: MongoDB connection failed
```bash
# Check MongoDB is running
docker ps | grep mongodb

# Check connection string in .env
# Ensure password matches between MONGODB_URI and MONGO_ROOT_PASSWORD
```

### Build Issues

**Problem**: npm install fails
```bash
# Clear cache and reinstall
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Problem**: Docker build fails
```bash
# Clean Docker system
docker system prune -a
npm run docker:clean

# Rebuild
npm run docker:build
```

## 📝 Next Steps

After successful installation:

- Read the **[Configuration Guide](Configuration)** to customize settings
- Check the **[Admin Panel Guide](Admin‐Panel)** to manage content
- Review the **[Security Guide](Security‐Guide)** for production deployment

## 🤝 Need Help?

If you encounter issues during installation:

- Check the **[Common Issues](Common-Issues)** page
- Search existing [GitHub Issues](https://github.com/aiyu-ayaan/Aiyu/issues)
- Ask in [GitHub Discussions](https://github.com/aiyu-ayaan/Aiyu/discussions)
- Contact the maintainer at ayaan35200@gmail.com

---

**Next**: [Configuration Guide](Configuration) →

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **[← Previous: Quick Start](Quick-Start)** | **Next: [Configuration](Configuration) →**
