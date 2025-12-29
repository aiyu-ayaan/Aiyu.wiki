# Security Guide

Comprehensive security guide covering best practices, Docker hardening, crypto miner prevention, and production security for your portfolio website.

## 🔒 Security Overview

This project includes enterprise-grade security features:

- ✅ **Docker Security Hardening**
- ✅ **JWT Authentication**
- ✅ **Rate Limiting**
- ✅ **Crypto Miner Prevention**
- ✅ **Input Validation**
- ✅ **CORS Protection**
- ✅ **Security Headers**

## 🐳 Docker Security Hardening

### Non-Executable /tmp Directory

Prevents crypto miners from executing malicious scripts.

**Dockerfile**:
```dockerfile
# Create non-executable tmp
RUN mkdir -p /tmp && chmod 1777 /tmp
```

**docker-compose.yml**:
```yaml
tmpfs:
  - /tmp:noexec,nosuid,nodev,size=512m
```

### Read-Only Filesystem

Prevents malware from writing files.

```yaml
read_only: true
tmpfs:
  - /app/.next/cache
  - /tmp
```

### Resource Limits

Caps CPU and memory to prevent resource abuse.

```yaml
deploy:
  resources:
    limits:
      cpus: '1.0'
      memory: 512M
    reservations:
      memory: 256M
```

### Security Options

```yaml
security_opt:
  - no-new-privileges:true  # Prevent privilege escalation
cap_drop:
  - ALL  # Drop all Linux capabilities
```

### Non-Root User

```dockerfile
RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs
USER nextjs
```

### Verification Script

Run after deployment:

```bash
npm run docker:verify
```

Checks:
- ✅ /tmp is non-executable
- ✅ Read-only filesystem enabled
- ✅ Resource limits active
- ✅ Running as non-root user
- ✅ No privilege escalation possible

## 🔐 Authentication Security

### JWT Token Security

**Token Generation**:
```javascript
import { SignJWT } from 'jose';

const secret = new TextEncoder().encode(process.env.JWT_SECRET);

async function createToken(payload) {
  const token = await new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('24h')
    .sign(secret);
  
  return token;
}
```

**Token Verification**:
```javascript
import { jwtVerify } from 'jose';

async function verifyToken(token) {
  try {
    const { payload } = await jwtVerify(token, secret);
    return payload;
  } catch (error) {
    throw new Error('Invalid token');
  }
}
```

### Password Security

**Hashing** (bcrypt with salt rounds):
```javascript
import bcrypt from 'bcryptjs';

async function hashPassword(password) {
  const salt = await bcrypt.genSalt(10);
  return bcrypt.hash(password, salt);
}

async function verifyPassword(password, hash) {
  return bcrypt.compare(password, hash);
}
```

**Password Requirements**:
- Minimum 12 characters
- At least one uppercase letter
- At least one lowercase letter
- At least one number
- At least one special character

**Validation**:
```javascript
const passwordRegex = /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]{12,}$/;

function isPasswordStrong(password) {
  return passwordRegex.test(password);
}
```

### Session Security

- **HttpOnly Cookies**: Prevent XSS attacks
- **Secure Flag**: HTTPS only in production
- **SameSite**: Prevent CSRF attacks
- **Short Expiry**: 24-hour sessions

```javascript
cookies().set('auth-token', token, {
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'strict',
  maxAge: 86400, // 24 hours
  path: '/',
});
```

## 🛡️ API Security

### Rate Limiting

Prevent brute force and DDoS attacks.

```javascript
import rateLimit from 'express-rate-limit';

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
  message: 'Too many requests from this IP',
  standardHeaders: true,
  legacyHeaders: false,
});
```

**Per-Endpoint Limits**:
- **Login**: 5 attempts per 15 minutes
- **Contact Form**: 5 submissions per hour
- **Blog API**: 50 requests per hour
- **Public API**: 100 requests per 15 minutes

### API Key Security

