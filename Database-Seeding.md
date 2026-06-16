# Database Seeding Guide

## 🚨 CRITICAL: First Time Setup

### What is Database Seeding?

Database seeding populates your empty PostgreSQL database (via Prisma) with initial data required for the portfolio website to function properly. Without seeding, your website will show blank pages.

### When to Seed

- ✅ **First time installation** - REQUIRED
- ✅ **After a database reset** - If you ran `prisma migrate reset` or manually truncated tables
- ✅ **Development/testing** - To quickly reset to default state
- ❌ **After customization** - WARNING: Seeding deletes Projects, Deployments, About, Home, Header, and Social rows!

## 📋 How to Seed the Database

There are two supported ways to seed: a direct Prisma script (no auth needed, recommended for first-time setup) and an HTTP endpoint (useful for re-seeding from the browser or CI, but it requires authorization).

### Method 1: Prisma seed script (recommended, first-time setup)

Runs directly against `DATABASE_URL` — no running server or login required.

```bash
# Local host dev
npm run db:seed

# Equivalent direct invocation
node --env-file=.env scripts/seed.mjs
```

### Method 2: HTTP endpoint (`/api/seed`)

The endpoint is auth-gated — it accepts either an active admin session cookie or a `SEED_SECRET` bearer token/query param, so it's safe to leave deployed in production.

1. **Browser (after logging into the admin panel)**:
   ```
   http://localhost:3000/api/seed
   ```
   The active session cookie authorizes the request.

2. **curl with an admin session cookie**:
   ```bash
   curl http://localhost:3000/api/seed \
     --cookie "session=<value-from-browser-devtools>"
   ```

3. **curl with `SEED_SECRET`** (headless / CI — set `SEED_SECRET` in your environment first, it is not in `.env.example` by default):
   ```bash
   curl -H "Authorization: Bearer $SEED_SECRET" http://localhost:3000/api/seed
   # or
   curl "http://localhost:3000/api/seed?secret=$SEED_SECRET"
   ```

Either method returns:
```json
{"success": true, "message": "Database seeded successfully"}
```

Without a valid session or `SEED_SECRET`, the endpoint returns `401 Unauthorized`.

## 📦 What Gets Seeded?

The seeder populates the following data from `src/app/data/`:

### 1. Home Page Content
- Name and display name
- Roles/taglines (e.g., "Full Stack Developer", "Android Developer")
- GitHub profile link
- Code snippets for the hero section animation

### 2. About Section
- Full name and professional title
- Professional summary/biography
- Skills grid (technologies and tools)
- Work experience timeline
- Education history
- Certifications and achievements

### 3. Sample Projects & Deployments
- Example portfolio projects (`src/app/data/projectsData.js`)
- Example live deployments (`src/app/data/deploymentsData.js`)
- Each with title, description, tech stack, links, and display order

### 4. Header Navigation
- Navigation menu links (`src/app/data/headerData.js`)
- Contact button configuration

### 5. Social Media Links
- GitHub, LinkedIn, Instagram, Email (hardcoded defaults in the seed route/script — edit there to change them)

### 6. Default Config (first run only)
- A minimal `Config` row (`logoText`, `siteTitle`, etc.) is created **only if none exists yet**, so re-seeding never clobbers your admin-configured settings.

## ⚠️ Important Warnings

### 🔴 Data Loss Warning

**Running the seed will:**
- ❌ **DELETE ALL EXISTING ROWS** in:
  - `Project` (all your portfolio projects)
  - `Deployment` (all your live deployment entries)
  - `About` (your custom bio and skills)
  - `Home` (your personalized hero section)
  - `Header` (custom menu items)
  - `Social` (your profile links)

- ✅ **PRESERVE**:
  - Blogs, Gallery images, Contact messages, Themes, Cron jobs, Ads/notification config
  - Existing `Config` row (only created if missing)

### 🛡️ Before Seeding (After Initial Setup)

If you need to seed again after customization:

1. **Backup your database first**:
   ```bash
   # Via Admin Panel (recommended — produces a portable zip with data.json + uploads)
   Admin Panel → Database → Export

   # OR a raw Postgres dump
   docker exec aiyu-postgres pg_dump -U aiyu aiyu > backup.sql
   ```

2. **Document your changes**: Take screenshots or notes of custom content

3. **Proceed with caution**: Only seed if you're sure you want to reset

## 🔧 Troubleshooting

### Error: "Database seeding failed" / 500 response

**Possible Causes**:
1. Postgres is not running or not reachable
2. `DATABASE_URL` is misconfigured
3. Pending Prisma migrations haven't been applied

