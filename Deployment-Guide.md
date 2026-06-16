# Deployment Guide

Complete guide for deploying the Portfolio Website to production environments including VPS, Docker, Vercel, and traditional hosting.

## 🚀 Deployment Options

### 1. Docker on VPS (Recommended)
- **Best for**: Full control, best performance, cost-effective
- **Platforms**: DigitalOcean, AWS EC2, Linode, Vultr, Hetzner
- **Difficulty**: Intermediate
- **Cost**: $5-20/month

### 2. Vercel (Serverless)
- **Best for**: Quick deployment, auto-scaling
- **Limitations**: File uploads need external storage
- **Difficulty**: Easy
- **Cost**: Free tier available

### 3. PM2 on VPS
- **Best for**: Traditional Node.js hosting
- **Platforms**: Any VPS with Node.js
- **Difficulty**: Intermediate
- **Cost**: $5-20/month

## 🐳 Option 1: Docker on VPS (Recommended)

### Prerequisites

- VPS with 2GB+ RAM
- Ubuntu 20.04+ or Debian 11+
- Domain name (optional but recommended)
- SSH access

### Step 1: Server Setup

```bash
# SSH into your server
ssh user@your-server-ip

# Update system
sudo apt update && sudo apt upgrade -y

# Install Docker
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh

# Install Docker Compose
sudo curl -L "https://github.com/docker/compose/releases/latest/download/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose

# Verify installation
docker --version
docker-compose --version
```

### Step 2: Clone Repository

```bash
# Create app directory
mkdir -p /var/www
cd /var/www

# Clone repository
git clone https://github.com/aiyu-ayaan/Aiyu.git portfolio
cd portfolio

# Set permissions
sudo chown -R $USER:$USER /var/www/portfolio
```

### Step 3: Configure Environment

```bash
# Copy example env file
cp .env.example .env

# Generate secure secrets
node -e "console.log('JWT_SECRET=' + require('crypto').randomBytes(64).toString('hex'))"
node -e "console.log('POSTGRES_PASSWORD=' + require('crypto').randomBytes(24).toString('hex'))"
node -e "console.log('BLOG_API_KEY=' + require('crypto').randomBytes(32).toString('hex'))"

# Edit .env file
nano .env
```

**Update .env with production values**:
```env
# PostgreSQL (use generated password; keep DATABASE_URL/POSTGRES_PASSWORD in sync)
DATABASE_URL=postgresql://aiyu:GENERATED_PASSWORD@postgres:5432/aiyu?schema=public
POSTGRES_USER=aiyu
POSTGRES_PASSWORD=GENERATED_PASSWORD
POSTGRES_DB=aiyu

# Admin credentials (CHANGE THESE!)
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourVerySecurePassword123!

# Security (use generated values)
JWT_SECRET=your_generated_64_char_secret
BLOG_API_KEY=your_generated_32_char_key

# Production URL
NEXT_PUBLIC_BASE_URL=https://yourdomain.com
NEXT_PUBLIC_AUTHOR_NAME=Your Full Name

# Optional integrations
NEXT_PUBLIC_N8N_WEBHOOK_URL=https://your-n8n.com/webhook/contact
GITHUB_TOKEN=ghp_your_github_token
```

### Step 4: Deploy with Docker

```bash
# Build images
npm run docker:build

# Start services
npm run docker:up

# Verify security
npm run docker:verify

# Check logs
npm run docker:logs
```

### Step 4b: HTTPS/SSL Setup (Port 443) in Docker (Recommended)

The Docker Compose configuration includes a built-in Nginx reverse proxy that supports SSL/TLS termination on port 443.

To configure HTTPS in your Docker deployment:

