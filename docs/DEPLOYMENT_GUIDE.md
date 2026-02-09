# Deployment Guide - Signalist

This guide provides step-by-step instructions to deploy Signalist to production environments.

## Table of Contents

1. [Pre-deployment Checklist](#pre-deployment-checklist)
2. [Vercel Deployment](#vercel-deployment)
3. [AWS Deployment](#aws-deployment)
4. [Self-Hosted Deployment](#self-hosted-deployment)
5. [Environment Configuration](#environment-configuration)
6. [Post-Deployment Testing](#post-deployment-testing)
7. [Monitoring & Maintenance](#monitoring--maintenance)
8. [Scaling](#scaling)

---

## Pre-deployment Checklist

Before deploying to production:

### Code Quality

- [ ] All code reviewed and tested locally
- [ ] No console.error() logs left (except intentional)
- [ ] TypeScript errors resolved
- [ ] ESLint warnings addressed
- [ ] No hardcoded credentials or API keys
- [ ] API keys moved to environment variables

### Features

- [ ] Authentication works end-to-end
- [ ] Email sending tested
- [ ] Stock search returns results
- [ ] Watchlist CRUD operations work
- [ ] Inngest jobs execute successfully
- [ ] TradingView widgets load

### Security

- [ ] HTTPS enabled (automatic on most platforms)
- [ ] CORS configured if needed
- [ ] Rate limiting considered
- [ ] Input validation in place
- [ ] SQL injection N/A (using MongoDB), but validate inputs
- [ ] XSS prevention (React escapes by default)

### Performance

- [ ] Database indexes created
- [ ] API caching configured
- [ ] Images optimized
- [ ] Code splitting enabled (Next.js default)
- [ ] Turbopack build completes successfully

### Testing

- [ ] Manual testing on production-equivalent setup
- [ ] Test sign-up → welcome email flow
- [ ] Test daily news email scheduling
- [ ] Test all API integrations
- [ ] Test error scenarios

---

## Vercel Deployment

### Why Vercel?

- Made by Next.js creators
- Zero-config deployment
- Automatic HTTPS and domain
- Built-in analytics
- Easy CI/CD with GitHub

### Step 1: Prepare Repository

```bash
# Ensure code is committed
git add .
git commit -m "Prepare for production deployment"
git push origin main
```

**Repository Requirements:**

- GitHub, GitLab, or Bitbucket repo
- Public or private (both supported)
- Main branch ready for deployment

### Step 2: Connect to Vercel

**Option A: Via Web Dashboard**

1. Go to https://vercel.com
2. Click "New Project"
3. Select your repository
4. Click "Import"

**Option B: Via CLI**

```bash
npm i -g vercel
vercel link
vercel deploy --prod
```

---

### Step 3: Configure Environment Variables

**In Vercel Dashboard:**

1. Go to Project → Settings → Environment Variables
2. Add each variable:

```
MONGODB_URI = mongodb+srv://username:password@cluster.mongodb.net/signalist...
BETTER_AUTH_SECRET = <your-secret>
BETTER_AUTH_URL = https://yourdomain.com
FINNHUB_API_KEY = <your-api-key>
NEXT_PUBLIC_FINNHUB_API_KEY = <your-api-key>
GEMINI_API_KEY = <your-api-key>
NODEMAILER_EMAIL = <your-gmail@gmail.com>
NODEMAILER_PASSWORD = <your-app-password>
INNGEST_SIGNING_KEY = <your-key>
INNGEST_EVENT_KEY = <your-key>
NODE_ENV = production
```

**Important:**

- ✅ NEXT*PUBLIC*\* variables are safe to expose
- ⚠️ Never share other API keys
- ✅ Vercel encrypts all variables
- ✅ Different values per environment (preview/production) supported

### Step 4: Verify Build

Vercel automatically runs:

```bash
npm install
npm run build
```

**Check Logs:**

- Build completes without errors
- No TypeScript errors (ignored but logged)
- Bundle size reasonable

### Step 5: Deploy

**Automatic (Recommended):**

- Push to main branch
- Vercel automatically builds and deploys
- Review deployment in dashboard

**Manual:**

```bash
vercel deploy --prod
```

### Step 6: Update Database IPs

For MongoDB Atlas:

1. Go to Security → Network Access
2. Add Vercel IP ranges:
   - Add IP: 0.0.0.0/0 (allow all, less secure)
   - Or whitelist Vercel's IPs (more secure)

### Step 7: Configure Custom Domain

1. In Vercel dashboard → Settings → Domains
2. Add custom domain
3. Update DNS records per Vercel instructions
4. Update BETTER_AUTH_URL environment variable

---

### Step 8: Test Production Deployment

```bash
# Test sign-up
https://yourdomain.com/sign-up

# Check email received
# (sign-up should trigger welcome email)

# Test stock search
# Use Cmd/Ctrl+K to search

# Check API calls in Network tab
# Verify Finnhub returns data
```

---

## AWS Deployment

### Architecture

```
CloudFront (CDN)
    ↓
API Gateway
    ↓
Lambda / EC2 + Load Balancer
    ↓
RDS (Database) or MongoDB Atlas
```

### Option 1: AWS Amplify (Easiest)

Similar to Vercel, minimal configuration needed.

```bash
# Install AWS Amplify CLI
npm install -g @aws-amplify/cli

# Connect repo
amplify init

# Deploy
amplify publish
```

### Option 2: EC2 + Application Load Balancer

#### Launch EC2 Instance

1. **Go to EC2 Dashboard**
2. **Launch Instance:**
   - AMI: Ubuntu 22.04 LTS
   - Instance Type: t3.medium (minimum)
   - Storage: 30GB SSD
   - Security Group: Allow 80, 443, 22

3. **Connect to Instance:**
   ```bash
   ssh -i key.pem ec2-user@public-ip
   ```

#### Install Dependencies

```bash
# Update system
sudo apt update && sudo apt upgrade -y

# Install Node.js
curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
sudo apt install -y nodejs

# Install PM2 (process manager)
sudo npm install -g pm2

# Install Nginx (reverse proxy)
sudo apt install -y nginx

# Install Git
sudo apt install -y git
```

#### Deploy Application

```bash
# Clone repository
git clone https://github.com/username/signalist.git
cd signalist

# Install dependencies
npm install --production

# Build
npm run build

# Start with PM2
pm2 start "npm start" --name "signalist"
pm2 startup
pm2 save
```

#### Configure Nginx

```bash
sudo nano /etc/nginx/sites-available/default
```

**Configuration:**

```nginx
upstream signalist {
    server 127.0.0.1:3000;
}

server {
    listen 80;
    server_name yourdomain.com;

    location / {
        proxy_pass http://signalist;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

**Enable:**

```bash
sudo service nginx restart
```

#### Set Up SSL (Let's Encrypt)

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d yourdomain.com
```

#### Environment Variables

```bash
nano .env.local
# Add all production variables

# Create .env.production if needed
cp .env.local .env.production
```

---

### Option 3: ECS (Container Deployment)

#### Create Docker Image

```dockerfile
# Dockerfile
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install --production

COPY . .
RUN npm run build

ENV NODE_ENV production

EXPOSE 3000

CMD ["npm", "start"]
```

#### Push to ECR

```bash
# Create ECR repository
aws ecr create-repository --repository-name signalist

# Build and push
docker build -t signalist .
docker tag signalist:latest [account-id].dkr.ecr.[region].amazonaws.com/signalist:latest
docker push [account-id].dkr.ecr.[region].amazonaws.com/signalist:latest
```

#### Create ECS Cluster

1. **Go to ECS Dashboard**
2. **Create Cluster** → Select EC2 or Fargate
3. **Create Task Definition:**
   - Image: Your ECR image
   - Memory: 512MB
   - CPU: 256
   - Environment variables: Add all required
4. **Create Service:**
   - Task definition: Your definition
   - Number of tasks: 2 (for HA)
   - Load balancer: Application Load Balancer

---

## Self-Hosted Deployment

### Digital Ocean / Linode / Vultr

**Similar to AWS EC2:**

1. Create droplet (Ubuntu 22.04)
2. SSH into server
3. Install Node.js and dependencies
4. Clone repository
5. Install and build
6. Configure Nginx + SSL
7. Set environment variables
8. Start with PM2

### DigitalOcean App Platform (Easier)

1. Connect GitHub repository
2. Select Node.js environment
3. Add environment variables
4. Deploy

Automatic continuous deployment on every push to main.

---

## Environment Configuration

### Production Environment Variables

```env
# === DATABASE ===
MONGODB_URI=mongodb+srv://prod-user:prod-pass@prod-cluster.mongodb.net/signalist?...

# === AUTHENTICATION ===
BETTER_AUTH_SECRET=<production-secret-32-chars>
BETTER_AUTH_URL=https://yourdomain.com

# === API KEYS ===
FINNHUB_API_KEY=<production-finnhub-key>
NEXT_PUBLIC_FINNHUB_API_KEY=<production-finnhub-key>
GEMINI_API_KEY=<production-gemini-key>

# === EMAIL SERVICE ===
NODEMAILER_EMAIL=noreply@yourdomain.com
NODEMAILER_PASSWORD=<gmail-app-password>

# === INNGEST ===
INNGEST_SIGNING_KEY=<production-inngest-key>
INNGEST_EVENT_KEY=<production-inngest-key>

# === APPLICATION ===
NODE_ENV=production
```

### Different Environments

**Development:**

```env
BETTER_AUTH_URL=http://localhost:3000
NODE_ENV=development
# Less strict logging, longer caches
```

**Staging:**

```env
BETTER_AUTH_URL=https://staging.yourdomain.com
NODE_ENV=production
# Test all integrations, but separate database
```

**Production:**

```env
BETTER_AUTH_URL=https://yourdomain.com
NODE_ENV=production
# All integrations active
```

---

## Post-Deployment Testing

### Checklist

- [ ] **Site Loads**

  ```bash
  curl https://yourdomain.com
  # Should return HTML
  ```

- [ ] **Sign Up Works**
  1. Navigate to /sign-up
  2. Fill form
  3. Submit
  4. Check email (should arrive within 30 seconds)

- [ ] **Stock Search**
  1. Dashboard loaded
  2. Press Ctrl+K
  3. Type "apple"
  4. Results should appear

- [ ] **Watchlist**
  1. Click on a stock
  2. Click "Add to Watchlist"
  3. Verify toast notification

- [ ] **API Integrations**
  1. Open DevTools → Network
  2. Search for stock
  3. Check API response from Finnhub
  4. Verify charts load from TradingView

- [ ] **Database**
  1. Sign up with new account
  2. Check MongoDB for new user
  3. Verify watchlist entries created

- [ ] **Email Service**
  1. Check spam folder
  2. Verify welcome email formatted correctly
  3. Test daily news (set cron to 1 minute ahead, wait)

---

## Monitoring & Maintenance

### Error Tracking

**Option 1: Vercel Analytics**

- Automatic with Vercel
- Dashboard → Analytics
- Real User Monitoring

**Option 2: Sentry**

```bash
npm install @sentry/nextjs
```

**Configuration:**

```typescript
// sentry.config.ts
import * as Sentry from "@sentry/nextjs";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
});
```

### Database Monitoring

**MongoDB Atlas:**

- Go to Monitoring tab
- View:
  - Query performance
  - Connection count
  - Read/write latency
  - Storage usage
- Set up alerts for:
  - High CPU usage
  - Slow queries
  - Connection limits

### Logging

**Production Logs:**

```typescript
// Use structured logging
console.log(
  JSON.stringify({
    timestamp: new Date(),
    level: "info",
    event: "user_signup",
    userId: user.id,
    email: user.email,
  }),
);
```

**Log Aggregation:**

- Vercel: Automatic via dashboard
- AWS: CloudWatch Logs
- Self-hosted: Check `/var/log/pm2` or use ELK stack

### Updates & Patching

**Regular Maintenance:**

```bash
# Check for outdated packages
npm outdated

# Update minor versions
npm update

# Update all versions (be careful)
npm install

# Test locally
npm run dev

# Commit and push
git add package-lock.json
git commit -m "chore: update dependencies"
git push
```

**Security Updates:**

```bash
npm audit
npm audit fix  # Auto-fix vulnerabilities
```

---

## Scaling

### Database Scaling

**MongoDB Atlas:**

- Monitor storage usage
- When near limit: Upgrade tier
- Connection pool tuning:
  - Each server instance: 10-50 connections
  - Max total: 500 (varies by tier)

**Optimization:**

```typescript
// Use connection pooling
// Inngest handles automatic retry
// Cache expensive queries

// Add database indexes
db.watchlist.createIndex({ userId: 1, symbol: 1 }, { unique: true });
db.watchlist.createIndex({ userId: 1 });
```

### Application Scaling

**Vercel:**

- Automatic scaling
- Load distribution across regions
- No additional configuration needed

**AWS/Self-Hosted:**

**Option 1: Horizontal Scaling**

```bash
# Run multiple instances behind load balancer
pm2 start "npm start" -i max  # Cluster mode
```

**Option 2: Auto-scaling Group**

- Define minimum/maximum instances
- Scale based on CPU/memory
- Distribute traffic with Load Balancer

**Option 3: Containerization**

- Docker containers
- Kubernetes orchestration
- Auto-scaling based on metrics

### API Rate Limiting

**Client-side (Browser):**

- Debounce search: 300ms ✓
- Throttle scroll: Not implemented (consider adding)

**Server-side:**

```typescript
// Add rate limiter for Finnhub API calls
// Limit by user IP or authenticated user
// Use Redis for distributed rate limiting

import rateLimit from "express-rate-limit";

const limiter = rateLimit({
  windowMs: 60 * 1000, // 1 minute
  max: 30, // 30 requests per minute
});

app.use("/api/", limiter);
```

**Finnhub:**

- Free: 60 calls/minute (built-in)
- Consider upgrade for higher volume

### Caching Strategy

**API Responses:**

```typescript
// Cache Finnhub profile data
const revalidate = 3600; // 1 hour
const profile = await fetchJSON(url, revalidate);

// Cache news
const news = await fetchJSON(newsUrl, 300); // 5 minutes
```

**Database:**

```typescript
// Use Redis for frequently accessed data
import redis from "redis";

const client = redis.createClient({
  url: process.env.REDIS_URL,
});

// Cache user watchlist
const cached = await client.get(`watchlist:${userId}`);
if (cached) return JSON.parse(cached);
```

**CDN:**

- Vercel: Automatic CDN
- AWS: CloudFront
- Self-hosted: Add Cloudflare

---

## Rollback Plan

If deployment fails:

### Vercel

1. Go to Deployments
2. Find previous working deployment
3. Click "Redeploy"
4. All traffic redirected to previous version

### Self-Hosted

```bash
# Check PM2 logs
pm2 logs signalist

# Revert Git commit
git revert HEAD

# Rebuild and restart
npm run build
pm2 restart signalist
```

---

## Disaster Recovery

### Database Backup

**MongoDB Atlas:**

- Enable automated backups
- Set backup frequency: Every 6 hours
- Retention: 30 days
- Test restore process monthly

**Manual Backup:**

```bash
mongodump --mongodb-uri="mongodb+srv://..." --out=backup/
```

### Environment Variables Backup

Store securely (not in Git):

- Password manager
- AWS Secrets Manager
- HashiCorp Vault

### DNS & Domain

- Keep domain registrar updated
- 2FA on domain account
- Document DNS records

---

## Monitoring Checklist (Daily)

- [ ] Application response time normal
- [ ] No spike in error rates
- [ ] Database latency < 100ms
- [ ] API quota usage within limits
- [ ] Email delivery success rate > 95%
- [ ] No pending/failed jobs in Inngest

---

## Performance Targets

- **Page Load:** < 2 seconds (Largest Contentful Paint)
- **API Response:** < 500ms (average)
- **Database Query:** < 100ms
- **Email Delivery:** < 5 minutes (transactional), < 1 hour (batch)
- **Uptime:** 99.5% (target)

---

**Last Updated:** February 2026
