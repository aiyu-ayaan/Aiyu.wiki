# Installation Guide

This guide will walk you through installing and setting up Aiyu on your local machine or server.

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
- **PostgreSQL**: 17+ running locally, in Docker, or a managed instance ([PostgreSQL Downloads](https://www.postgresql.org/download/))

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
# Generate JWT Secret (64 bytes)
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"

# Generate PostgreSQL Password (24 bytes)
node -e "console.log('POSTGRES_PASSWORD=' + require('crypto').randomBytes(24).toString('hex'))"

# Generate Blog API Key (32 bytes)
node -e "console.log('BLOG_API_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
```

### Step 4: Update .env File

Edit `.env` and update these critical variables:

```env
# PostgreSQL Configuration — Prisma reads DATABASE_URL; the POSTGRES_* vars
# provision the Postgres container and must stay in sync with it.
# Use host "postgres" inside Docker Compose, "localhost" for host-based dev.
DATABASE_URL=postgresql://aiyu:YOUR_GENERATED_PASSWORD@postgres:5432/aiyu?schema=public
POSTGRES_USER=aiyu
POSTGRES_PASSWORD=YOUR_GENERATED_PASSWORD   # Must match the password in DATABASE_URL!
POSTGRES_DB=aiyu

# Admin Credentials
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!  # Change this! (min 12 chars)

# JWT Secret (paste generated value) — the app refuses to start without this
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
# Pull/build images per docker-compose.yml
npm run docker:build

# Start all services (app + Postgres + Nginx)
npm run docker:up

# View logs
npm run docker:logs
```

> Want to build the app image from source instead of pulling the published
> one? Use `npm run docker:up:dev`, which runs `docker-compose-local.yml`
> (has a local `build:` context) instead of the default `docker-compose.yml`.

The app container runs `prisma migrate deploy` automatically on startup
(`RUN_MIGRATIONS=true`), so the schema is created against your Postgres
service — no manual migration step needed for Docker installs.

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

🚨 **CRITICAL STEP**: Before the site has any content, seed the database.
Log into the admin panel first ([http://localhost/admin](http://localhost/admin)
with your `ADMIN_USERNAME`/`ADMIN_PASSWORD`) so a session cookie is set, then:

```bash
curl http://localhost/api/seed --cookie "session=<value-from-browser-devtools>"
```

Or just visit `http://localhost/api/seed` in the same browser tab you're
logged into the admin panel in.

**What does this do?**
This endpoint populates your database with:
- ✅ Default home page content (name, roles, code snippets)
- ✅ Sample projects and deployments with descriptions and links
- ✅ About section (bio, skills, experiences, education)
- ✅ Header navigation links
- ✅ Social media links
- ✅ Initial configuration (only if no `Config` row exists yet)

**⚠️ IMPORTANT WARNINGS**:
- Running it again **deletes and re-creates** Projects/Deployments/About/Home/Header/Social
- If you accidentally run it again, restore from an Admin Panel → Database export
- After seeding, customize everything via the Admin Panel

**Expected Response**:
```json
{"success": true, "message": "Database seeded successfully"}
```

**If you get an error**:
- `401 Unauthorized` — you're not logged in and `SEED_SECRET` isn't set; see [Database Seeding](Database-Seeding)
- Otherwise — verify Postgres is running: `docker ps | grep postgres`, check `npm run docker:logs`

### Step 8: Access Your Portfolio

- **Main Site**: [http://localhost](http://localhost) (Nginx-proxied port 80 in the default Compose setup)
- **Admin Panel**: [http://localhost/admin](http://localhost/admin)
  - Username: your `ADMIN_USERNAME`
  - Password: your `ADMIN_PASSWORD` from `.env`

## 💻 Manual Installation (host + Dockerized Postgres)

If you prefer to run Next.js directly on your machine, with only Postgres in Docker:

### Step 1: Install Dependencies

```bash
git clone https://github.com/aiyu-ayaan/Aiyu.git
cd Aiyu
npm install   # postinstall runs `prisma generate`
```

### Step 2: Start PostgreSQL

```bash
# Spins up Postgres (+ optional pgAdmin) via docker-compose-dev.yml
npm run db:up
```

Prefer a fully local install instead of Docker? Install
[PostgreSQL 17](https://www.postgresql.org/download/) directly and create a
database/role matching the `DATABASE_URL` below.

### Step 3: Configure Environment

```bash
cp .env.example .env.local   # set DATABASE_URL host to "localhost"
```

```env
DATABASE_URL=postgresql://aiyu:YOUR_PASSWORD@localhost:5432/aiyu?schema=public

ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!

JWT_SECRET=your_generated_jwt_secret
BLOG_API_KEY=your_generated_blog_api_key

NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_AUTHOR_NAME=Your Name
```

### Step 4: Generate Secure Secrets

```bash
node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"   # JWT_SECRET
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"   # BLOG_API_KEY
```

Copy the generated values into your `.env.local` file.

### Step 5: Apply the Database Schema

```bash
npx prisma migrate deploy
```

### Step 6: Run Development Server

```bash
npm run dev
```

The application starts at [http://localhost:3000](http://localhost:3000) with hot-reload enabled (Turbopack).

### Step 7: Seed Initial Data (REQUIRED)

```bash
npm run db:seed
```

This seeds directly via Prisma — no login or running server required. See
[Database Seeding](Database-Seeding) for the HTTP-endpoint alternative.

### Step 8: Build for Production

```bash
npm run build
npm run start
```

## 🔍 Verification Steps

After installation, verify everything is working:

1. **Seed the database**: `npm run db:seed` and confirm the success message
2. **Access the main site**: [http://localhost:3000](http://localhost:3000)
3. **Login to admin panel**: [http://localhost:3000/admin](http://localhost:3000/admin)
4. **Check database connection**: `npm run db:studio` to browse data in Prisma Studio
5. **Test image uploads**: Upload an image in the gallery section
6. **Create a test project**: Add a project in the admin panel
7. **Verify contact form**: Submit a test message

## 🎯 Post-Installation Steps

Once installed, follow these steps to customize your portfolio:

1. **Seed Database** (REQUIRED): `npm run db:seed` to populate initial data
2. **Login to Admin Panel**: Navigate to `/admin` and login with your credentials
3. **Update Home Content**: Edit hero section, tagline, and "Open to Work" status
4. **Configure About Page**: Add your biography, skills, and experience
5. **Add Projects**: Create project entries with descriptions, images, and links
6. **Setup GitHub Integration**: Add a GitHub token to fetch repository statistics
7. **Choose a Theme**: Select or customize a theme that matches your brand
8. **Configure SEO**: Update meta tags, analytics, and sitemap settings
9. **Setup Contact Form**: Configure n8n webhook (optional)

## 🛠️ Available Scripts

After installation, you can use these npm scripts:

```bash
# Development
npm run dev              # Start development server with Turbopack
npm run build             # Build production bundle
npm run start             # Start production server
npm run lint               # Run ESLint

# Database (Prisma)
npm run db:generate       # Regenerate the Prisma client
npm run db:migrate         # Create/apply a dev migration
npm run db:migrate:deploy  # Apply pending migrations (production-safe)
npm run db:studio          # Open Prisma Studio
npm run db:seed            # Seed initial content
npm run db:up / db:down    # Start/stop the dev Postgres + pgAdmin stack

# Docker Operations
npm run docker:build      # Build/pull images (docker-compose.yml)
npm run docker:up         # Start containers (docker-compose.yml)
npm run docker:up:dev     # Build from source + start (docker-compose-local.yml)
npm run docker:up:prod    # Start production stack with .env.production
npm run docker:down       # Stop containers
npm run docker:logs       # View app container logs

# Security & Maintenance
npm run security-check    # Run the Node-based security health check
npm run docker:verify     # Verify Docker security configuration (bash script)
npm run emergency:cleanup # Emergency cleanup script (if compromised)
```

## 🚨 Troubleshooting

### Docker Issues

**Problem**: Docker containers won't start
```bash
docker --version
docker compose version

npm run docker:logs

# Stop and start again
npm run docker:down
npm run docker:up
```

**Problem**: Port 80/3000 already in use
```bash
netstat -ano | findstr :3000  # Windows
lsof -i :3000                 # Mac/Linux

# Or override the port via .env (NGINX_HTTP_PORT / APP_PORT) and restart
```

### PostgreSQL Issues

**Problem**: Database connection failed
```bash
# Check Postgres is running
docker ps | grep postgres

# Check DATABASE_URL in .env — host must be "postgres" inside Compose,
# "localhost" for host-based dev. Password must match POSTGRES_PASSWORD.
```

### Build Issues

**Problem**: npm install fails
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Problem**: Docker build fails
```bash
docker system prune -a
npm run docker:down
npm run docker:build
```

## 📝 Next Steps

After successful installation:

- Read the **[Configuration Guide](Configuration)** to customize settings
- Check the **[Admin Panel Guide](Admin-Panel)** to manage content
- Review the **[Security Guide](Security-Guide)** for production deployment

## 🤝 Need Help?

If you encounter issues during installation:

- Check the **[Common Issues](Common-Issues)** page
- Search existing [GitHub Issues](https://github.com/aiyu-ayaan/Aiyu/issues)
- Ask in [GitHub Discussions](https://github.com/aiyu-ayaan/Aiyu/discussions)
- Contact the maintainer at ayaan35200@gmail.com

---

**[← Previous: Quick Start](Quick-Start)** | **Next: [Configuration](Configuration) →**