**Blog API Key**:
```javascript
export async function POST(request) {
  const apiKey = request.headers.get('x-api-key');
  
  if (!apiKey || apiKey !== process.env.BLOG_API_KEY) {
    return Response.json(
      { success: false, error: 'Unauthorized' },
      { status: 401 }
    );
  }
  
  // Process request
}
```

**Key Rotation**:
```bash
# Generate new API key
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Update in .env
BLOG_API_KEY=new_generated_key

# Restart application
npm run docker:restart
```

### Input Validation

**Sanitize all inputs**:
```javascript
import validator from 'validator';

function validateEmail(email) {
  return validator.isEmail(email);
}

function sanitizeInput(input) {
  return validator.escape(input);
}

function validateProjectData(data) {
  const errors = {};
  
  if (!data.title || data.title.length < 3) {
    errors.title = 'Title must be at least 3 characters';
  }
  
  if (data.email && !validateEmail(data.email)) {
    errors.email = 'Invalid email format';
  }
  
  return { isValid: Object.keys(errors).length === 0, errors };
}
```

### CORS Configuration

```javascript
// next.config.mjs
const nextConfig = {
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: process.env.NEXT_PUBLIC_BASE_URL },
          { key: 'Access-Control-Allow-Methods', value: 'GET,POST,PUT,DELETE' },
          { key: 'Access-Control-Allow-Headers', value: 'Content-Type,Authorization' },
        ],
      },
    ];
  },
};
```

## 🔒 Security Headers

### Content Security Policy

```javascript
const csp = `
  default-src 'self';
  script-src 'self' 'unsafe-eval' 'unsafe-inline';
  style-src 'self' 'unsafe-inline';
  img-src 'self' data: https:;
  font-src 'self' data:;
  connect-src 'self' https://api.github.com;
  frame-ancestors 'none';
  base-uri 'self';
  form-action 'self';
`;

export async function middleware(request) {
  const response = NextResponse.next();
  
  response.headers.set('Content-Security-Policy', csp.replace(/\s+/g, ' ').trim());
  response.headers.set('X-Frame-Options', 'DENY');
  response.headers.set('X-Content-Type-Options', 'nosniff');
  response.headers.set('X-XSS-Protection', '1; mode=block');
  response.headers.set('Referrer-Policy', 'origin-when-cross-origin');
  response.headers.set('Permissions-Policy', 'camera=(), microphone=(), geolocation=()');
  
  return response;
}
```

### Nginx Security Headers

```nginx
# /etc/nginx/sites-available/portfolio
server {
    # ... other config ...
    
    # Security headers
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Referrer-Policy "strict-origin-when-cross-origin" always;
    add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    
    # Hide Nginx version
    server_tokens off;
    
    # Limit request body size
    client_max_body_size 10M;
}
```

## 🚨 Crypto Miner Prevention

### Detection Script

```bash
#!/bin/bash
# scripts/detect-miners.sh

# Check for suspicious processes
ps aux | grep -E '(xmrig|minerd|cpuminer|ethminer|claymore)' | grep -v grep

# Check for unusual CPU usage
top -bn1 | grep "Cpu(s)" | sed "s/.*, *\([0-9.]*\)%* id.*/\1/" | awk '{print 100 - $1"%"}'

# Check for unauthorized cron jobs
crontab -l | grep -v "^#"

# Check /tmp for executables (should be none with noexec)
find /tmp -type f -executable 2>/dev/null

# Check for unusual network connections
netstat -tuln | grep -E '(:3333|:4444|:5555|:8080|:14444)'
```

### Prevention Measures

1. **Non-executable /tmp** (already configured)
2. **Resource limits** (CPU capped at 1 core)
3. **Read-only filesystem** (prevents writing binaries)
4. **Network monitoring** (block mining pool IPs)
5. **Regular audits** (run detection script daily)

### Emergency Response

If compromise detected:

```bash
# Stop all containers immediately
npm run docker:down

# Run cleanup script
npm run emergency:cleanup

# Check for persistence mechanisms
crontab -l
cat /etc/systemd/system/*.service

# Rebuild from scratch
rm -rf node_modules
npm run docker:clean
git reset --hard origin/main
npm install
npm run docker:build
npm run docker:up

# Rotate all secrets
# Update .env with new JWT_SECRET, BLOG_API_KEY, passwords
```

