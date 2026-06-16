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

### JWT Token Security (`src/lib/auth.js`)

**Token Generation**:
```javascript
import { SignJWT } from 'jose';

const secretKey = process.env.JWT_SECRET;
if (!secretKey) {
  throw new Error('JWT_SECRET environment variable must be set');
}
const key = new TextEncoder().encode(secretKey);

export async function encrypt(payload) {
  return await new SignJWT(payload)
    .setProtectedHeader({ alg: 'HS256' })
    .setIssuedAt()
    .setExpirationTime('24h')
    .sign(key);
}
```

**Important**: there is **no fallback secret**. If `JWT_SECRET` is unset,
the app throws at import time rather than starting with a guessable
default — a previous version of this code fell back to a hardcoded
literal, which would have let anyone forge admin sessions. Always set a
strong, random `JWT_SECRET` (64+ hex characters) before deploying.

**Token Verification**:
```javascript
import { jwtVerify } from 'jose';

export async function decrypt(input) {
  try {
    const { payload } = await jwtVerify(input, key, { algorithms: ['HS256'] });
    return payload;
  } catch {
    return null;
  }
}
```
The algorithm is explicitly pinned to `HS256` on verification, so a
forged token with `alg: none` or a different algorithm is rejected.

### Admin Credential Security

There's no per-user table or password hashing library in this codebase —
the admin account is a single set of credentials compared directly
against `ADMIN_USERNAME`/`ADMIN_PASSWORD` environment variables
(`src/lib/auth.js`):

```javascript
if (username === process.env.ADMIN_USERNAME && password === process.env.ADMIN_PASSWORD) {
  // issue session
}
```

Because there's no hashing, the strength of this check depends entirely
on **how strong and secret `ADMIN_PASSWORD` is** and on protecting `.env`
from exposure. Recommendations:
- Minimum 12 characters, mixed case + numbers + symbols
- Treat `.env`/`.env.production` as secrets — never commit them, restrict file permissions
- Rotate `ADMIN_PASSWORD` and `JWT_SECRET` together if you suspect either leaked

API keys/tokens that *are* compared this way elsewhere
(`src/lib/blogApiAuth.js`) use `crypto.timingSafeEqual` against a SHA-256
hash for the bearer-token variant, to avoid timing side-channels.

### Session Security

- **HttpOnly Cookies**: Prevent JS/XSS access to the session cookie
- **Secure Flag**: HTTPS only in production
- **SameSite=strict**: Prevent CSRF
- **24-hour expiry**, matching the JWT's `setExpirationTime('24h')`

Actual implementation (`src/lib/auth.js`):
```javascript
(await cookies()).set('session', session, {
  expires,
  httpOnly: true,
  secure: process.env.NODE_ENV === 'production',
  sameSite: 'strict',
});
```
The same flags are applied on logout (clearing the cookie), so a stale
cookie can't be replayed cross-site either.

## 🛡️ API Security

### Rate Limiting

There's no `express-rate-limit` dependency in this codebase — rate
limiting is a small custom in-memory implementation spread across three
files:

```javascript
// src/middleware/auth.js — sliding-window limiter used by e.g. the
// uploads route. Per-identifier arrays, hard-capped at 5000 tracked
// identifiers so a flood of distinct IPs can't grow the Map unbounded.
export function checkRateLimit(identifier, maxRequests = 10, windowMs = 60000) { /* ... */ }

// src/lib/trafficControl.js — request-count + concurrency limiting for
// public routes, also hard-capped per bucket.
export function reserveRequestSlot(name, clientId, options) { /* ... */ }

// src/lib/upstreamControl.js — circuit breaker + fetchWithTimeout for
// outbound calls (AI providers), keyed by a small fixed set of service
// names, not user input.
export async function runWithCircuitBreaker(name, operation, options) { /* ... */ }
```

Tune via env vars: `PUBLIC_ROUTE_RATE_LIMIT`, `PUBLIC_ROUTE_WINDOW_MS`,
`PUBLIC_ROUTE_MAX_CONCURRENT`, `UPSTREAM_BREAKER_FAILURE_THRESHOLD`,
`UPSTREAM_BREAKER_RESET_MS`.

Since this state lives in process memory, it resets on every restart/
deploy and is **per-instance** if you ever scale to multiple app
containers — fine for a single-instance portfolio, but not a substitute
for a shared store (Redis) if you horizontally scale.

### API Key Security

Two independent mechanisms protect the external Blog API
(`src/lib/blogApiAuth.js`):

```javascript
// 1. Static key via header, compared against env (or JWT_SECRET as fallback)
export function validateExternalApiKey(request) {
  const apiKey = request.headers.get('x-api-key');
  const validApiKey = process.env.BLOG_API_KEY || process.env.JWT_SECRET;
  return Boolean(apiKey && validApiKey && apiKey === validApiKey);
}

// 2. Per-token bearer auth: SHA-256 hash compared with crypto.timingSafeEqual
// against a hash stored in Config.blogApiTokenHash (admin-issued, revocable)
export async function validateBearerBlogToken(request) { /* ... */ }
```