**Solutions**:
```bash
# Check Postgres container status
docker ps | grep postgres

# Check connection in app logs
npm run docker:logs | grep -i prisma

# Verify DATABASE_URL
cat .env | grep DATABASE_URL

# Apply pending migrations, then retry
npx prisma migrate deploy

# Restart Postgres
docker restart aiyu-postgres
```

### Error: 401 Unauthorized

**Solution**: Log into the admin panel first (so the session cookie is set), or set `SEED_SECRET` and pass it as a bearer token / query param as shown above.

### Error: "Connection timeout"

**Solution**:
```bash
# Wait for the Postgres healthcheck to pass
docker compose -f docker-compose-dev.yml ps

# Then try seeding again
npm run db:seed
```

### Success but Pages Still Blank

**Solutions**:
1. **Clear browser cache** (Ctrl+Shift+Delete / Cmd+Shift+Delete)
2. **Hard refresh** (Ctrl+F5 / Cmd+Shift+R)
3. **Check the database directly**:
   ```bash
   npm run db:studio   # opens Prisma Studio in the browser
   # or
   docker exec -it aiyu-postgres psql -U aiyu -d aiyu -c "SELECT COUNT(*) FROM \"Project\";"
   ```

### Seed Data Not Appearing

**Check API Response**:
```bash
curl -v --cookie "session=<value>" http://localhost:3000/api/seed
# Should return 200 status code and {"success": true, ...}
```

**Check Logs**:
```bash
npm run docker:logs
```

## 🔄 Re-seeding Process

If you need to reset to default data:

1. **Backup** via Admin Panel → Database → Export
2. **Re-seed**: `npm run db:seed` (or hit `/api/seed` while logged in)
3. **Verify**: Visit `http://localhost:3000`, confirm homepage shows default content, log into the admin panel and confirm projects exist
4. **Customize again** via the admin panel

## 📝 Customizing Seed Data

The seed data comes from files in `src/app/data/`:

```
src/app/data/
├── projectsData.js      # Sample projects
├── deploymentsData.js   # Sample live deployments
├── aboutData.js         # About section content
├── homeScreenData.js    # Home page content
└── headerData.js        # Navigation links
```

**To customize default seed data**:
1. Edit these files before seeding
2. Modify the example projects, skills, experience
3. Run `npm run db:seed` (or `/api/seed`) to populate with your custom defaults

**Example: Edit projectsData.js**
```javascript
export default [
  {
    name: "My Custom Project",
    description: "A project I built",
    techStack: ["React", "TypeScript"],
    status: "Done",
    projectType: "Web",
    year: 2026,
  },
  // Add more projects...
];
```

## 🚀 Production Deployment

### First Time Production Setup

1. **Deploy application** to VPS/cloud (Docker entrypoint runs `prisma migrate deploy` automatically when `RUN_MIGRATIONS=true`)
2. **Configure environment** variables, including `SEED_SECRET` if you plan to seed via curl/CI rather than logging in first
3. **Start services**:
   ```bash
   npm run docker:up:prod
   ```
4. **Seed the production database**:
   ```bash
   curl -H "Authorization: Bearer $SEED_SECRET" https://yourdomain.com/api/seed
   ```
5. **Verify**: Visit your domain and check content loads

### Security Consideration

The `/api/seed` route is already gated in this codebase (`src/app/api/seed/route.js`) — it requires either an authenticated admin session or a correct `SEED_SECRET`, so it's safe to leave deployed. Set `SEED_SECRET` only if you need non-browser (CI/scripted) access; otherwise leave it unset and seed via an authenticated browser session.

## 📚 Additional Resources

- **[Installation Guide](Installation-Guide)** - Full setup instructions
- **[Admin Panel Guide](Admin-Panel)** - Content management
- **[API Documentation](API-Documentation)** - API endpoints
- **[Common Issues](Common-Issues)** - Troubleshooting

## ✅ Summary Checklist

- [ ] Application is running (Docker or `npm run dev`)
- [ ] Postgres is connected (check `npm run docker:logs` / `docker ps`)
- [ ] Pending Prisma migrations applied (`npx prisma migrate deploy`)
- [ ] Run `npm run db:seed` (or authenticated `/api/seed`)
- [ ] Verify success message: `{"success": true, "message": "Database seeded successfully"}`
- [ ] Check homepage loads with content
- [ ] Login to admin panel to customize
- [ ] **Remember**: Re-seeding deletes Projects/Deployments/About/Home/Header/Social — back up first!

---

**[← Previous: Installation](Installation-Guide)** | **See Also: [Admin Panel](Admin-Panel)**