## 📊 Security Monitoring

### Log Analysis

```bash
# Monitor auth attempts
docker logs aiyu-app | grep "login"

# Check for 401/403 errors
docker logs aiyu-app | grep -E "(401|403)"

# Monitor API usage
docker logs aiyu-app | grep "/api"

# Check for suspicious patterns
docker logs aiyu-app | grep -E "(sql|script|eval|exec)"
```

### Automated Monitoring

```bash
# Create monitoring script
nano /var/www/portfolio/monitor.sh
```

```bash
#!/bin/bash
LOG_FILE="/var/log/portfolio/security.log"

# Check failed login attempts
FAILED_LOGINS=$(docker logs aiyu-app --since 1h | grep "login failed" | wc -l)
if [ $FAILED_LOGINS -gt 10 ]; then
    echo "[$(date)] ALERT: $FAILED_LOGINS failed login attempts in last hour" >> $LOG_FILE
    # Send email alert
    echo "Security Alert: Multiple failed logins" | mail -s "Security Alert" admin@example.com
fi

# Check CPU usage
CPU_USAGE=$(docker stats aiyu-app --no-stream --format "{{.CPUPerc}}" | sed 's/%//')
if (( $(echo "$CPU_USAGE > 80" | bc -l) )); then
    echo "[$(date)] ALERT: High CPU usage: $CPU_USAGE%" >> $LOG_FILE
fi

# Check memory usage
MEM_USAGE=$(docker stats aiyu-app --no-stream --format "{{.MemPerc}}" | sed 's/%//')
if (( $(echo "$MEM_USAGE > 90" | bc -l) )); then
    echo "[$(date)] ALERT: High memory usage: $MEM_USAGE%" >> $LOG_FILE
fi
```

```bash
# Run every 5 minutes
crontab -e
*/5 * * * * /var/www/portfolio/monitor.sh
```

## 🔐 Database Security

### MongoDB Security

```yaml
# docker-compose.yml
mongodb:
  image: mongo:6.0
  environment:
    MONGO_INITDB_ROOT_USERNAME: ${MONGO_ROOT_USERNAME}
    MONGO_INITDB_ROOT_PASSWORD: ${MONGO_ROOT_PASSWORD}
  networks:
    - backend  # Isolated network
  volumes:
    - mongodb_data:/data/db
    - ./mongo-init.js:/docker-entrypoint-initdb.d/init.js:ro
```

**Network Isolation**:
```yaml
networks:
  backend:
    driver: bridge
    internal: true  # No external access
  frontend:
    driver: bridge
```

### Backup Security

```bash
# Encrypted backup
mongodump --uri="$MONGODB_URI" --archive | \
  openssl enc -aes-256-cbc -salt -out backup.enc -k "$BACKUP_PASSWORD"

# Restore
openssl enc -aes-256-cbc -d -in backup.enc -k "$BACKUP_PASSWORD" | \
  mongorestore --uri="$MONGODB_URI" --archive
```

## 🔑 Secrets Management

### Environment Variables

**Never commit secrets**:
```gitignore
.env
.env.local
.env.production
.env.*.local
```

**Use separate env files**:
- `.env.development` - Local development
- `.env.production` - Production (never commit)
- `.env.example` - Template only

### Secret Rotation Schedule

- **JWT Secret**: Every 90 days
- **API Keys**: Every 90 days
- **Admin Password**: Every 180 days
- **MongoDB Password**: Every 180 days

**Rotation Script**:
```bash
#!/bin/bash
echo "Generating new secrets..."

echo "JWT_SECRET=$(node -e "console.log(require('crypto').randomBytes(64).toString('hex'))")"
echo "BLOG_API_KEY=$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")"
echo "MONGO_ROOT_PASSWORD=$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")"
```

## 🛡️ Firewall Configuration

### UFW (Ubuntu)

