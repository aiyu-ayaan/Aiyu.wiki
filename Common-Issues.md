# Common Issues & FAQ

Quick solutions to frequently encountered problems and answers to common questions.

## 🔧 Installation Issues

### Blank Page or Missing Data After Installation

**Problem**: Website shows blank pages or missing content

**Solution**: You forgot to seed the database!

```bash
# Visit the seed endpoint
curl http://localhost:3000/api/seed

# Or open in browser:
http://localhost:3000/api/seed
```

**Expected Response**: `{"message": "Database seeded successfully"}`

This populates the database with initial data including home content, sample projects, about section, header navigation, and social links.

**⚠️ WARNING**: Only run this ONCE during initial setup. Running it again will reset all your data to defaults!

### Docker Won't Start

**Problem**: Docker containers fail to start

**Solutions**:

1. **Check Docker is running**:
   ```bash
   docker --version
   docker ps
   ```

2. **Check ports**:
   ```bash
   # Windows
   netstat -ano | findstr :3000
   netstat -ano | findstr :27017
   
   # Linux/Mac
   lsof -i :3000
   lsof -i :27017
   ```

3. **View logs**:
   ```bash
   npm run docker:logs
   ```

4. **Clean and rebuild**:
   ```bash
   npm run docker:clean
   npm run docker:build
   npm run docker:up
   ```

### PostgreSQL Connection Failed

**Problem**: "PrismaClientInitializationError" / "Can't reach database server"

**Solutions**:

1. **Verify credentials match**:
   - Password in `DATABASE_URL` must match `POSTGRES_PASSWORD`
   - Host must be `postgres` inside Docker Compose, `localhost` for host-based dev

2. **Example correct configuration**:
   ```env
   POSTGRES_USER=aiyu
   POSTGRES_PASSWORD=mypassword123
   POSTGRES_DB=aiyu
   DATABASE_URL=postgresql://aiyu:mypassword123@postgres:5432/aiyu?schema=public
   ```

3. **Restart Postgres**:
   ```bash
   docker restart aiyu-postgres
   ```

4. **Check Postgres logs**:
   ```bash
   docker logs aiyu-postgres
   ```

5. **Apply pending migrations** (if the container booted but the schema is missing):
   ```bash
   npx prisma migrate deploy
   ```

### npm install Fails

**Problem**: "ERESOLVE unable to resolve dependency tree"

**Solutions**:

1. **Use legacy peer deps**:
   ```bash
   npm install --legacy-peer-deps
   ```

2. **Clear cache**:
   ```bash
   npm cache clean --force
   rm -rf node_modules package-lock.json
   npm install
   ```

