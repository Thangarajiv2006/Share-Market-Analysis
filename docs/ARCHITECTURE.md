# Architecture & Database Design - Signalist

Comprehensive guide to Signalist's system architecture, database design, and data flow.

## Table of Contents

1. [System Architecture](#system-architecture)
2. [Data Flow](#data-flow)
3. [Database Design](#database-design)
4. [Authentication Flow](#authentication-flow)
5. [API Architecture](#api-architecture)
6. [Caching Strategy](#caching-strategy)
7. [Error Handling](#error-handling)
8. [Security Architecture](#security-architecture)

---

## System Architecture

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     CLIENT LAYER (Browser)                   │
│  React Components + Next.js Pages (React 19.1)              │
│  - Sign In/Sign Up Pages                                    │
│  - Dashboard (Market Overview)                              │
│  - Stock Details Page                                       │
│  - TradingView Widgets                                      │
└─────────────────────────────────────────────────────────────┘
                              ↓ HTTP/HTTPS
┌─────────────────────────────────────────────────────────────┐
│                  NEXT.JS APPLICATION LAYER                   │
│  - App Router (File-based routing)                          │
│  - Server Components & Server Actions                       │
│  - Middleware (Auth validation)                             │
│  - API Routes (/api/inngest)                                │
└─────────────────────────────────────────────────────────────┘
         ↓                    ↓                    ↓
    ┌────────────┐      ┌───────────┐       ┌──────────────┐
    │  DATABASE  │      │BACKGROUND │       │  EXTERNAL    │
    │            │      │JOBS        │       │  SERVICES    │
    │  MongoDB   │      │            │       │              │
    │            │      │  Inngest   │       │  Finnhub API │
    │  Collections:      │  - Sign-up │       │  Google      │
    │  - user    │      │  - Daily   │       │  Gemini AI   │
    │  - watchlist       │  - Email   │       │  TradingView │
    │  - sessions│      └───────────┘       │  Gmail SMTP  │
    │  - accounts│                          └──────────────┘
    └────────────┘
```

### Component Layers

#### 1. Frontend Layer

- **Framework:** React 19 + Next.js 15
- **UI Components:** Radix UI + Tailwind CSS
- **State Management:** React Hook Form for forms
- **Communication:** JavaScript Fetch API
- **Data Validation:** Client-side checks before submission

#### 2. Application Layer

- **Framework:** Next.js App Router
- **Architecture:** Server Components by default, Client Components as needed
- **Processing:** Server Actions for data mutations
- **Authentication:** Better Auth with session cookies
- **Middleware:** Route protection and session validation

#### 3. Backend Services

- **Database:** MongoDB with Mongoose ODM
- **Job Queue:** Inngest for async tasks
- **Email:** Nodemailer with Gmail SMTP
- **External APIs:** Finnhub, Google Gemini, TradingView

#### 4. Infrastructure

- **Hosting:** Vercel or self-hosted
- **CDN:** Vercel Edge Network or CloudFront
- **Database Hosting:** MongoDB Atlas or self-hosted
- **Monitoring:** Vercel Analytics or Sentry

---

## Data Flow

### Sign-Up Flow

```
┌─────────────────────────────────────────────────────┐
│ User fills registration form on /sign-up page       │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ onSubmit() calls signUpWithEmail() server action    │
│ - Validates input (password length, email format)   │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Better Auth API creates user in MongoDB             │
│ - Hashes password                                   │
│ - Creates user document                             │
│ - Issues session cookie                             │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Server action updates user with profile data        │
│ - country, investmentGoals, riskTolerance, etc.    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Inngest event triggered: 'app/user.created'        │
│ - Includes user profile data                        │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ User redirected to dashboard (/)                    │
│ - Authentication middleware passes                  │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Background: Inngest processes 'user.created' event │
│ 1. Build personalization prompt                     │
│ 2. Call Google Gemini for intro text               │
│ 3. Send welcome email via Nodemailer               │
│ 4. Log completion                                   │
└─────────────────────────────────────────────────────┘
```

### Stock Search Flow

```
┌─────────────────────────────────────────────────────┐
│ User presses Ctrl+K on dashboard                    │
│ SearchCommand component opens                       │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ User types search term (debounced 300ms)            │
│ setSearchTerm() updates local state                 │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ useDebounce hook delays API call 300ms              │
│ Prevents too many requests while typing             │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ handleSearch() calls searchStocks(query)             │
│ - Server action executes on server                  │
│ - setLoading(true) shows spinner                    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ searchStocks() hits Finnhub API                      │
│ - GET /stock/symbol?q=query                         │
│ - 1-hour cache on responses                         │
│ - Max 60 calls/minute (free tier)                   │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Response mapped to StockWithWatchlistStatus          │
│ - Adds isInWatchlist flag from database check       │
│ - Returns [{symbol, name, exchange, type, ...}]    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Results rendered in SearchCommand component         │
│ - Shows up to 10 results                            │
│ - User clicks on stock                              │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Link navigates to /stocks/[symbol]                  │
│ - Stock details page loads                          │
│ - TradingView widgets render                        │
└─────────────────────────────────────────────────────┘
```

### Watchlist Management Flow

```
┌─────────────────────────────────────────────────────┐
│ User on stock details page (/stocks/AAPL)          │
│ WatchlistButton component displayed                 │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ User clicks "Add to Watchlist" button               │
│ - onClick handler calls addToWatchlist()            │
│ - setLoading(true) shows spinner                    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Server action executes: addToWatchlist()            │
│ - Gets session user ID                              │
│ - Gets stock symbol from params                     │
│ - Creates Watchlist document:                       │
│   { userId, symbol, company, addedAt }             │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ MongoDB Watchlist collection updated                │
│ - Unique index on (userId, symbol) prevents dups   │
│ - addedAt timestamp set                             │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Success response returned to client                 │
│ - toast.success() shows confirmation                │
│ - Button text changes to "Remove"                   │
│ - isLoading set to false                            │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ On next search, stock shows isInWatchlist: true     │
│ - Indicates already in watchlist                    │
└─────────────────────────────────────────────────────┘
```

### Daily News Email Flow

```
┌─────────────────────────────────────────────────────┐
│ Scheduled time: Daily at 12 PM UTC                  │
│ Inngest cron job triggers automatically             │
│ OR manual trigger via event                         │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ sendDailyNewsSummary() job starts                   │
│ - Gets all users from MongoDB                       │
│ - Filters for users with email                      │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ For each user:                                      │
│ 1. Get watchlist symbols from database              │
│ 2. Call getNews(symbols) → Finnhub API              │
│ 3. Get up to 6 articles                             │
│ 4. Fallback: Call getNews() for general news        │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ AI Processing Step (Inngest)                        │
│ - Generate prompt with article summaries            │
│ - Call Google Gemini API                            │
│ - Synthesize summary (100-150 words)                │
│ - Format as HTML                                    │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Email composition & sending                         │
│ - Use NEWS_SUMMARY_EMAIL_TEMPLATE                   │
│ - Insert synthesized content                        │
│ - Send via Nodemailer (Gmail SMTP)                  │
│ - Log success/failure                               │
└─────────────────────────────────────────────────────┘
                        ↓
┌─────────────────────────────────────────────────────┐
│ Job completion                                      │
│ - Log results: X emails sent, Y failed              │
│ - Inngest tracks execution metrics                  │
└─────────────────────────────────────────────────────┘
```

---

## Database Design

### Schema Overview

```
db.user
├── _id: ObjectId (MongoDB auto-generated)
├── id: string (Better Auth user ID)
├── email: string (unique index)
├── emailVerified: boolean
├── name: string
├── image: string | null
├── password: string (hashed)
├── createdAt: Date
├── updatedAt: Date
├── country: string (custom field)
├── investmentGoals: string (custom field)
├── riskTolerance: string (custom field)
└── preferredIndustry: string (custom field)

db.watchlist
├── _id: ObjectId
├── userId: string (foreign key to user.id)
├── symbol: string (stock symbol, e.g. "AAPL")
├── company: string (company name)
├── addedAt: Date
├── createdAt: Date (auto-added by Mongoose)
└── updatedAt: Date (auto-added by Mongoose)
   Indexes:
   - { userId: 1, symbol: 1 } - Unique per user
   - { userId: 1 } - Query by user

db.sessions (Better Auth managed)
├── token: string (session token, unique)
├── expiresAt: Date
├── userId: string (foreign key to user.id)
├── ipAddress: string | null
├── userAgent: string | null
└── createdAt: Date

db.accounts (Better Auth managed - OAuth)
├── userId: string
├── provider: string
├── providerAccountId: string
├── accessToken: string | null
├── refreshToken: string | null
└── expiresAt: Date | null
```

### Index Strategy

**Current Indexes:**

```javascript
// Watchlist collection
db.watchlist.createIndex({ userId: 1, symbol: 1 }, { unique: true });
db.watchlist.createIndex({ userId: 1 });

// User collection (Better Auth)
db.user.createIndex({ email: 1 }, { unique: true });

// Sessions (Better Auth)
db.sessions.createIndex({ token: 1 }, { unique: true });
db.sessions.createIndex({ userId: 1 });
db.sessions.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });
```

**Recommended Additional Indexes (for scaling):**

```javascript
// For faster news queries
db.watchlist.createIndex({ symbol: 1 });

// For analytics
db.user.createIndex({ createdAt: 1 });

// TTL index for sessions
db.sessions.createIndex({ expiresAt: 1 }, { expireAfterSeconds: 0 });
```

### Relationships

```
user (1) ──── (N) watchlist
      ↑
      │ stores
      │
   session
```

**Data Integrity:**

- No foreign key constraints in MongoDB
- Application-level cascade delete
- If user deleted, manually delete watchlist items

---

## Authentication Flow

### Session-Based Authentication

```
┌────────────────────────────────────────────────┐
│ User Signs Up                                   │
│ POST /sign-up with email & password             │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Better Auth validates & creates user            │
│ - Hashes password with bcrypt                  │
│ - Stores in user collection                    │
│ - Generates session token                      │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Session cookie created                          │
│ - Name: better-auth.session_token              │
│ - HttpOnly: true (can't be accessed by JS)     │
│ - Secure: true (HTTPS only)                    │
│ - SameSite: Lax (CSRF protection)              │
│ - Expires: 30 days (configurable)              │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Session store in MongoDB                        │
│ db.sessions {                                   │
│   token: "...",                                │
│   userId: "user_xxx",                          │
│   expiresAt: Date,                             │
│   ipAddress: "...",                            │
│   userAgent: "..."                             │
│ }                                              │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Browser stores session cookie                   │
│ Cookie sent with every request                 │
│ (Automatically by browser)                      │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Middleware validates session on each request    │
│ - getSessionCookie() from Better Auth          │
│ - Checks if token exists in db                 │
│ - Checks if not expired                        │
│ - Sets user context                            │
└────────────────────────────────────────────────┘
                    ↓
┌────────────────────────────────────────────────┐
│ Request allowed to proceed                      │
│ OR redirected if no session                     │
└────────────────────────────────────────────────┘
```

### Session Validation

```typescript
// In middleware.ts
export async function middleware(request: NextRequest) {
  // Get session cookie value
  const sessionCookie = getSessionCookie(request);

  // No session = redirect to home
  if (!sessionCookie) {
    return NextResponse.redirect(new URL("/", request.url));
  }

  // Session valid = allow request
  return NextResponse.next();
}

export const config = {
  // Apply to all routes except auth pages and API
  matcher: [
    "/((?!api|_next/static|_next/image|favicon.ico|sign-in|sign-up|assets).*)",
  ],
};
```

### Protected vs Public Routes

**Public Routes:**

- `/sign-in` - Sign in page
- `/sign-up` - Sign up page
- `/api/inngest` - Webhook endpoint
- `/api/auth/*` - Better Auth endpoints

**Protected Routes:**

- `/` (Dashboard) - Requires session
- `/stocks/*` - Requires session
- All app router pages in `(root)` group

---

## API Architecture

### Server Actions Architecture

**Structure:**

```
app/
  [page-components].tsx
    ↓
  uses server action
    ↓
lib/actions/
  [feature].actions.ts
    ↓
  'use server'   // Directive for server-only code
  async function
    ↓
  connectToDatabase()
  ↓
  Query/Mutate MongoDB
  ↓
  Return typed response
```

### Server Actions Used

#### `signUpWithEmail(data: SignUpFormData)`

**Location:** `lib/actions/auth.actions.ts`
**Trigger:** Sign-up form submission
**Process:**

1. Validate input
2. Call Better Auth signup
3. Extract user ID
4. Update user with profile data
5. Trigger Inngest event
6. Return success

**Returns:** `{ success: boolean; error?: string }`

#### `searchStocks(query?: string)`

**Location:** `lib/actions/finnhub.actions.ts`
**Trigger:** Stock search input (debounced)
**Process:**

1. Prepare Finnhub API URL
2. Fetch stock symbols/profiles
3. Map to StockWithWatchlistStatus
4. Check watchlist status for each
5. Return up to 10 results

**Returns:** `StockWithWatchlistStatus[]`

#### `getWatchlistSymbolsByEmail(email: string)`

**Location:** `lib/actions/watchlist.actions.ts`
**Trigger:** Daily news job
**Process:**

1. Find user by email
2. Query watchlist items
3. Extract symbols
4. Return array

**Returns:** `string[]`

#### `getNews(symbols?: string[])`

**Location:** `lib/actions/finnhub.actions.ts`
**Trigger:** Search (on page) or background job (daily)
**Process:**

1. Validate symbols
2. Fetch company news per symbol (Finnhub API)
3. If no symbols, fallback to general news
4. Format articles
5. Return up to 6 articles

**Returns:** `MarketNewsArticle[]`

---

### External API Integration Pattern

```typescript
export async function fetchJSON<T>(
  url: string,
  revalidateSeconds?: number,
): Promise<T> {
  // Caching strategy
  const options: RequestInit & { next?: { revalidate?: number } } =
    revalidateSeconds
      ? {
          cache: "force-cache",
          next: { revalidate: revalidateSeconds },
        }
      : { cache: "no-store" };

  // Make request
  const res = await fetch(url, options);

  // Error handling
  if (!res.ok) {
    const text = await res.text();
    throw new Error(`Fetch failed ${res.status}: ${text}`);
  }

  // Parse and return
  return (await res.json()) as T;
}
```

**Usage:**

```typescript
// With caching (1 hour)
const profile = await fetchJSON<CompanyProfile>(url, 3600);

// Without caching (always fresh)
const news = await fetchJSON<NewsArticle[]>(url);
```

---

## Caching Strategy

### Data Caching Layers

```
┌──────────────────────────────────┐
│ Browser Cache                    │  (HTTP Cache-Control headers)
└──────────────────────────────────┘
                ↓
┌──────────────────────────────────┐
│ Next.js Cache                    │  (React Cache)
│ - Server side                    │
│ - Per-request deduplication      │
└──────────────────────────────────┘
                ↓
┌──────────────────────────────────┐
│ Next.js Data Cache               │  (ISR / Revalidation)
│ - Cache next: { revalidate: X }  │
│ - Revalidate after time period   │
└──────────────────────────────────┘
                ↓
┌──────────────────────────────────┐
│ Origin (API)                     │  (Finnhub, etc.)
└──────────────────────────────────┘
```

### Caching Timeategy by Endpoint

**Stock Profiles (1 hour):**

```typescript
const profile = await fetchJSON(
  `${FINNHUB_BASE_URL}/stock/profile2?symbol=${symbol}...`,
  3600, // 1 hour
);
```

_Rationale:_ Company info doesn't change frequently

**Company News (5 minutes):**

```typescript
const articles = await fetchJSON(
  `${FINNHUB_BASE_URL}/company-news?symbol=${symbol}...`,
  300, // 5 minutes
);
```

_Rationale:_ News updates frequently

**General Market News (5 minutes):**

```typescript
const general = await fetchJSON(
  `${FINNHUB_BASE_URL}/news?category=general...`,
  300, // 5 minutes
);
```

_Rationale:_ Market news is time-sensitive

**Popular Stocks (1 hour):**

```typescript
const profiles = await Promise.all(symbols.map((sym) => fetchJSON(url, 3600)));
```

_Rationale:_ Dashboard loads take initial hit, then cached

---

## Error Handling

### Strategy Layers

```
┌──────────────────────────┐
│ User Input Validation    │  (Client & Server)
│ - Email format           │
│ - Password length        │
│ - Required fields        │
└──────────────────────────┘
              ↓
┌──────────────────────────┐
│ API Error Handling       │  (Server Actions)
│ - Network errors         │
│ - Rate limit errors      │
│ - Invalid responses      │
└──────────────────────────┘
              ↓
┌──────────────────────────┐
│ Database Error Handling  │  (Mongoose)
│ - Connection errors      │
│ - Query errors           │
│ - Validation errors      │
└──────────────────────────┘
              ↓
┌──────────────────────────┐
│ User Feedback            │  (Toast / UI)
│ - Success messages       │
│ - Error messages         │
│ - Loading states         │
└──────────────────────────┘
```

### Error Handling Examples

**Search Error:**

```typescript
try {
  const results = await searchStocks(query);
  setStocks(results);
} catch (err) {
  console.error("Search error:", err);
  setStocks([]); // Empty results
  toast.error("Search failed");
}
```

**Sign-up Error:**

```typescript
try {
  const result = await signUpWithEmail(data);
  if (result.success) navigate("/");
} catch (err) {
  toast.error("Sign up failed", {
    description: err instanceof Error ? err.message : "Unknown error",
  });
}
```

**Email Error (Non-blocking):**

```typescript
try {
  await sendWelcomeEmail(data);
} catch (err) {
  console.error("Email error:", err);
  // Don't block signup completion
  // User can sign in even if email fails
}
```

---

## Security Architecture

### 1. Authentication Security

**Password Storage:**

- ✅ Hashed with bcrypt (Better Auth)
- ✅ Salt rounds: 10+ (default)
- ✅ Never stored in plain text

**Session Security:**

- ✅ HttpOnly cookies (can't be accessed by JS)
- ✅ Secure flag (HTTPS only)
- ✅ SameSite=Lax (CSRF protection)
- ✅ Expiration: 30 days

### 2. API Security

**Input Validation:**

```typescript
const { email, password } = data;

// Email validation
if (!email?.match(/^\w+@\w+\.\w+$/)) {
  throw new Error("Invalid email format");
}

// Password validation
if ((password?.length ?? 0) < 8) {
  throw new Error("Password too short");
}
```

**Rate Limiting (Recommended):**

```typescript
// Add to API routes
import rateLimit from "express-rate-limit";

const limiter = rateLimit({
  windowMs: 15 * 60 * 1000, // 15 minutes
  max: 100, // limit each IP to 100 requests per windowMs
});

app.use("/api/", limiter);
```

### 3. Database Security

**Connection:**

- ✅ SSL/TLS encryption (MongoDB Atlas)
- ✅ IP whitelist (MongoDB Atlas)
- ✅ Credentials in environment variables

**Queries:**

- ✅ Mongoose parameterized queries (prevent injection)
- ✅ Type validation via TypeScript

**Indexes:**

- ✅ Unique indexes prevent duplicates
- ✅ Partial indexes for optimization

### 4. API Key Security

**Storage:**

- ✅ Environment variables only
- ✅ Never in client code (except NEXT*PUBLIC*\* for public APIs)
- ✅ Rotate keys regularly

**Keys:**

- ✅ Finnhub: Server-side in .env
- ✅ Gemini: Server-side in .env
- ✅ Nodemailer: Gmail app password (never account password)
- ✅ Better Auth secret: .env (never commit)
- ✅ Inngest: .env

### 5. Frontend Security

**XSS Prevention:**

- ✅ React escapes text by default
- ✅ Sanitize HTML if needed (email templates)
- ✅ Content Security Policy headers (set in Vercel)

**CSRF Protection:**

- ✅ SameSite cookies prevent auto-submit
- ✅ CSRF tokens in forms (Better Auth provides)

**CORS:**

- ✅ Same-origin by default (Next.js)
- ✅ Cross-origin only when needed

### 6. Infrastructure Security

**HTTPS:**

- ✅ Automatic on Vercel/hosting platforms
- ✅ SSL certificates auto-renewed

**Environment:**

- ✅ Production vs staging separated
- ✅ Database separate per environment
- ✅ IP-based access controls

---

## Performance Optimization

### Server-Side Caching

- HTTP caching with `next: { revalidate }`
- Database query results cached
- Popular data pre-fetched

### Client-Side Optimization

- Debounced search (300ms)
- Lazy loading components
- Image optimization (Next.js Image)
- Code splitting

### Build Optimization

- Turbopack for fast builds
- Tree shaking removes unused code
- Minification of JS/CSS
- Docker image optimization (if containerized)

---

**Last Updated:** February 2026