```bash
# Reset firewall
sudo ufw --force reset

# Default policies
sudo ufw default deny incoming
sudo ufw default allow outgoing

# Allow SSH
sudo ufw allow 22/tcp

# Allow HTTP/HTTPS
sudo ufw allow 80/tcp
sudo ufw allow 443/tcp

# Enable firewall
sudo ufw enable

# Check status
sudo ufw status verbose
```

### Fail2ban

```bash
# Install
sudo apt install fail2ban -y

# Configure
sudo nano /etc/fail2ban/jail.local
```

```ini
[DEFAULT]
bantime = 3600
findtime = 600
maxretry = 5

[sshd]
enabled = true

[nginx-http-auth]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log

[nginx-limit-req]
enabled = true
port = http,https
logpath = /var/log/nginx/error.log
maxretry = 10
```

```bash
# Start service
sudo systemctl enable fail2ban
sudo systemctl start fail2ban

# Check status
sudo fail2ban-client status
```

## 📋 Security Checklist

### Before Deployment

- [ ] Generate strong, random credentials
- [ ] Never use default passwords
- [ ] Set correct `NEXT_PUBLIC_BASE_URL`
- [ ] Enable HTTPS/SSL
- [ ] Configure firewall
- [ ] Setup rate limiting
- [ ] Enable security headers
- [ ] Verify Docker security
- [ ] Test authentication
- [ ] Run security audit

### After Deployment

- [ ] Run `npm run docker:verify`
- [ ] Test admin login
- [ ] Check SSL certificate
- [ ] Verify HTTPS redirect
- [ ] Test rate limiting
- [ ] Review server logs
- [ ] Setup monitoring
- [ ] Configure automated backups
- [ ] Document credentials securely
- [ ] Setup alerting

### Monthly Maintenance

- [ ] Review security logs
- [ ] Check for failed login attempts
- [ ] Update dependencies
- [ ] Review API usage
- [ ] Test backup restoration
- [ ] Run malware scan
- [ ] Check SSL expiry
- [ ] Review firewall rules

### Quarterly Tasks

- [ ] Rotate API keys
- [ ] Update admin password
- [ ] Security audit
- [ ] Penetration testing
- [ ] Review access logs
- [ ] Update documentation

## 🚨 Incident Response

### If Breach Detected

1. **Contain**:
   ```bash
   npm run docker:down
   sudo ufw deny from [attacker-ip]
   ```

2. **Investigate**:
   ```bash
   docker logs aiyu-app > breach-logs.txt
   cat /var/log/nginx/access.log | grep [suspicious-pattern]
   ```

3. **Remediate**:
   ```bash
   # Rotate all secrets
   # Rebuild from clean source
   git reset --hard origin/main
   npm run docker:clean
   npm run docker:build
   ```

4. **Recovery**:
   ```bash
   # Restore from backup
   # Verify integrity
   npm run docker:verify
   ```

5. **Document**: Record incident details and preventive measures

## 📚 Additional Resources

- **[OWASP Top 10](https://owasp.org/www-project-top-ten/)**
- **[Docker Security Best Practices](https://docs.docker.com/engine/security/)**
- **[Next.js Security](https://nextjs.org/docs/advanced-features/security-headers)**
- **[MongoDB Security](https://docs.mongodb.com/manual/security/)**

---

**Next**: [Common Issues](Common-Issues) →

---

## 📖 Wiki Navigation

| Getting Started | Features | Development | Deployment | Help |
|----------------|----------|-------------|------------|------|
| [Quick Start](Quick-Start) | [Admin Panel](Admin-Panel) | [API Docs](API-Documentation) | [Deploy Guide](Deployment-Guide) | [Common Issues](Common-Issues) |
| [Installation](Installation-Guide) | [Admin Manual](Admin-Panel-Manual) | [API Legacy](API-Documentation-Legacy) | [Security](Security-Guide) | [GitHub](https://github.com/aiyu-ayaan/Aiyu) |
| [Configuration](Configuration) | | [DB Seeding](Database-Seeding) | | |

**[← Back to Home](Home)** | **[← Previous: Deployment Guide](Deployment-Guide)** | **Next: [Common Issues](Common-Issues) →**