1. **Generate or Provide SSL Certificates**:
   - **For Local Testing/Development**: Run the helper script to generate a self-signed certificate:
     - On Windows (PowerShell):
       ```powershell
       powershell -ExecutionPolicy Bypass -File scripts/generate-certs.ps1
       ```
     - On Linux/macOS (Bash):
       ```bash
       chmod +x scripts/generate-certs.sh
       ./scripts/generate-certs.sh
       ```
   - **For Production with Cloudflare (Full / Full Strict)**:
     - Generate a **Cloudflare Origin CA Certificate** in your Cloudflare dashboard (SSL/TLS → Origin Server → Create Certificate).
     - Save the Certificate text as `certs/fullchain.pem`.
     - Save the Private Key text as `certs/privkey.pem`.
   - **For Production with Let's Encrypt**:
     - Copy your generated certificate files (`fullchain.pem` and `privkey.pem`) into the `./certs` directory.

2. **Configure Environment Variables**:
   In your `.env` file, ensure you set the HTTPS port:
   ```env
   NGINX_HTTPS_PORT=443
   ```

3. **Deploy**:
   Run the containers using `npm run docker:up`. Nginx will start on ports 80 and 443, automatically redirecting all standard HTTP traffic to HTTPS while maintaining internal health checks.

---

### Step 5: Setup Nginx Reverse Proxy (Traditional Hosting / No Docker Nginx)

```bash
# Install Nginx
sudo apt install nginx -y

# Create site configuration
sudo nano /etc/nginx/sites-available/portfolio
```

**Add configuration**:
```nginx
server {
    listen 80;
    server_name yourdomain.com www.yourdomain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
# Enable site
sudo ln -s /etc/nginx/sites-available/portfolio /etc/nginx/sites-enabled/

# Test configuration
sudo nginx -t

# Restart Nginx
sudo systemctl restart nginx
```

### Step 6: Setup SSL with Let's Encrypt

```bash
# Install Certbot
sudo apt install certbot python3-certbot-nginx -y

# Obtain SSL certificate
sudo certbot --nginx -d yourdomain.com -d www.yourdomain.com

# Test auto-renewal
sudo certbot renew --dry-run
```

Certificates auto-renew every 90 days.

### Step 7: Setup Firewall

```bash
# Enable UFW
sudo ufw enable

# Allow SSH, HTTP, HTTPS
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Check status
sudo ufw status
```

### Step 8: Enable Auto-start

```bash
# Create systemd service
sudo nano /etc/systemd/system/portfolio.service
```

**Add service configuration**:
```ini
[Unit]
Description=Portfolio Docker Service
Requires=docker.service
After=docker.service

[Service]
Type=oneshot
RemainAfterExit=yes
WorkingDirectory=/var/www/portfolio
ExecStart=/usr/local/bin/docker-compose up -d
ExecStop=/usr/local/bin/docker-compose down
TimeoutStartSec=0

[Install]
WantedBy=multi-user.target
```

```bash
# Enable service
sudo systemctl enable portfolio.service
sudo systemctl start portfolio.service
```

### Step 9: Setup Automated Backups

```bash
# Create backup script
nano /var/www/portfolio/backup.sh
```

**Add script**:
```bash
#!/bin/bash
BACKUP_DIR="/var/backups/portfolio"
DATE=$(date +%Y%m%d_%H%M%S)

# Create backup directory
mkdir -p $BACKUP_DIR

# Option A: raw Postgres dump
docker exec aiyu-postgres pg_dump -U aiyu aiyu > $BACKUP_DIR/postgres_$DATE.sql

# Option B (recommended): the admin export endpoint produces a single zip
# with data.json + everything under public/uploads/, restorable via
# Admin Panel → Database → Import.
curl -o $BACKUP_DIR/aiyu_$DATE.zip \
  --cookie "session=$ADMIN_SESSION_COOKIE" \
  https://yourdomain.com/api/admin/export

# Keep only last 7 backups
find $BACKUP_DIR -name "postgres_*" -mtime +7 -delete
find $BACKUP_DIR -name "aiyu_*.zip" -mtime +7 -delete

echo "Backup completed: $DATE"
```

