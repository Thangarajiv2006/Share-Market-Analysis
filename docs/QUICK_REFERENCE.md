# Quick Reference & Resources - Signalist

Quick lookup guide for common tasks and external resources.

## Table of Contents

1. [File Structure Quick Reference](#file-structure-quick-reference)
2. [Command Reference](#command-reference)
3. [External Resources](#external-resources)
4. [Common Tasks](#common-tasks)
5. [Troubleshooting Quick Fix](#troubleshooting-quick-fix)
6. [Environment Variables Checklist](#environment-variables-checklist)

---

## File Structure Quick Reference

### Pages & Routes

```
app/(auth)/sign-in/page.tsx          → Login page (http://localhost:3000/sign-in)
app/(auth)/sign-up/page.tsx          → Registration page (http://localhost:3000/sign-up)
app/(root)/page.tsx                  → Dashboard (http://localhost:3000/)
app/(root)/stocks/[symbol]/page.tsx  → Stock details (http://localhost:3000/stocks/AAPL)
app/layout.tsx                       → Root layout (global styles, Toaster)
```

### Components

```
components/Header.tsx                → Navigation header
components/SearchCommand.tsx         → Stock search dialog (Ctrl+K)
components/WatchlistButton.tsx       → Add/remove watchlist button
components/TradingViewWidget.tsx     → Chart renderer
components/UserDropdown.tsx          → User menu
components/NavItems.tsx              → Navigation items
components/forms/                    → Form components (Input, Select, etc.)
components/ui/                       → Radix UI wrapped components
```

### Server Logic

```
lib/actions/auth.actions.ts          → Sign up, sign in logic
lib/actions/finnhub.actions.ts       → Stock search, news fetching
lib/actions/watchlist.actions.ts     → Get user's watchlist
lib/actions/user.actions.ts          → User data operations
```

### Configuration

```
lib/constants.ts                     → App constants, TradingView configs
lib/utils.ts                         → Utility functions
lib/better-auth/auth.ts              → Authentication setup
lib/inngest/client.ts                → Inngest client
lib/inngest/functions.ts             → Background job definitions
lib/inngest/prompts.ts               → AI prompts
lib/nodemailer/index.ts              → Email service
lib/nodemailer/templates.ts          → Email templates
```

### Database

```
database/mongoose.ts                 → MongoDB connection
database/models/watchlist.model.ts   → Watchlist schema
```

### Types

```
types/global.d.ts                    → Global TypeScript types and interfaces
```

### Configuration Files

```
next.config.ts                       → Next.js configuration
tsconfig.json                        → TypeScript configuration
middleware.ts                        → Authentication middleware
.env.local                          → Environment variables (not in Git)
```

---

## Command Reference

### Development

```bash
npm run dev                          # Start dev server (http://localhost:3000)
npm run build                        # Build for production
npm run start                        # Start production server
npm run lint                         # Run ESLint
npm run test:db                      # Test MongoDB connection
```

### Database

```bash
# MongoDB CLI (if installed locally)
mongo                                # Open MongoDB shell
use signalist                        # Switch to database
db.user.find()                       # Find all users
db.watchlist.find()                  # Find all watchlist items
db.user.deleteOne({email: "..."})   # Delete user
```

### Git

```bash
git status                           # Check modified files
git add .                            # Stage all changes
git add <file>                       # Stage specific file
git commit -m "message"              # Commit changes
git push                             # Push to remote
git log --oneline                    # View commit history
```

### npm

```bash
npm install                          # Install dependencies
npm update                           # Update packages
npm audit                            # Check security vulnerabilities
npm audit fix                        # Auto-fix vulnerabilities
npm outdated                         # Check outdated packages
```

---

## External Resources

### Documentation

| Resource     | URL                                 | Purpose                 |
| ------------ | ----------------------------------- | ----------------------- |
| Next.js      | https://nextjs.org/docs             | Framework documentation |
| React        | https://react.dev                   | React library docs      |
| TypeScript   | https://www.typescriptlang.org/docs | Type system             |
| Tailwind CSS | https://tailwindcss.com/docs        | Styling framework       |
| Mongoose     | https://mongoosejs.com              | MongoDB ODM             |
| Better Auth  | https://www.better-auth.com         | Authentication library  |
| Radix UI     | https://www.radix-ui.com            | UI components           |
| Finnhub      | https://finnhub.io/docs/api         | Stock data API          |
| Inngest      | https://www.inngest.com/docs        | Job queue               |

### APIs

| Service       | URL                         | Purpose               |
| ------------- | --------------------------- | --------------------- |
| Finnhub       | https://finnhub.io          | Stock data, news      |
| Google Gemini | https://ai.google.dev       | AI content generation |
| TradingView   | https://www.tradingview.com | Chart widgets         |
| MongoDB       | https://www.mongodb.com     | Database              |
| Vercel        | https://vercel.com          | Hosting               |

### Tools

| Tool          | URL                                 | Used For         |
| ------------- | ----------------------------------- | ---------------- |
| VS Code       | https://code.visualstudio.com       | Code editor      |
| GitHub        | https://github.com                  | Version control  |
| MongoDB Atlas | https://www.mongodb.com/cloud/atlas | Database hosting |
| Gmail         | https://mail.google.com             | Email service    |
| Postman       | https://www.postman.com             | API testing      |

---

## Common Tasks

### Add a New Page

1. Create directory: `app/(root)/page-name/`
2. Create file: `page.tsx`
3. Add content with default export
4. Route automatically available

**Example:**

```typescript
// app/(root)/about/page.tsx
export default function AboutPage() {
  return <h1>About Us</h1>
}
// Access at: http://localhost:3000/about
```

### Add a New Component

1. Create file: `components/MyComponent.tsx`
2. Define component
3. Export default
4. Import where needed

**Example:**

```typescript
// components/MyComponent.tsx
export default function MyComponent({ title }: { title: string }) {
  return <div>{title}</div>
}

// Use in app/page.tsx
import MyComponent from "@/components/MyComponent"
export default function Home() {
  return <MyComponent title="Hello" />
}
```

### Create Server Action

1. Create file in: `lib/actions/`
2. Add `'use server'` at top
3. Define async function
4. Call database methods
5. Export function

**Example:**

```typescript
// lib/actions/sample.actions.ts
"use server";

import { connectToDatabase } from "@/database/mongoose";

export async function getSampleData() {
  const mongoose = await connectToDatabase();
  const db = mongoose.connection.db;
  // Query logic
  return data;
}
```

### Add Mongoose Model

1. Create schema file: `database/models/schema-name.model.ts`
2. Define interface and schema
3. Create and export model
4. Use in server actions

**Example:**

```typescript
// database/models/post.model.ts
import { Schema, model, models, type Document } from "mongoose";

export interface Post extends Document {
  title: string;
  content: string;
  createdAt: Date;
}

const PostSchema = new Schema<Post>({
  title: { type: String, required: true },
  content: { type: String, required: true },
  createdAt: { type: Date, default: Date.now },
});

export const PostModel = models?.Post || model<Post>("Post", PostSchema);
```

### Send Welcome Email

1. Add email data to sign-up process
2. Trigger Inngest event `app/user.created`
3. Inngest function catches event
4. Google Gemini generates content
5. Nodemailer sends email

**Example:**

```typescript
// In sign-up action
await inngest.send({
  name: "app/user.created",
  data: {
    email: user.email,
    name: user.name,
    country: data.country,
    investmentGoals: data.investmentGoals,
    // ... other data
  },
});
```

### Modify Finnhub Search

1. Edit `lib/actions/finnhub.actions.ts`
2. Update endpoint or parameters
3. Change caching duration if needed
4. Test with `npm run dev`

**Example:**

```typescript
// Change from profile2 to different endpoint
const url = `${FINNHUB_BASE_URL}/stock/symbols?exchange=US&token=${token}`;
const symbols = await fetchJSON<any>(url, 3600);
```

---

## Troubleshooting Quick Fix

### Issue: Page not found

**Check:** File structure, route path, export default

### Issue: API 401 Unauthorized

**Check:** API key in .env.local, key is valid

### Issue: Database error

**Check:** MongoDB URI, connection status, IP whitelisted

### Issue: Email not sending

**Check:** Gmail credentials, 2FA enabled, app password set

### Issue: TradingView chart blank

**Check:** Browser console, symbol format (uppercase), internet connection

### Issue: Build fails

```bash
npm run build
# Check terminal for specific error message
# Usually: missing dependency, TypeScript error, or API key not found
```

### Issue: Hot reload not working

```bash
# Restart dev server
# Stop: Ctrl+C
npm run dev
```

---

## Environment Variables Checklist

Before running app, verify these are set in `.env.local`:

### Required Variables

```
✓ MONGODB_URI              - Database connection
✓ BETTER_AUTH_SECRET       - Auth encryption
✓ BETTER_AUTH_URL          - Auth URL
✓ FINNHUB_API_KEY          - Stock data
✓ NEXT_PUBLIC_FINNHUB_API_KEY - Client-side stock data
✓ GEMINI_API_KEY           - AI generation
✓ NODEMAILER_EMAIL         - Email account
✓ NODEMAILER_PASSWORD      - Email app password
```

### Optional Variables

```
INNGEST_SIGNING_KEY        - Inngest signing (optional if not using webhooks)
INNGEST_EVENT_KEY          - Inngest events (optional)
NODE_ENV                   - Set to "development" locally
```

### Test Variables Setup

```bash
# Check all variables are set
node -e "
const required = [
  'MONGODB_URI',
  'BETTER_AUTH_SECRET',
  'FINNHUB_API_KEY',
  'GEMINI_API_KEY',
  'NODEMAILER_EMAIL'
];
const missing = required.filter(v => !process.env[v]);
console.log(missing.length ? '✗ Missing: ' + missing.join(', ') : '✓ All set');
"
```

---

## Development Workflow

### Daily Workflow

```
1. git pull                 # Get latest code
2. npm install              # Install any new dependencies
3. npm run dev              # Start development server
4. Make changes
5. Test locally
6. git add .
7. git commit -m "message"
8. git push
```

### Adding Feature

```
1. Create feature branch: git checkout -b feature/name
2. Make changes
3. Test thoroughly
4. Create pull request
5. Get code review
6. Merge to main
7. Deploy to production
```

### Database Changes

```
1. Update Mongoose schema
2. Test schema locally
3. Run migration on production (if needed)
4. Update types in global.d.ts
5. Update server actions
6. Test end-to-end
```

---

## Performance Tips

### Reduce Bundle Size

- Remove unused packages: `npm audit`
- Check bundle: `npm run build`
- Use dynamic imports for heavy components

### Speed Up Database

- Add appropriate indexes
- Use `.lean()` in Mongoose (read-only queries)
- Implement caching strategy

### Optimize API Calls

- Increase cache duration (within reason)
- Combine requests when possible
- Use pagination for large datasets

### Frontend Performance

- Lazy load components
- Optimize images
- Minimize re-renders
- Use Server Components (default in app/)

---

## Security Checklist

- [ ] No API keys in code (all in .env)
- [ ] No passwords in commits (check git history)
- [ ] HTTPS enabled (automatic on hosting)
- [ ] Session cookies HttpOnly
- [ ] Input validation on forms
- [ ] Error messages don't leak sensitive info
- [ ] Rate limiting on sensitive endpoints
- [ ] Database connections encrypted
- [ ] Regular security audits (`npm audit`)

---

## Deployment Checklist

- [ ] Build succeeds locally: `npm run build`
- [ ] No missing environment variables
- [ ] Database migrations run
- [ ] Tests pass (if using)
- [ ] Code reviewed
- [ ] Staging deployment tested
- [ ] Production configuration set
- [ ] Monitoring/logging configured
- [ ] Backup plan documented
- [ ] Team notified

---

## Code Style Guide

### File Naming

- Components: `PascalCase.tsx` (e.g., `SearchCommand.tsx`)
- Utilities: `camelCase.ts` (e.g., `useDebounce.ts`)
- Directories: `kebab-case` (e.g., `better-auth/`)

### Component Structure

```typescript
'use client'  // If client component

import dependencies
import relative imports

// Types (inline or from global.d.ts)
type Props = { ... }

// Component
export default function MyComponent(props: Props) {
  // Logic
  // Effects
  // Handlers

  return (
    // JSX
  )
}
```

### Server Action Structure

```typescript
"use server";

import { connectToDatabase } from "@/database/mongoose";

export async function myAction(params) {
  try {
    const mongoose = await connectToDatabase();
    // Query data
    return { success: true, data };
  } catch (error) {
    console.error("Action error:", error);
    return { success: false, error: error.message };
  }
}
```

---

## Useful Regex Patterns

### Email Validation

```regex
^\w+@\w+\.\w+$
```

### Stock Symbol

```regex
^[A-Z0-9]{1,5}$
```

### Password (min 8 chars, 1 upper, 1 lower, 1 number)

```regex
^(?=.*[a-z])(?=.*[A-Z])(?=.*\d).{8,}$
```

---

## Git Commit Message Convention

```
feat: Add new feature
fix: Fix bug
docs: Update documentation
style: Code style changes (formatting, etc.)
refactor: Code refactoring without feature changes
test: Add/update tests
chore: Dependency updates, build changes
```

**Example:**

```bash
git commit -m "feat: add daily news email scheduling"
git commit -m "fix: correct watchlist button loading state"
git commit -m "docs: update API integration guide"
```

---

## Port Usage

| Port  | Service             | URL                       |
| ----- | ------------------- | ------------------------- |
| 3000  | Next.js Dev Server  | http://localhost:3000     |
| 27017 | MongoDB (local)     | mongodb://localhost:27017 |
| 3001  | Alternative Next.js | http://localhost:3001     |

**Change port:**

```bash
npm run dev -- -p 3001
```

---

## Database Connection Strings

### MongoDB Atlas (Cloud)

```
mongodb+srv://username:password@cluster.mongodb.net/signalist?retryWrites=true&w=majority
```

### MongoDB Local

```
mongodb://localhost:27017/signalist
```

### MongoDB with Auth

```
mongodb://username:password@host:port/signalist?authSource=admin
```

---

## API Key Format Hints

| Service            | Key Looks Like  | Length    |
| ------------------ | --------------- | --------- |
| Finnhub            | `c1234567...`   | ~32 chars |
| Gemini             | `AIza...`       | ~39 chars |
| Inngest            | `signaling_...` | Long      |
| Better Auth Secret | Hex string      | ~32 chars |

---

## Testing Accounts

**For Email Testing:**

- Use your own Gmail
- Create Gmail app password
- Keep in safe location

**For Stock Testing:**

- Popular symbols: AAPL, GOOGL, MSFT, AMZN, TSLA
- All symbols case-insensitive (AAPL = aapl)

**For Database:**

- Test on development database only
- Use test accounts with "test" prefix
- Delete after testing

---

## Keyboard Shortcuts

| Shortcut       | Action                  |
| -------------- | ----------------------- |
| Ctrl+K / Cmd+K | Open stock search       |
| Ctrl+C         | Stop dev server         |
| Ctrl+Shift+P   | VS Code command palette |
| Ctrl+`         | Open VS Code terminal   |

---

## Common Errors Reference

| Error                     | Cause                | Solution                               |
| ------------------------- | -------------------- | -------------------------------------- |
| ENOENT: no such file      | Missing file         | Check file path, `npm install`         |
| EADDRINUSE                | Port in use          | Stop other servers, use different port |
| MongooseError: Connection | DB not running       | Start MongoDB, check URI               |
| 401 Unauthorized          | Invalid API key      | Check key validity, update .env        |
| CORS error                | Cross-origin blocked | Check origin config                    |
| Cannot find module        | Missing import       | Check import path, install package     |

---

**Remember:** Always check `.env.local` is created and populated before running the app!

---

**Last Updated:** February 2026