**Key Rotation**:
```bash
# Generate new static API key
node -e "console.log(require('crypto').randomBytes(32).toString('hex'))"

# Update BLOG_API_KEY in .env, then restart
npm run docker:down && npm run docker:up
```
The bearer-token variant can be rotated from the admin panel without a
restart, since it's looked up from the database per request.

### Input Validation

There's no `validator` package dependency — input checks are done
ad-hoc per route/form (required fields, length checks, Prisma's own
column types). If you add new user-facing forms, validate at the API
boundary before writing to the database, e.g.:

```javascript
if (!data.title || data.title.length < 3) {
  return NextResponse.json({ error: 'Title must be at least 3 characters' }, { status: 400 });
}
```

### Cross-Origin Requests

There's no explicit CORS configuration in `next.config.mjs` — API
routes are same-origin by default (no `Access-Control-Allow-Origin`
header is set), so browser-based cross-site requests are blocked by the
browser itself. The external Blog API is the intentional exception,
authenticated via the API key mechanisms above rather than CORS.

## 🔒 Security Headers

### Content Security Policy (actual, `next.config.mjs`)

```javascript
const cspDirectives = [
  "default-src 'self'",
  "script-src 'self' 'unsafe-inline' 'unsafe-eval' https://pagead2.googlesyndication.com https://www.googletagmanager.com https://www.google-analytics.com https://*.googlesyndication.com",
  "style-src 'self' 'unsafe-inline' https://fonts.googleapis.com",
  "img-src 'self' data: blob: https: http:",
  "font-src 'self' https://fonts.gstatic.com data:",
  "connect-src 'self' https://*.githubusercontent.com https://api.github.com https://www.google-analytics.com https://pagead2.googlesyndication.com",
  "frame-src 'self' https://pagead2.googlesyndication.com",
  "object-src 'none'",
  "base-uri 'self'",
  "form-action 'self'",
  "frame-ancestors 'none'",
];

const securityHeaders = [
  { key: 'Content-Security-Policy', value: cspDirectives.join('; ') },
  { key: 'Strict-Transport-Security', value: 'max-age=63072000; includeSubDomains; preload' },
  { key: 'X-Content-Type-Options', value: 'nosniff' },
  { key: 'X-Frame-Options', value: 'DENY' },
  { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
];
```

Applied via the `headers()` function in `next.config.mjs` to every public
HTML route — there's no separate Edge middleware doing this, it's
configured declaratively in Next's own config. `script-src` allows
`unsafe-inline`/`unsafe-eval` because of third-party ad/analytics scripts
(AdSense, Google Analytics); if you remove those integrations you can
tighten this directive.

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

### PostgreSQL Security

```yaml
# docker-compose.yml (actual)
postgres:
  image: postgres:17-alpine
  environment:
    POSTGRES_USER: ${POSTGRES_USER:-aiyu}
    POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
    POSTGRES_DB: ${POSTGRES_DB:-aiyu}
  volumes:
    - postgres_data:/var/lib/postgresql/data
  networks:
    - aiyu-network
  mem_limit: ${POSTGRES_MEMORY_LIMIT:-512m}
```

Postgres has no published port in the default Compose stack — only the
`app` service can reach it over the internal `aiyu-network`. If you need
host access for `psql`/Prisma Studio, uncomment the `ports:` mapping in
`docker-compose-dev.yml` rather than exposing it in production.

### Backup Security

```bash
# Plain Postgres dump
docker exec aiyu-postgres pg_dump -U aiyu aiyu > backup.sql

# Encrypted backup
docker exec aiyu-postgres pg_dump -U aiyu aiyu | \
  openssl enc -aes-256-cbc -salt -pbkdf2 -out backup.sql.enc -k "$BACKUP_PASSWORD"

# Restore
openssl enc -aes-256-cbc -d -pbkdf2 -in backup.sql.enc -k "$BACKUP_PASSWORD" | \
  docker exec -i aiyu-postgres psql -U aiyu -d aiyu
```

Or use the app's own export/import (Admin Panel → Database), which
produces a single zip with `data.json` + `public/uploads/` — simpler to
restore and includes uploaded files, not just rows.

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

- **JWT Secret**: Every 90 days (note: rotating it invalidates all active admin sessions immediately)
- **API Keys**: Every 90 days
- **Admin Password**: Every 180 days
- **Postgres Password**: Every 180 days

**Rotation Script**:
```bash
#!/bin/bash
echo "Generating new secrets..."

echo "JWT_SECRET=$(node -e "console.log(require('crypto').randomBytes(64).toString('hex'))")"
echo "BLOG_API_KEY=$(node -e "console.log(require('crypto').randomBytes(32).toString('hex'))")"
echo "POSTGRES_PASSWORD=$(node -e "console.log(require('crypto').randomBytes(24).toString('hex'))")"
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
- **[PostgreSQL Security](https://www.postgresql.org/docs/current/security.html)**

---

**[← Previous: Deployment Guide](Deployment-Guide)** | **Next: [Common Issues](Common-Issues) →**
