# Database Seeding Guide

## 🚨 CRITICAL: First Time Setup

### What is Database Seeding?

Database seeding populates your empty MongoDB database with initial data required for the portfolio website to function properly. Without seeding, your website will show blank pages.

### When to Seed

- ✅ **First time installation** - REQUIRED
- ✅ **After database reset** - If you manually cleared MongoDB
- ✅ **Development/testing** - To quickly reset to default state
- ❌ **After customization** - WARNING: Seeding deletes all your custom content!

## 📋 How to Seed the Database

### Method 1: Browser (Easiest)

1. Ensure your application is running:
   ```bash
   # Docker
   npm run docker:up
   
   # OR Manual
   npm run dev
   ```

2. Open your browser and navigate to:
   ```
   http://localhost:3000/api/seed
   ```

3. Wait for the response:
   ```json
   {"message": "Database seeded successfully"}
   ```

### Method 2: Command Line (curl)

```bash
# For local development
curl http://localhost:3000/api/seed

# For production server
curl https://yourdomain.com/api/seed
```

### Method 3: Postman/Thunder Client

- **Method**: GET
- **URL**: `http://localhost:3000/api/seed`
- **Headers**: None required
- **Expected Response**: 200 OK with `{"message": "Database seeded successfully"}`

## 📦 What Gets Seeded?

The seed endpoint populates the following data:

### 1. Home Page Content
- Name and display name
- Roles/taglines (e.g., "Full Stack Developer", "Android Developer")
- GitHub profile link
- Code snippets for the hero section animation

**Example Data**:
```javascript
{
  name: "Ayaan",
  homeRoles: ["Full Stack Developer", "Android Developer", "Open Source Enthusiast"],
  githubLink: "https://github.com/aiyu-ayaan",
  codeSnippets: [/* code examples */]
}
```

### 2. About Section
- Full name and professional title
- Professional summary/biography
- Skills grid (technologies and tools)
- Work experience timeline
- Education history
- Certifications and achievements

**Example Skills**:
- Frontend: React, Next.js, Tailwind CSS
- Backend: Node.js, MongoDB, PostgreSQL
- Mobile: Android, Kotlin, Jetpack Compose
- Tools: Git, Docker, VS Code

### 3. Sample Projects
- 3-4 example portfolio projects
- Each with title, description, images
- Tech stack and tags
- GitHub repository links
- Live demo URLs (example links)

**Example Project**:
```javascript
{
  title: "E-Commerce Platform",
  description: "Full-stack shopping application",
  techStack: ["React", "Node.js", "MongoDB", "Stripe"],
  tags: ["web", "fullstack", "ecommerce"],
  status: "published",
  featured: true
}
```

### 4. Header Navigation
- Navigation menu links
- Contact button configuration

**Default Navigation**:
- Home (/)
- About (/about)
- Projects (/projects)
- Blog (/blog)
- Gallery (/gallery)
- Contact (/contact)

### 5. Social Media Links
- GitHub
- LinkedIn
- Instagram
- Email
- (Configurable with icon names)

**Example Social Links**:
```javascript
[
  { name: "GitHub", url: "https://github.com/aiyu-ayaan", iconName: "FaGithub" },
  { name: "LinkedIn", url: "https://linkedin.com/in/aiyu/", iconName: "FaLinkedin" },
  { name: "Instagram", url: "https://instagram.com/aiyu.dev_/", iconName: "FaInstagram" },
  { name: "Email", url: "mailto:aiyu.ayaan@gmail.com", iconName: "FaEnvelope" }
]
```

## ⚠️ Important Warnings

### 🔴 Data Loss Warning

**Running the seed endpoint will:**
- ❌ **DELETE ALL EXISTING DATA** in the following collections:
  - Projects (all your portfolio projects)
  - About section (your custom bio and skills)
  - Home content (your personalized hero section)
  - Header navigation (custom menu items)
  - Social links (your profile links)

- ✅ **PRESERVE** the following:
  - Blogs (not affected by seeding)
  - Gallery images (not affected by seeding)
  - Contact messages (not affected by seeding)
  - User authentication settings
  - Theme configurations
  - Other custom configurations

### 🛡️ Before Seeding (After Initial Setup)

If you need to seed again after customization:

1. **Backup your database**:
   ```bash
   # Via Admin Panel
   Admin Panel → Database → Export Database
   
   # OR via command line
   docker exec aiyu-mongodb mongodump --out /backup
   ```

2. **Document your changes**: Take screenshots or notes of custom content

3. **Proceed with caution**: Only seed if you're sure you want to reset

## 🔧 Troubleshooting

### Error: "Database seeding failed"

**Possible Causes**:
1. MongoDB is not running
2. Database connection error
3. Invalid seed data files

