# Quick Start Guide

Get your portfolio website up and running in 5 minutes!

## ⚡ Super Quick Setup (Docker)

```bash
# 1. Clone repository
git clone https://github.com/aiyu-ayaan/Aiyu.git
cd Aiyu

# 2. Configure environment
cp .env.example .env
# Edit .env with your credentials

# 3. Generate secrets
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log('MONGO_ROOT_PASSWORD=' + require('crypto').randomBytes(32).toString('hex'))"
node -e "console.log('BLOG_API_KEY=' + require('crypto').randomBytes(32).toString('hex'))"
# Copy these to .env file

# 4. Start Docker
npm run docker:build
npm run docker:up

# 5. Seed database (REQUIRED - FIRST TIME ONLY)
curl http://localhost:3000/api/seed

# 6. Access your site
# Main Site: http://localhost:3000
# Admin Panel: http://localhost:3000/admin
```

## 🚨 CRITICAL: First Time Setup

### Step 1: Seed the Database

After Docker is running, you **MUST** seed the database:

**Using Browser:**
- Navigate to: `http://localhost:3000/api/seed`
- Wait for: `{"message": "Database seeded successfully"}`

**Using Command Line:**
```bash
curl http://localhost:3000/api/seed
```

### What Gets Seeded?

- ✅ Home page content (name, roles, tagline)
- ✅ Sample projects (3-4 example projects)
- ✅ About section (bio, skills, experience)
- ✅ Header navigation links
- ✅ Social media links (GitHub, LinkedIn, etc.)
- ✅ Default configuration

### ⚠️ Important Warnings

- **Run ONLY ONCE** during initial setup
- Running again will **DELETE ALL DATA** and reset to defaults
- After seeding, customize via Admin Panel
- Backup before running seed again

## 📋 Minimal .env Configuration

Update these in your `.env` file:

```env
# MongoDB (use your generated password)
MONGODB_URI=mongodb://admin:YOUR_GENERATED_PASSWORD@mongodb:27017/aiyu?authSource=admin
MONGO_ROOT_PASSWORD=YOUR_GENERATED_PASSWORD

# Admin Login
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!

# Security (use generated secrets)
JWT_SECRET=your_64_character_generated_secret
BLOG_API_KEY=your_32_character_generated_key

# Basic Info
NEXT_PUBLIC_BASE_URL=http://localhost:3000
NEXT_PUBLIC_AUTHOR_NAME=Your Name
```

## 🎯 Quick Customization

After seeding and login:

1. **Admin Panel** → `http://localhost:3000/admin`
   - Login: `admin` / Your password from `.env`

2. **Update Home Page**
   - Admin Panel → Home
   - Edit name, roles, tagline

3. **Add Your Projects**
   - Admin Panel → Projects
   - Click "Add New Project"
   - Fill in details, upload images

4. **Customize About**
   - Admin Panel → About
   - Update bio, skills, experience

5. **Choose Theme**
   - Admin Panel → Themes
   - Select from 21 pre-built themes

## 🔍 Verify Installation

Check everything works:

```bash
# 1. Check containers running
docker ps

# 2. Check logs
npm run docker:logs

# 3. Verify security
npm run docker:verify

# 4. Test endpoints
curl http://localhost:3000
curl http://localhost:3000/api/health
curl http://localhost:3000/api/projects
```

## 🚨 Troubleshooting Quick Fixes

### Problem: Blank pages or no content
**Solution**: You forgot to seed! Run `curl http://localhost:3000/api/seed`

### Problem: Can't login to admin
**Solution**: Check `ADMIN_USERNAME` and `ADMIN_PASSWORD` in `.env`

### Problem: MongoDB connection failed
**Solution**: Password in `MONGODB_URI` must match `MONGO_ROOT_PASSWORD`

### Problem: Port 3000 in use
**Solution**: 
```bash
# Windows
netstat -ano | findstr :3000
taskkill /PID [PID] /F

# Linux/Mac
lsof -ti :3000 | xargs kill -9
```

### Problem: Docker build fails
**Solution**:
```bash
npm run docker:clean
npm run docker:build
```

## 📚 Next Steps

- **[Full Installation Guide](Installation-Guide)** - Detailed instructions
- **[Admin Panel Guide](Admin-Panel)** - Manage your content
- **[Configuration Guide](Configuration)** - Advanced settings
- **[Deployment Guide](Deployment-Guide)** - Go to production

## 💡 Pro Tips

1. **Backup before seeding again**: Seeding deletes all data!
2. **Use strong passwords**: Generate with crypto
3. **Enable HTTPS in production**: Use Let's Encrypt
4. **Setup automated backups**: Daily at 2 AM
5. **Monitor logs regularly**: `npm run docker:logs`

## 🆘 Need Help?

- **[Common Issues](Common-Issues)** - Quick solutions
- **[GitHub Issues](https://github.com/aiyu-ayaan/Aiyu/issues)** - Report bugs
- **Email**: ayaan35200@gmail.com

---

**Estimated Time**: 5 minutes for basic setup, 30 minutes for full customization

**That's it!** Your portfolio is now live at `http://localhost:3000` 🎉

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **Next: [Installation Guide](Installation-Guide) →**