3. **Update Node.js**:
   - Ensure Node.js 18.17+ or 20.0+
   - Download from [nodejs.org](https://nodejs.org/)

### Port Already in Use

**Problem**: "Error: listen EADDRINUSE: address already in use :::3000"

**Solutions**:

1. **Find process using port**:
   ```bash
   # Windows
   netstat -ano | findstr :3000
   taskkill /PID [PID] /F
   
   # Linux/Mac
   lsof -ti :3000 | xargs kill -9
   ```

2. **Change port in docker-compose.yml**:
   ```yaml
   ports:
     - "3001:3000"  # Use port 3001 instead
   ```

3. **Stop conflicting services**:
   ```bash
   npm run docker:down
   ```

## 🔐 Authentication Issues

### Can't Login to Admin Panel

**Problem**: Invalid credentials error

**Solutions**:

1. **Verify credentials in .env**:
   ```env
   ADMIN_USERNAME=admin
   ADMIN_PASSWORD=YourPassword123!
   ```

2. **Check JWT_SECRET is set**:
   ```env
   JWT_SECRET=your_64_character_secret
   ```
   If it's missing entirely, the app won't start at all (it throws at
   import time rather than falling back to an insecure default) — check
   `npm run docker:logs` for `JWT_SECRET environment variable must be set`.

3. **Restart application**:
   ```bash
   npm run docker:restart
   ```

4. **Clear browser cookies**:
   - Open DevTools → Application → Cookies
   - Delete all cookies for localhost:3000

5. **Generate new JWT secret**:
   ```bash
   node -e "console.log(require('crypto').randomBytes(64).toString('hex'))"
   ```

### Session Expires Immediately

**Problem**: Redirected to login after successful authentication

**Solutions**:

1. **Check cookie settings**:
   - Ensure `httpOnly: true` in production
   - Verify `sameSite` setting

2. **Check HTTPS in production**:
   - Set `secure: true` only for HTTPS
   - Verify SSL certificate is valid

3. **Clear browser data**:
   - Clear all cookies and cache
   - Try in incognito/private mode

### JWT Verification Failed

**Problem**: "Invalid token" error

**Solutions**:

1. **Verify JWT_SECRET matches**:
   - Same secret used for signing and verifying
   - Check .env file hasn't changed

2. **Check token expiry**:
   - Default expiry is 24 hours
   - Login again to get new token

3. **Restart application**:
   ```bash
   npm run docker:restart
   ```

## 📁 File Upload Issues

### Images Not Uploading

**Problem**: Upload fails or images don't appear

**Solutions**:

1. **Check file size** (max 10MB, enforced in `src/utils/fileValidation.js`):
   - Compress images before upload
   - Use online tools like TinyPNG

2. **Verify file format**:
   - Supported: JPEG, PNG, WebP, GIF, HEIC/HEIF
   - SVG is intentionally rejected (XSS risk via inline scripts)
   - Validation checks the file's magic bytes, not just its extension —
     a renamed file with the wrong content will be rejected

3. **Check permissions**:
   ```bash
   # Linux/Mac
   chmod -R 755 public/uploads
   chown -R $USER:$USER public/uploads
   
   # Windows (run as admin)
   icacls public\uploads /grant Users:F /T
   ```

4. **Check storage space**:
   ```bash
   df -h  # Linux/Mac
   dir    # Windows
   ```

5. **Verify Docker volumes**:
   ```bash
   docker volume ls
   docker volume inspect aiyu_uploads
   ```

### HEIC Images Not Converting

**Problem**: HEIC images fail to convert to JPEG

**Solutions**:

1. **Install Sharp dependencies**:
   ```bash
   npm install sharp --force
   ```

2. **Use Docker (includes Sharp)**:
   ```bash
   npm run docker:build
   npm run docker:up
   ```

3. **Convert manually**:
   - Use online converter (heictojpg.com)
   - Upload converted JPEG

## 🎨 Theme Issues

### Theme Not Applying

**Problem**: Theme changes don't appear

**Solutions**:

1. **Clear browser cache**:
   - Ctrl+Shift+Delete (Chrome/Edge)
   - Cmd+Shift+Delete (Safari)

2. **Hard refresh**:
   - Ctrl+F5 (Windows)
   - Cmd+Shift+R (Mac)

3. **Check theme is saved**:
   - Admin Panel → Themes
   - Verify active theme

4. **Verify CSS variables**:
   - Open DevTools → Elements
   - Check `:root` CSS variables

### Custom Theme Colors Not Working

**Problem**: Custom colors don't apply correctly

**Solutions**:

1. **Use valid hex colors**:
   - Format: `#RRGGBB` (e.g., `#3B82F6`)
   - Test with color picker

2. **Export and reimport**:
   - Export theme JSON
   - Check for invalid values
   - Fix and reimport

3. **Reset to default**:
   - Admin Panel → Themes → Reset
   - Recreate custom theme

## 🌐 Deployment Issues

### Build Fails in Production

**Problem**: "npm run build" fails

**Solutions**:

1. **Check environment variables**:
   ```bash
   # Verify all required vars are set
   echo $DATABASE_URL
   echo $JWT_SECRET
   ```

2. **Increase memory**:
   ```bash
   export NODE_OPTIONS="--max-old-space-size=4096"
   npm run build
   ```

3. **Clear Next.js cache**:
   ```bash
   rm -rf .next
   npm run build
   ```

4. **Check dependencies**:
   ```bash
   npm install --production
   ```

### 502 Bad Gateway (Nginx)

**Problem**: Nginx shows 502 error

**Solutions**:

1. **Check application is running**:
   ```bash
   docker ps
   curl http://localhost:3000
   ```

2. **Verify Nginx config**:
   ```bash
   sudo nginx -t
   sudo systemctl restart nginx
   ```

3. **Check proxy_pass**:
   ```nginx
   # Should be:
   proxy_pass http://localhost:3000;
   # Not:
   proxy_pass http://localhost:3000/;
   ```

4. **View Nginx logs**:
   ```bash
   sudo tail -f /var/log/nginx/error.log
   ```

### SSL Certificate Not Working

**Problem**: Browser shows "Not Secure" warning

**Solutions**:

1. **Verify certificate**:
   ```bash
   sudo certbot certificates
   ```

2. **Renew certificate**:
   ```bash
   sudo certbot renew
   sudo systemctl restart nginx
   ```

3. **Check Nginx SSL config**:
   ```nginx
   listen 443 ssl http2;
   ssl_certificate /etc/letsencrypt/live/domain.com/fullchain.pem;
   ssl_certificate_key /etc/letsencrypt/live/domain.com/privkey.pem;
   ```

4. **Force HTTPS redirect**:
   ```nginx
   server {
       listen 80;
       return 301 https://$host$request_uri;
   }
   ```

## 📝 Content Issues

### Markdown Not Rendering

**Problem**: Markdown shows as plain text

**Solutions**:

1. **Use valid Markdown syntax**:
   ```markdown
   # Heading 1
   ## Heading 2
   
   **Bold text**
   *Italic text*
   
   - List item 1
   - List item 2
   ```

2. **Check code blocks**:
   ````markdown
   ```javascript
   const code = "here";
   ```
   ````

3. **Preview before saving**:
   - Use live preview in editor
   - Test rendering

### Blog Images Not Showing

**Problem**: Images in blog posts don't display

**Solutions**:

1. **Use absolute paths**:
   ```markdown
   ![Image](/uploads/image.jpg)
   # Not: ![Image](uploads/image.jpg)
   ```

2. **Verify image exists**:
   - Check `public/uploads/` directory
   - Ensure file uploaded successfully

3. **Check image URL**:
   - Right-click → Inspect Element
   - Check src attribute

### Project Links Not Working

**Problem**: Live demo or GitHub links broken

**Solutions**:

1. **Include protocol**:
   ```
   https://example.com
   # Not: example.com
   ```

2. **Verify URL format**:
   - Must be valid URL
   - Test link in browser

3. **Check target="_blank"**:
   - External links should open in new tab
   - Verify in frontend code

## 🔗 Integration Issues

### GitHub Stats Not Fetching

**Problem**: Repository statistics don't appear

**Solutions**:

1. **Verify GitHub token**:
   - Check token in .env
   - Ensure scopes: `public_repo`, `read:user`

2. **Generate new token**:
   - GitHub → Settings → Developer settings
   - Personal access tokens → Generate new

3. **Check repository URL**:
   ```
   https://github.com/username/repo
   # Not: github.com/username/repo
   ```

4. **Test API manually**:
   ```bash
   curl -H "Authorization: token YOUR_TOKEN" \
     https://api.github.com/repos/username/repo
   ```

### n8n Webhook Not Working

**Problem**: Contact form doesn't send emails

**Solutions**:

1. **Verify webhook URL**:
   ```env
   NEXT_PUBLIC_N8N_WEBHOOK_URL=https://your-n8n.com/webhook/contact
   ```

2. **Test webhook**:
   ```bash
   curl -X POST YOUR_WEBHOOK_URL \
     -H "Content-Type: application/json" \
     -d '{"name":"Test","email":"test@test.com","message":"Test"}'
   ```

3. **Check n8n workflow**:
   - Ensure workflow is active
   - Test webhook trigger
   - Check email node configuration

4. **View browser console**:
   - Check for CORS errors
   - Verify POST request sent

## 📊 Performance Issues

### Slow Page Load

**Problem**: Website loads slowly

**Solutions**:

1. **Optimize images**:
   - Use WebP format
   - Compress before upload
   - Implement lazy loading

2. **Enable caching**:
   ```nginx
   location ~* \.(jpg|jpeg|png|gif|ico|css|js)$ {
       expires 1y;
       add_header Cache-Control "public, immutable";
   }
   ```

3. **Check database queries**:
   - Add indexes to frequently queried fields
   - Limit query results

4. **Use CDN**:
   - Cloudflare (free tier)
   - Configure caching rules

### High Memory Usage

**Problem**: Container uses too much memory

**Solutions**:

1. **Check current usage**:
   ```bash
   docker stats aiyu-app
   ```

2. **Increase memory limit**:
   ```yaml
   # docker-compose.yml
   deploy:
     resources:
       limits:
         memory: 1G  # Increase from 512M
   ```

3. **Optimize images**:
   - Reduce image quality in Sharp config
   - Clear old uploads

4. **Restart container**:
   ```bash
   docker restart aiyu-app
   ```

## 💾 Database Issues

### Database Connection Timeout

**Problem**: "Can't reach database server" / connection refused

**Solutions**:

1. **Check Postgres is running**:
   ```bash
   docker ps | grep postgres
   ```

2. **Tune the connection pool/timeout** via the `DATABASE_URL` query string:
   ```env
   DATABASE_URL=postgresql://aiyu:PASSWORD@postgres:5432/aiyu?schema=public&connection_limit=10&pool_timeout=20
   ```

3. **Check network**:
   ```bash
   docker network ls
   docker network inspect aiyu_aiyu-network
   ```

4. **Restart Postgres**:
   ```bash
   docker restart aiyu-postgres
   ```

### Data Not Persisting

**Problem**: Data lost after container restart

**Solutions**:

1. **Verify volumes**:
   ```bash
   docker volume ls
   docker volume inspect aiyu_postgres_data
   ```

2. **Check docker-compose.yml**:
   ```yaml
   volumes:
     - postgres_data:/var/lib/postgresql/data

   volumes:
     postgres_data:  # Must be defined
   ```

3. **Backup and restore**:
   ```bash
   # Export data (zip with data.json + uploads)
   curl --cookie "session=<value>" http://localhost:3000/api/admin/export -o backup.zip

   # Reimport after fix — use Admin Panel → Database → Import
   ```

## ❓ FAQ

### Can I use this commercially?

Yes! This project is MIT licensed. You can use it for personal or commercial projects without restrictions.

### Do I need a domain name?

No, but recommended for production. You can use:
- Localhost for development
- IP address for testing
- Free subdomain (e.g., yourdomain.vercel.app)
- Custom domain for professional use

### Can I customize the design?

Yes! Use the theme editor or modify the code:
- **Theme Editor**: Admin Panel → Themes
- **Code**: Edit Tailwind classes in components

### How do I add more pages?

1. Create new file in `src/app/(site)/`
2. Use existing pages as template
3. Add to navigation in admin panel

### Can I use a different database?

PostgreSQL is required (the schema is defined in `prisma/schema.prisma`
with Postgres-specific features like `tsvector` full-text search). You
can run it:
- **Local PostgreSQL**: For development
- **Managed Postgres**: Neon, Supabase, Vercel Postgres, RDS, etc.
- **Self-hosted**: Docker or traditional install

Switching to a different database engine (MySQL, SQLite, MongoDB) would
require rewriting the schema and the raw SQL in `global-search/route.js`
— not a drop-in change.

### How often should I backup?

Recommended schedule:
- **Daily**: Automated backups at 2 AM
- **Before updates**: Manual backup
- **Weekly**: Off-site backup

### Is this beginner-friendly?

Yes! Docker makes it easy:
- No complex setup
- Copy `.env.example` → `.env`
- Run `npm run docker:up`
- Access at `localhost:3000`

### Can I migrate from another platform?

Yes! Import data:
1. Export from old platform (JSON)
2. Transform to match schema
3. Import via API or admin panel

### How do I update to latest version?

```bash
# Backup first
npm run docker:down

# Pull latest code
git pull origin main

# Rebuild and restart
npm run docker:build
npm run docker:up
```

### Can I run multiple portfolios?

Yes! Use different:
- Docker compose project names
- Ports
- Database names
- Environment files

```bash
docker-compose -p portfolio1 up -d
docker-compose -p portfolio2 -f docker-compose-2.yml up -d
```

## 🆘 Still Need Help?

If your issue isn't listed:

1. **Search GitHub Issues**: [github.com/aiyu-ayaan/Aiyu/issues](https://github.com/aiyu-ayaan/Aiyu/issues)
2. **Check Documentation**: Review all wiki pages
3. **Create New Issue**: Provide details:
   - Error message
   - Steps to reproduce
   - Environment (OS, Node version, Docker version)
   - Logs
4. **Contact**: Email ayaan35200@gmail.com

---

**Useful Resources**:
- [Installation Guide](Installation-Guide)
- [Configuration](Configuration)
- [Admin Panel](Admin-Panel)
- [Security Guide](Security-Guide)

---

**[← Previous: Security Guide](Security-Guide)**