**Solutions**:
```bash
# Check MongoDB status
docker ps | grep mongodb

# Check connection in logs
npm run docker:logs | grep -i mongo

# Verify MONGODB_URI in .env
cat .env | grep MONGODB_URI

# Restart MongoDB
docker restart aiyu-mongodb
```

### Error: "Connection timeout"

**Solution**:
```bash
# Wait for containers to fully start
sleep 10

# Then try seeding again
curl http://localhost:3000/api/seed
```

### Success but Pages Still Blank

**Solutions**:
1. **Clear browser cache**:
   - Ctrl+Shift+Delete (Chrome/Edge)
   - Clear all cached data

2. **Hard refresh**:
   - Ctrl+F5 (Windows)
   - Cmd+Shift+R (Mac)

3. **Check database**:
   ```bash
   # Connect to MongoDB
   docker exec -it aiyu-mongodb mongosh
   
   # In mongosh:
   use aiyu
   db.projects.countDocuments()  # Should show > 0
   db.abouts.countDocuments()    # Should show > 0
   ```

### Seed Data Not Appearing

**Check API Response**:
```bash
# Verbose curl output
curl -v http://localhost:3000/api/seed

# Should return 200 status code
# Response body: {"message": "Database seeded successfully"}
```

**Check Logs**:
```bash
npm run docker:logs

# Look for errors in seed endpoint
```

## 🔄 Re-seeding Process

If you need to reset to default data:

### Step 1: Backup (If Needed)
```bash
# Export current data via Admin Panel
Admin Panel → Database → Export Database → Download JSON
```

### Step 2: Run Seed Endpoint
```bash
curl http://localhost:3000/api/seed
```

### Step 3: Verify
- Visit `http://localhost:3000`
- Check homepage shows default content
- Login to admin panel and verify projects exist

### Step 4: Customize Again
- Update content via Admin Panel
- Upload new images
- Configure settings

## 📝 Customizing Seed Data

The seed data comes from files in `src/app/data/`:

```
src/app/data/
├── projectsData.js      # Sample projects
├── aboutData.js         # About section content
├── homeScreenData.js    # Home page content
├── headerData.js        # Navigation links
└── siteData.js          # Social media links
```

**To customize default seed data**:
1. Edit these files before seeding
2. Modify the example projects, skills, experience
3. Run seed endpoint to populate with custom defaults

**Example: Edit projectsData.js**
```javascript
export default [
  {
    title: "My Custom Project",
    description: "A project I built",
    techStack: ["React", "TypeScript"],
    tags: ["web", "frontend"],
    status: "published",
    featured: true
  },
  // Add more projects...
];
```

## 🚀 Production Deployment

### First Time Production Setup

1. **Deploy application** to VPS/cloud
2. **Configure environment** variables
3. **Start services**:
   ```bash
   docker-compose up -d --build
   ```

4. **Seed production database**:
   ```bash
   curl https://yourdomain.com/api/seed
   ```

5. **Verify**: Visit your domain and check content loads

6. **Secure the endpoint** (optional):
   - Add authentication check in `/api/seed/route.js`
   - Use API key or admin JWT token
   - Disable endpoint after seeding

### Security Consideration

**Should you disable the seed endpoint in production?**

**Yes, recommended**:
```javascript
// src/app/api/seed/route.js
export async function GET() {
  // Disable in production
  if (process.env.NODE_ENV === 'production') {
    return NextResponse.json(
      { error: 'Seed endpoint is disabled in production' },
      { status: 403 }
    );
  }
  
  // Seeding logic...
}
```

**Or require authentication**:
```javascript
export async function GET(request) {
  const authHeader = request.headers.get('authorization');
  const token = authHeader?.replace('Bearer ', '');
  
  // Verify admin token
  const isAdmin = await verifyAdminToken(token);
  if (!isAdmin) {
    return NextResponse.json({ error: 'Unauthorized' }, { status: 401 });
  }
  
  // Seeding logic...
}
```

## 📚 Additional Resources

- **[Installation Guide](Installation-Guide)** - Full setup instructions
- **[Admin Panel Guide](Admin-Panel)** - Content management
- **[API Documentation](API-Documentation)** - API endpoints
- **[Common Issues](Common-Issues)** - Troubleshooting

## ✅ Summary Checklist

- [ ] Application is running (Docker or npm dev)
- [ ] MongoDB is connected (check logs)
- [ ] Visit `http://localhost:3000/api/seed`
- [ ] Verify success message: `{"message": "Database seeded successfully"}`
- [ ] Check homepage loads with content
- [ ] Login to admin panel to customize
- [ ] **Remember**: Only seed ONCE during initial setup!

---

**Last Updated**: December 2025  
**Applies to**: Portfolio Website v1.0.0

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **[← Previous: Installation](Installation-Guide)**
