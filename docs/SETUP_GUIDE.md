# Complete Setup Guide - Signalist

This guide provides step-by-step instructions to get Signalist running locally from scratch.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Getting API Keys](#getting-api-keys)
3. [Local Setup](#local-setup)
4. [Database Configuration](#database-configuration)
5. [Testing the Setup](#testing-the-setup)
6. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Make sure you have installed:

- **Node.js** (18.x or higher) - [Download](https://nodejs.org/)
- **npm** (comes with Node.js)
- **Git** - [Download](https://git-scm.com/)
- **MongoDB** (Local or Atlas account)
- A **Gmail account** (for email service)

### Verify Installation

```bash
node --version    # Should show v18.x or higher
npm --version     # Should show 8.x or higher
git --version     # Should show git version
```

---

## Getting API Keys

### 1. Finnhub API Key

**Purpose:** Stock data, company profiles, and news

**Steps:**

1. Visit https://finnhub.io
2. Click "Sign up for free" (or log in if you have account)
3. Navigate to Dashboard
4. Copy the API key shown in the dashboard
5. Save it securely

**Tier:** Free tier includes:

- 60 API calls/minute
- Company news
- Stock profiles
- Market data

**Limits:**

- Sandbox/test calls unlimited
- Production: Check current plan limits

---

### 2. Google Gemini API Key

**Purpose:** AI-powered email generation

**Steps:**

1. Visit https://ai.google.dev
2. Click "Get API key in Google Cloud Console" (May need to create account)
3. Create a new project:
   - New Project → Enter name → Create
4. Wait for project creation
5. Go to APIs & Services → Credentials
6. Click "Create Credentials" → API Key
7. Copy the generated API key
8. Keep the browser tab open

**Important:**

- ✅ Use this key in environment variables
- ⚠️ Restrict key to only Gemini API in production
- ⚠️ Never commit API keys to Git

**Free Tier:**

- 60 requests/minute
- Various Gemini models available
- Check quotas: https://console.cloud.google.com/apis/dashboard

---

### 3. Better Auth Secret

**Purpose:** Session encryption

**Generate locally:**

On Windows (PowerShell):

```powershell
$random = [byte[]]::new(16)
$rng = [System.Security.Cryptography.RNGCryptoServiceProvider]::new()
$rng.GetBytes($random)
$hex = ($random | ForEach-Object { $_.ToString("x2") }) -join ''
Write-Host $hex
```

On macOS/Linux (Bash):

```bash
openssl rand -hex 16
```

Or use online [UUID generator](https://www.uuidgenerator.net/) and remove hyphens.

---

### 4. Gmail App Password

**Purpose:** Email delivery via Nodemailer

**Steps:**

1. Go to https://myaccount.google.com
2. Click "Security" in left sidebar
3. Enable "2-Step Verification" if not enabled:
   - Add phone number
   - Follow verification process
4. Go back to Security
5. Find "App passwords" (appears after 2FA enabled)
6. Select:
   - App: Mail
   - Device: Windows Computer (or your OS)
7. Click Generate
8. Copy the 16-character password shown
9. Paste into `.env.local`

**Important:**

- ✅ Use this app-specific password, not your Gmail password
- ⚠️ Never share this password
- ✅ Different from your actual Gmail password

---

### 5. MongoDB Connection String

**Option A: MongoDB Atlas (Cloud)**

1. Visit https://www.mongodb.com/cloud/atlas
2. Create free account or log in
3. Create a new cluster:
   - Click "Create" → Select Free tier
   - Select region closest to you
   - Click "Create Cluster"
4. Wait for cluster to deploy (5-10 minutes)
5. Click "Connect"
6. Choose "Drivers" connection method
7. Copy connection string
8. Replace `<password>` with your database password
9. Replace `<username>` with your database username
10. Add `/signalist` after `.net` to specify database name

**Format:**

```
mongodb+srv://username:password@cluster0.xxxxx.mongodb.net/signalist?retryWrites=true&w=majority
```

**Option B: Local MongoDB**

1. [Install MongoDB Community Edition](https://docs.mongodb.com/manual/installation/)
2. Start MongoDB service:
   - **Windows:** MongoDB should auto-start
   - **macOS:** `brew services start mongodb-community`
   - **Linux:** `sudo systemctl start mongod`
3. Default connection string:
   ```
   mongodb://localhost:27017/signalist
   ```

---

## Local Setup

### Step 1: Clone Repository

```bash
git clone https://github.com/your-username/signalist.git
cd signalist
```

Or if you already have the project:

```bash
cd "Share Market"
```

### Step 2: Create Environment File

Create `.env.local` in the project root:

```bash
# Windows (PowerShell)
New-Item -Path .env.local -ItemType File

# macOS/Linux
touch .env.local
```

### Step 3: Fill Environment Variables

Open `.env.local` and add:

```env
# === DATABASE ===
MONGODB_URI=mongodb+srv://username:password@cluster.mongodb.net/signalist?retryWrites=true&w=majority

# === AUTHENTICATION ===
BETTER_AUTH_SECRET=your-32-char-hex-string-from-openssl-rand-hex-16
BETTER_AUTH_URL=http://localhost:3000

# === FINNHUB API ===
FINNHUB_API_KEY=your-finnhub-api-key
NEXT_PUBLIC_FINNHUB_API_KEY=your-finnhub-api-key

# === GOOGLE GEMINI AI ===
GEMINI_API_KEY=your-google-gemini-api-key

# === EMAIL SERVICE ===
NODEMAILER_EMAIL=your-email@gmail.com
NODEMAILER_PASSWORD=your-16-char-app-password

# === APPLICATION ===
NODE_ENV=development
```

**Replace:**

- `username` → Your MongoDB username
- `password` → Your MongoDB password
- `cluster` → Your cluster name (from MongoDB Atlas)
- All `your-...` values with actual API keys

### Step 4: Install Dependencies

```bash
npm install
```

This reads `package.json` and installs all required packages.

**Time:** Usually 3-5 minutes depending on internet speed

### Step 5: Verify Environment Setup

```bash
node -e "console.log(process.env.MONGODB_URI ? '✓ Env loaded' : '✗ Env missing')"
```

Should output: `✓ Env loaded`

---

## Database Configuration

### Create MongoDB Database

**For MongoDB Atlas:**

1. Go to your cluster
2. Click "Collections"
3. Click "Create Database"
4. Database name: `signalist`
5. Collection name: `users` (optional, auth creates automatically)
6. Click "Create"

**For Local MongoDB:**

```bash
mongo
# In mongo shell:
use signalist
db.createCollection("users")
exit
```

### Initialize Database Schema

Signalist uses Mongoose for schema management. Better Auth automatically creates required collections:

- `user` - User accounts
- `sessions` - Session data
- `accounts` - OAuth/external accounts

Additional collections:

- `watchlist` - User watchlists (auto-created on first insert)

**No manual schema creation needed!** Mongoose handles it automatically.

---

## Testing the Setup

### Test 1: Database Connection

```bash
npm run test:db
```

**Expected output:**

```
✓ Connected to database development - mongodb://localhost:27017/signalist
Collections created successfully
```

**If fails:**

- Check MONGODB_URI in `.env.local`
- Verify MongoDB is running
- Check connection string format

---

### Test 2: Start Development Server

```bash
npm run dev
```

**Expected output:**

```
  ▲ Next.js 15.5.2
  - Local:        http://localhost:3000
```

**Open browser:**

- Navigate to http://localhost:3000
- Should see login page

---

### Test 3: Sign Up Flow

1. Click "Sign up?" link
2. Fill form:
   - Full Name: Test User
   - Email: test@example.com
   - Password: TestPassword123
   - Country: United States
   - Other fields: Select any option
3. Click "Create Account"

**Expected:**

- ✅ Account created
- ✅ Redirected to dashboard
- ✅ Welcome email sent (check terminal for errors)
- ✅ User appears in MongoDB

**Verify in Database:**

```bash
mongo signalist
db.user.find({email: "test@example.com"})
```

Should show user document.

---

### Test 4: Stock Search

1. On dashboard, click Search button or press Ctrl+K
2. Type "apple"
3. Click on Apple (AAPL)

**Expected:**

- ✅ Results appear from Finnhub
- ✅ Navigates to stock details page
- ✅ TradingView charts load

**If search fails:**

- Check FINNHUB_API_KEY
- Check browser console for API errors
- Verify Finnhub account is active

---

### Test 5: Watchlist

1. On stock details page
2. Click "Add to Watchlist" button
3. Should see confirmation

**Expected:**

- ✅ Toast notification appears
- ✅ Button text changes
- ✅ Entry added to `watchlist` collection

**Verify in Database:**

```bash
db.watchlist.find({symbol: "AAPL"})
```

---

### Test 6: Email Service (Gmail)

Check terminal for email sending logs:

```
[nodemailer] Sending welcome email to test@example.com
Email sent successfully: <message-id>
```

**If emails fail:**

- Verify NODEMAILER_EMAIL and NODEMAILER_PASSWORD
- Check Gmail account has 2FA enabled
- Verify app password was generated (not account password)
- Check "Less secure apps" setting (if using account password)

---

## Troubleshooting

### Issue: "MONGODB_URI is not configured"

**Cause:** `.env.local` not found or missing MONGODB_URI

**Solution:**

1. Verify `.env.local` exists in project root
2. Check file has `MONGODB_URI=...`
3. Restart development server after changes

```bash
# Stop server (Ctrl+C)
npm run dev  # Restart
```

### Issue: "Invalid API key" from Finnhub

**Cause:** Wrong or missing API key

**Solution:**

1. Go to https://finnhub.io/dashboard
2. Copy API key (not website key)
3. Update both:
   - `FINNHUB_API_KEY`
   - `NEXT_PUBLIC_FINNHUB_API_KEY`
4. Restart server

### Issue: MongoDB Connection Timeout

**Cause:** Network firewall or wrong connection string

**Solution for Atlas:**

1. Go to Security → Network Access
2. Add IP address or 0.0.0.0/0 (allow all)
3. Wait 5 minutes for changes
4. Try reconnecting

**For Local:**

1. Verify MongoDB is running:
   ```bash
   # Windows - Check Services
   # macOS
   brew services list | grep mongodb
   # Linux
   sudo systemctl status mongod
   ```

### Issue: Email Not Sending

**Cause:** Gmail credentials or configuration

**Solutions:**

1. Verify 2FA is enabled:
   - Go to https://myaccount.google.com/security
   - Check "2-Step Verification" is ON

2. Verify app password:
   - Go to App passwords
   - Should show "Mail" and your device
   - Copy exact 16-character password

3. Try with Gmail SMTP directly:

   ```bash
   npm install nodemailer
   node -e "require('nodemailer').createTransport({...}).verify(callback)"
   ```

4. Check for Gmail security alerts:
   - Check email inbox
   - Approve suspicious activity if prompted

### Issue: Port 3000 Already in Use

**Error:** `Error: listen EADDRINUSE: address already in use :::3000`

**Solution:**

```bash
# Find process using port 3000
# Windows
netstat -ano | findstr :3000
taskkill /PID <PID> /F

# macOS/Linux
lsof -i :3000
kill -9 <PID>

# Or use different port
npm run dev -- -p 3001
```

### Issue: TypeScript/ESLint Errors

**During Build:**

- These errors are ignored in next.config.ts
- For development, check warnings in terminal
- Fix issues in source files before committing

### Issue: TradingView Widgets Not Loading

**Cause:** Ad blocker or CSP policy

**Solution:**

1. Disable ad blockers temporarily
2. Check browser console for CSP errors
3. Verify widget script URLs are accessible:
   - https://s3.tradingview.com/external-embedding/embed-widget-*.js

---

## Next Steps

After successful setup:

1. **Explore the codebase** - Review DOCUMENTATION.md
2. **Read API guide** - See API_INTEGRATION.md
3. **Understand architecture** - Review project structure
4. **Start developing** - Create a feature branch
5. **Test thoroughly** - Before committing changes

---

## Environment Checklist

Before claiming setup is complete:

- [ ] Node.js installed (v18+)
- [ ] `.env.local` created with all variables
- [ ] MongoDB connection tested (`npm run test:db` passes)
- [ ] Development server runs (`npm run dev`)
- [ ] Sign up works and creates user in DB
- [ ] Stock search returns results
- [ ] Welcome email received
- [ ] Watchlist functionality works
- [ ] No console errors (except expected)

If all checked ✓, you're ready to develop!

---

**Still having issues?** Check the Troubleshooting section or review DOCUMENTATION.md for more details.