```bash
# Make executable
chmod +x /var/www/portfolio/backup.sh

# Add to crontab (daily at 2 AM)
crontab -e
# Add line:
0 2 * * * /var/www/portfolio/backup.sh >> /var/log/portfolio-backup.log 2>&1
```

## ☁️ Option 2: Vercel Deployment

### Prerequisites

- Vercel account
- GitHub repository
- A managed PostgreSQL instance (Vercel Postgres, Neon, Supabase, or any provider reachable from Vercel's network)

### Step 1: Setup a managed PostgreSQL database

1. Create a free/starter Postgres instance (e.g. [Neon](https://neon.tech), [Supabase](https://supabase.com), or Vercel's own Postgres add-on)
2. Create the `aiyu` database/role
3. Copy the connection string (use the pooled/`pgbouncer` variant if offered, since serverless functions open many short-lived connections)
4. Run `npx prisma migrate deploy` against it once (locally, pointed at the remote `DATABASE_URL`) to create the schema

### Step 2: Modify for Vercel

**Update next.config.mjs**:
```javascript
const nextConfig = {
  images: {
    domains: ['localhost', 'yourdomain.com'],
    unoptimized: process.env.NODE_ENV === 'production',
  },
  // Disable file system APIs
  experimental: {
    outputFileTracingExcludes: {
      '*': ['./public/uploads/**/*'],
    },
  },
};
```

**Update upload API to use cloud storage** (e.g., Cloudinary, UploadThing):

```javascript
// src/app/api/admin/upload/route.js
import { v2 as cloudinary } from 'cloudinary';

cloudinary.config({
  cloud_name: process.env.CLOUDINARY_CLOUD_NAME,
  api_key: process.env.CLOUDINARY_API_KEY,
  api_secret: process.env.CLOUDINARY_API_SECRET,
});

export async function POST(request) {
  const formData = await request.formData();
  const file = formData.get('file');
  
  // Upload to Cloudinary
  const result = await cloudinary.uploader.upload(file, {
    folder: 'portfolio',
  });
  
  return Response.json({ url: result.secure_url });
}
```

### Step 3: Deploy to Vercel

```bash
# Install Vercel CLI
npm install -g vercel

# Login
vercel login

# Deploy
vercel

# Follow prompts
```

### Step 4: Configure Environment Variables

In Vercel Dashboard → Settings → Environment Variables:

```env
DATABASE_URL=postgresql://user:pass@your-postgres-host/aiyu?sslmode=require
ADMIN_USERNAME=admin
ADMIN_PASSWORD=YourSecurePassword123!
JWT_SECRET=your_64_character_jwt_secret
BLOG_API_KEY=your_32_character_blog_api_key
NEXT_PUBLIC_BASE_URL=https://yourdomain.vercel.app
NEXT_PUBLIC_AUTHOR_NAME=Your Name

# Cloudinary (for uploads)
CLOUDINARY_CLOUD_NAME=your_cloud_name
CLOUDINARY_API_KEY=your_api_key
CLOUDINARY_API_SECRET=your_api_secret
```

### Step 5: Custom Domain

1. Go to Vercel Dashboard → Domains
2. Add your custom domain
3. Configure DNS:
   - Type: A, Name: @, Value: 76.76.21.21
   - Type: CNAME, Name: www, Value: cname.vercel-dns.com

## 🔧 Option 3: PM2 Traditional Hosting

### Step 1: Install Dependencies

```bash
# SSH into server
ssh user@your-server-ip

# Install Node.js 20
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2
sudo npm install -g pm2

# Install PostgreSQL (or use a managed provider)
sudo apt install -y postgresql postgresql-contrib
```

### Step 2: Deploy Application

```bash
# Clone repository
cd /var/www
git clone https://github.com/aiyu-ayaan/Aiyu.git portfolio
cd portfolio

# Install dependencies
npm install

# Configure environment
cp .env.example .env
nano .env  # Update with production values

# Build application
npm run build
```

### Step 3: Start with PM2

```bash
# Create PM2 ecosystem file
nano ecosystem.config.js
```

**Add configuration**:
```javascript
module.exports = {
  apps: [{
    name: 'portfolio',
    script: 'npm',
    args: 'start',
    cwd: '/var/www/portfolio',
    instances: 2,
    exec_mode: 'cluster',
    env: {
      NODE_ENV: 'production',
      PORT: 3000
    },
    error_file: '/var/log/portfolio/error.log',
    out_file: '/var/log/portfolio/out.log',
    log_date_format: 'YYYY-MM-DD HH:mm:ss Z',
    merge_logs: true,
    max_memory_restart: '500M'
  }]
};
```

```bash
# Create log directory
sudo mkdir -p /var/log/portfolio

# Start application
pm2 start ecosystem.config.js

# Save PM2 configuration
pm2 save

# Setup auto-start on reboot
pm2 startup
# Run the command it outputs

# Monitor
pm2 monit
```

## 🔒 Post-Deployment Security

### Security Checklist

- [ ] Change default admin password
- [ ] Enable HTTPS/SSL
- [ ] Setup firewall (UFW)
- [ ] Configure security headers
- [ ] Enable rate limiting
- [ ] Setup automated backups
- [ ] Configure monitoring
- [ ] Review Docker security
- [ ] Rotate API keys regularly
- [ ] Setup fail2ban (optional)

### Security Headers

Add to Nginx configuration:
```nginx
add_header X-Frame-Options "SAMEORIGIN" always;
add_header X-Content-Type-Options "nosniff" always;
add_header X-XSS-Protection "1; mode=block" always;
add_header Referrer-Policy "no-referrer-when-downgrade" always;
add_header Content-Security-Policy "default-src 'self' http: https: data: blob: 'unsafe-inline'" always;
```

### Setup Fail2ban

```bash
# Install fail2ban
sudo apt install fail2ban -y

# Configure
sudo nano /etc/fail2ban/jail.local
```

```ini
[nginx-limit-req]
enabled = true
filter = nginx-limit-req
action = iptables-multiport[name=ReqLimit, port="http,https", protocol=tcp]
logpath = /var/log/nginx/error.log
findtime = 600
bantime = 7200
maxretry = 10
```

## 📊 Monitoring

### Setup Health Checks

```bash
# Create monitoring script
nano /var/www/portfolio/healthcheck.sh
```

```bash
#!/bin/bash
STATUS=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:3000/api/health)

if [ $STATUS -ne 200 ]; then
    echo "Health check failed with status $STATUS"
    # Restart service
    cd /var/www/portfolio && npm run docker:down && npm run docker:up
    # Send alert email
    echo "Portfolio health check failed" | mail -s "Alert: Portfolio Down" admin@example.com
fi
```

### Setup Log Rotation

```bash
sudo nano /etc/logrotate.d/portfolio
```

```
/var/log/portfolio/*.log {
    daily
    missingok
    rotate 14
    compress
    delaycompress
    notifempty
    create 0640 www-data www-data
    sharedscripts
    postrotate
        pm2 reloadLogs
    endscript
}
```

## 🔄 CI/CD Deployment

### GitHub Actions Workflow

```yaml
# .github/workflows/deploy.yml
name: Deploy to Production

on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v2
      
      - name: Deploy to VPS
        uses: appleboy/ssh-action@master
        with:
          host: ${{ secrets.HOST }}
          username: ${{ secrets.USERNAME }}
          key: ${{ secrets.SSH_KEY }}
          script: |
            cd /var/www/portfolio
            git pull origin main
            npm run docker:down
            npm run docker:build
            npm run docker:up
            npm run docker:verify
```

## 📚 Additional Resources

- **[Security Guide](Security-Guide)** - Comprehensive security practices
- **[Configuration](Configuration)** - Environment configuration

---

**[← Previous: API Documentation](API-Documentation)** | **Next: [Security Guide](Security-Guide) →**
