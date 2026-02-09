# Signalist - Stock Market Platform Documentation

## Table of Contents

1. [Project Overview](#project-overview)
2. [Features](#features)
3. [Tech Stack](#tech-stack)
4. [Project Architecture](#project-architecture)
5. [Installation & Setup](#installation--setup)
6. [Environment Variables](#environment-variables)
7. [Project Structure](#project-structure)
8. [Core Features Explained](#core-features-explained)
9. [API Integrations](#api-integrations)
10. [Database Schema](#database-schema)
11. [Authentication System](#authentication-system)
12. [Email Service](#email-service)
13. [Scheduled Jobs (Inngest)](#scheduled-jobs-inngest)
14. [Key Components](#key-components)
15. [Development Guide](#development-guide)
16. [Deployment](#deployment)

---

## Project Overview

**Signalist** is a modern web application that helps users track real-time stock prices, receive personalized alerts, and explore detailed company insights. The platform provides an intuitive interface powered by TradingView widgets and integrates with the Finnhub API to deliver comprehensive financial data.

### Key Highlights

- Real-time stock market data and analysis
- Personalized user profiles with investment preferences
- Watchlist management for tracking favorite stocks
- Daily news summaries based on user's watchlist
- AI-generated personalized welcome emails using Google Gemini
- Beautiful dark-themed UI with responsive design

---

## Features

### User Features

- **Authentication**: Email and password-based authentication with Better Auth
- **Personalized Sign-Up**: Users provide investment goals, risk tolerance, and preferred industries
- **Stock Search**: Search and browse stocks from Finnhub's comprehensive database
- **Watchlist Management**: Add/remove stocks to personal watchlist
- **Stock Details**: View comprehensive stock data with multiple TradingView widgets:
  - Symbol Information
  - Candlestick Charts
  - Technical Analysis
  - Company Profile
  - Financial Data
  - Baseline Charts
- **Market Overview**: Dashboard with:
  - Market Overview Widget
  - Stock Heatmap
  - Market News Timeline
  - Market Quotes
- **News Integration**: Personalized daily news summaries based on watchlist

### Admin Features

- User management through database
- Email service monitoring

### Automated Features

- **Welcome Email**: AI-generated personalized welcome email on sign-up
- **Daily News Summary**: Scheduled email with market news relevant to user's watchlist

---

## Tech Stack

### Frontend

- **Framework**: Next.js 15.5.2 (with Turbopack)
- **UI Components**: React 19.1.0 with Radix UI
- **Styling**: Tailwind CSS 4
- **Form Handling**: React Hook Form 7.62.0
- **UI Library**: Sonner (Toast Notifications), Lucide React (Icons)
- **Country Selection**: react-select-country-list
- **Command Palette**: cmdk
- **Theme Management**: next-themes

### Backend

- **Runtime**: Node.js with Next.js API Routes
- **Database**: MongoDB with Mongoose ODM
- **Authentication**: Better Auth 1.3.7
- **Email Service**: Nodemailer 7.0.6
- **Job Queue**: Inngest 3.40.1 (with Google Gemini AI)
- **API Calls**: Built-in Fetch API with caching

### Development Tools

- **Language**: TypeScript 5
- **Linting**: ESLint 9
- **Package Manager**: npm
- **Build Tool**: Turbopack (Next.js default)

### External APIs

- **Finnhub**: Stock data, company profiles, news
- **TradingView**: Chart widgets and financial visualizations
- **Google Gemini**: AI-powered email generation
- **Gmail/Nodemailer**: Email delivery

---

## Project Architecture

```
Frontend (Next.js App Router)
├── Pages (App Directory)
│   ├── Auth Pages (Sign In/Sign Up)
│   ├── Root Pages (Dashboard)
│   └── Stock Details Pages
├── Components
│   ├── UI Components (Radix UI based)
│   ├── Form Components
│   └── Feature Components (Header, SearchCommand, etc.)
└── Hooks (useDebounce, useTradingViewWidget)

Backend Services
├── Database Layer (Mongoose)
├── Authentication (Better Auth)
├── API Actions (Server Actions)
├── Background Jobs (Inngest)
└── Email Service (Nodemailer)

External Services
├── Finnhub API (Stock Data)
├── TradingView (Charts)
├── Google Gemini (AI)
└── Gmail (Email)
```

---

## Installation & Setup

### Prerequisites

- Node.js 18.x or higher
- npm or yarn package manager
- MongoDB instance (local or cloud)
- API keys for:
  - Finnhub API
  - Google Gemini API
  - Gmail (for Nodemailer)
  - Inngest (optional, for advanced job scheduling)

### Step 1: Clone Repository

```bash
git clone <repository-url>
cd "Share Market"
```

### Step 2: Install Dependencies

```bash
npm install
```

### Step 3: Set Up Environment Variables

Create a `.env.local` file in the root directory with required keys (see [Environment Variables](#environment-variables) section)

### Step 4: Connect to MongoDB

Ensure your MongoDB instance is running and accessible via the connection string in `.env.local`

### Step 5: Test Database Connection

```bash
npm run test:db
```

### Step 6: Run Development Server

```bash
npm run dev
```

The application will be available at `http://localhost:3000`

### Step 7: Build for Production

```bash
npm run build
npm start
```

---

## Environment Variables

Create a `.env.local` file in the root directory with the following variables:

```env
# Database
MONGODB_URI=mongodb+srv://<username>:<password>@<cluster>.mongodb.net/<database>?retryWrites=true&w=majority

# Authentication (Better Auth)
BETTER_AUTH_SECRET=<32-character-random-string>
BETTER_AUTH_URL=http://localhost:3000

# Finnhub API
FINNHUB_API_KEY=<your-finnhub-api-key>
NEXT_PUBLIC_FINNHUB_API_KEY=<your-finnhub-api-key>

# Google Gemini AI
GEMINI_API_KEY=<your-gemini-api-key>

# Email Service (Nodemailer with Gmail)
NODEMAILER_EMAIL=<your-gmail-email>
NODEMAILER_PASSWORD=<your-gmail-app-password>

# Inngest (Job Queue)
INNGEST_SIGNING_KEY=<your-inngest-signing-key>
INNGEST_EVENT_KEY=<your-inngest-event-key>

# Application
NODE_ENV=development
```

### Getting API Keys

#### Finnhub API

1. Visit https://finnhub.io
2. Sign up for a free account
3. Copy your API key from the dashboard

#### Google Gemini API

1. Visit https://ai.google.dev
2. Create a project and enable Gemini API
3. Generate an API key

#### Gmail App Password

1. Enable 2-Factor Authentication on Gmail
2. Go to https://myaccount.google.com/apppasswords
3. Select Mail and Windows Computer
4. Generate and copy the app password

#### Better Auth Secret

```bash
# Generate a secure random string
openssl rand -hex 16
```

---

## Project Structure

```
share-market/
├── app/                                  # Next.js App Router
│   ├── globals.css                       # Global styles
│   ├── layout.tsx                        # Root layout
│   ├── (auth)/                           # Auth route group
│   │   ├── layout.tsx
│   │   ├── sign-in/page.tsx
│   │   └── sign-up/page.tsx
│   ├── (root)/                           # Protected route group
│   │   ├── layout.tsx
│   │   ├── page.tsx                      # Dashboard
│   │   └── stocks/[symbol]/page.tsx      # Stock details
│   └── api/inngest/route.ts              # Inngest event handler
│
├── components/                            # React components
│   ├── Header.tsx                        # Main header
│   ├── NavItems.tsx                      # Navigation
│   ├── SearchCommand.tsx                 # Stock search
│   ├── UserDropdown.tsx                  # User menu
│   ├── WatchlistButton.tsx               # Add to watchlist
│   ├── TradingViewWidget.tsx             # Chart renderer
│   ├── forms/                            # Form components
│   │   ├── InputField.tsx
│   │   ├── SelectField.tsx
│   │   ├── CountrySelectField.tsx
│   │   └── FooterLink.tsx
│   └── ui/                               # Radix UI components
│       ├── button.tsx
│       ├── input.tsx
│       ├── dialog.tsx
│       ├── dropdown-menu.tsx
│       ├── popover.tsx
│       ├── select.tsx
│       ├── command.tsx
│       ├── avatar.tsx
│       ├── label.tsx
│       └── sonner.tsx
│
├── database/                              # Database layer
│   ├── mongoose.ts                       # MongoDB connection
│   └── models/watchlist.model.ts         # Mongoose schema
│
├── hooks/                                 # Custom React hooks
│   ├── useDebounce.ts
│   └── useTradingViewWidget.tsx
│
├── lib/                                   # Utilities & config
│   ├── constants.ts                      # App constants & TradingView configs
│   ├── utils.ts                          # Utility functions
│   ├── actions/                          # Server actions
│   │   ├── auth.actions.ts               # Auth logic
│   │   ├── user.actions.ts               # User data
│   │   ├── watchlist.actions.ts          # Watchlist ops
│   │   └── finnhub.actions.ts            # Stock data
│   ├── better-auth/auth.ts               # Auth setup
│   ├── inngest/                          # Job queue
│   │   ├── client.ts                     # Inngest client
│   │   ├── functions.ts                  # Job definitions
│   │   └── prompts.ts                    # AI prompts
│   └── nodemailer/                       # Email service
│       ├── index.ts
│       └── templates.ts
│
├── middleware/                            # Next.js middleware
│   └── index.ts                          # Session validation
│
├── public/                                # Static assets
│   └── assets/
│       ├── icons/
│       └── images/
│
├── types/                                 # TypeScript definitions
│   └── global.d.ts                       # Global types
│
├── scripts/                               # Utility scripts
│   ├── test-db.mjs                       # Test database
│   └── test-db.ts
│
├── .env.local                            # Environment variables (not in git)
├── next.config.ts                        # Next.js config
├── tsconfig.json                         # TypeScript config
├── package.json                          # Dependencies
├── tailwind.config.js                    # Tailwind config
├── postcss.config.mjs                    # PostCSS config
├── eslint.config.mjs                     # ESLint config
└── README.md                             # Project README
```

---

## Core Features Explained

### 1. Authentication System

**Flow:**

1. User signs up with email, password, and investment profile
2. Better Auth stores user data in MongoDB
3. Session cookie is set and validated via middleware
4. Authenticated users can access protected routes

**Components:**

- Sign-in page: `/app/(auth)/sign-in/page.tsx`
- Sign-up page: `/app/(auth)/sign-up/page.tsx`
- Auth setup: `/lib/better-auth/auth.ts`
- Middleware: `/middleware/index.ts`

### 2. Stock Search

**Flow:**

1. User opens search dialog (Ctrl/Cmd + K)
2. SearchCommand component calls `searchStocks()` server action
3. Finnhub API is queried with search term
4. Results displayed with debounced input (300ms)
5. User clicks stock to navigate to details page

**Features:**

- Real-time search from Finnhub
- Popular stocks shown by default
- Debounced API calls for performance
- Command palette UI with keyboard shortcuts

### 3. Watchlist Management

**Database Model:**

```typescript
WatchlistItem {
    userId: string;      // From user session
    symbol: string;      // Stock symbol (e.g., "AAPL")
    company: string;     // Company name
    addedAt: Date;       // Timestamp
}
```

**Operations:**

- Add stock: `WatchlistButton` component → database insert
- Remove stock: Same button → database delete
- List stocks: `useWatchlist()` hook → Watchlist.find()
- Fetch by email: `getWatchlistSymbolsByEmail()` → used for news

### 4. Personalized News

**Flow:**

1. Daily scheduled job triggers at 12 PM UTC
2. All users fetched from database
3. For each user:
   - Get their watchlist symbols
   - Fetch news for those stocks from Finnhub
   - Generate AI summary using Google Gemini
   - Send email with formatted content
4. Fallback to general news if no watchlist

**Implementation:**

- Scheduled via Inngest cron: `0 12 * * *`
- Uses `getNews()` with symbol filtering
- Inngest AI step for content generation

### 5. Stock Details Page

**Components:**

- Symbol Info (price, trading volume)
- Candlestick chart (OHLC data)
- Baseline chart (price trends)
- Technical Analysis indicators
- Company profile information
- Financial statements
- Watchlist button for quick actions

All charts are embedded TradingView widgets configured in `constants.ts`

---

## API Integrations

### Finnhub API

**Endpoints Used:**

1. **Stock Search**
   - Path: `/stock/symbol`
   - Used for searching stocks by symbol or company name
   - Returns: symbol, description, exchange type

2. **Company News**
   - Path: `/company-news`
   - Used for symbol-specific news articles
   - Returns: headline, summary, URL, sentiment

3. **General News**
   - Path: `/news?category=general`
   - Used as fallback for news
   - Returns: market news across all sectors

4. **Company Profile**
   - Path: `/stock/profile2`
   - Used for company information
   - Returns: name, ticker, exchange, logo

**Rate Limiting:**

- Free tier: 60 requests/minute
- Caching implemented in `fetchJSON()` with revalidation

**Error Handling:**

- Graceful degradation on API failures
- Fallback to general news if symbol news unavailable
- Error logging for debugging

### TradingView Widgets

**Widgets Used:**

1. **Market Overview** - Top stocks by sector
2. **Stock Heatmap** - Market cap visualization
3. **Symbol Info** - Real-time price and trading data
4. **Advanced Chart** - Candlestick and baseline charts
5. **Technical Analysis** - Indicators and analysis
6. **Company Profile** - Corporate information
7. **Financials** - Balance sheet and earnings
8. **Timeline** - News feed
9. **Market Quotes** - Top traded stocks

**Configuration:**

- Defined in `/lib/constants.ts`
- Dynamic symbol injection
- Dark theme applied
- Custom colors and styling

### Google Gemini API

**Use Case:**

- AI-powered email content generation
- Personalized welcome emails based on user profile
- News summary synthesis

**Implementation:**

```typescript
step.ai.infer('generate-welcome-intro', {
    model: step.ai.models.gemini({ model: 'gemini-2.5-flash-lite' }),
    body: { contents: [...] }
})
```

---

## Database Schema

### MongoDB Collections

#### 1. `user` (Created by Better Auth)

```typescript
{
    _id: ObjectId,
    id: string,              // Better Auth user ID
    name: string,
    email: string,
    emailVerified: boolean,
    image: string | null,
    createdAt: Date,
    updatedAt: Date,
    // Custom fields from sign-up
    country: string,
    investmentGoals: string,
    riskTolerance: string,
    preferredIndustry: string
}
```

#### 2. `watchlist`

```typescript
{
    _id: ObjectId,
    userId: string,          // References user.id
    symbol: string,          // Stock symbol (indexed, uppercase)
    company: string,         // Company name
    addedAt: Date,
    createdAt: Date,
    updatedAt: Date
}
```

**Indexes:**

- `{ userId: 1, symbol: 1 }` - Unique per user
- `{ userId: 1 }` - Query by user
- `{ symbol: 1 }` - Query by symbol

#### 3. `sessions` (Created by Better Auth)

```typescript
{
    _id: ObjectId,
    token: string,
    expiresAt: Date,
    ipAddress: string | null,
    userAgent: string | null,
    userId: string
}
```

#### 4. `accounts` (Created by Better Auth)

Storage for OAuth and account linking

---

## Authentication System

### Better Auth Configuration

**Setup:**

```typescript
betterAuth({
  database: mongodbAdapter(db),
  secret: process.env.BETTER_AUTH_SECRET,
  baseURL: process.env.BETTER_AUTH_URL,
  emailAndPassword: {
    enabled: true,
    disableSignUp: false,
    requireEmailVerification: false,
    minPasswordLength: 8,
    maxPasswordLength: 128,
    autoSignIn: true,
  },
  plugins: [nextCookies()],
});
```

### Session Flow

1. **Sign Up:**
   - User submits form data
   - `signUpWithEmail()` server action called
   - Better Auth validates and creates user
   - Session cookie set automatically
   - Welcome email triggered via Inngest event

2. **Sign In:**
   - User enters credentials
   - `signInWithEmail()` validates
   - Session cookie issued
   - User redirected to dashboard

3. **Request Validation:**
   - Middleware checks for session cookie
   - `getSessionCookie()` from Better Auth
   - Unauthenticated users redirected to home

4. **Sign Out:**
   - Session cookie deleted
   - User logged out and redirected

### Middleware Protection

```typescript
// /middleware/index.ts
- Matcher: All routes except API, assets, auth pages
- Validates: Session cookie presence
- Action: Redirect to "/" if no session
- Allows: Public auth pages to render
```

---

## Email Service

### Setup

**Nodemailer Configuration:**

```typescript
nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: process.env.NODEMAILER_EMAIL,
    pass: process.env.NODEMAILER_PASSWORD, // App password, not account password
  },
});
```

### Email Types

#### 1. Welcome Email

**Trigger:** On sign-up
**Content:**

- Personalized AI-generated intro
- User's name and profile info
- Invitation to explore stocks

**Implementation:**

- `sendWelcomeEmail()` function
- Uses `WELCOME_EMAIL_TEMPLATE`
- AI prompt based on user profile

#### 2. Daily News Summary

**Trigger:** Daily at 12 PM UTC or manual trigger
**Content:**

- Personalized news articles
- Based on user's watchlist
- AI-synthesized summaries
- Market insights

**Implementation:**

- `sendNewsSummaryEmail()` function
- Uses `NEWS_SUMMARY_EMAIL_TEMPLATE`
- Daily Inngest cron job

### Email Templates

Located in `/lib/nodemailer/templates.ts`

- HTML formatted
- Template variable replacement
- Professional styling
- Responsive design

---

## Scheduled Jobs (Inngest)

### Setup

**Client Configuration:**

```typescript
new Inngest({
  id: "signalist",
  ai: { gemini: { apiKey: process.env.GEMINI_API_KEY } },
});
```

**Endpoint:** `/api/inngest` → Handled by `serve()`

### Job Definitions

#### 1. Welcome Email Job

**Function:** `sendSignUpEmail`
**Trigger:** `app/user.created` event
**Steps:**

1. Build user profile string from event data
2. Generate AI intro using Gemini
3. Send welcome email with intro text
4. Return success status

**Event Data:**

```typescript
{
    data: {
        email: string,
        name: string,
        country: string,
        investmentGoals: string,
        riskTolerance: string,
        preferredIndustry: string
    }
}
```

#### 2. Daily News Summary Job

**Function:** `sendDailyNewsSummary`
**Trigger:** Cron `0 12 * * *` (Daily at 12 PM UTC) or manual
**Steps:**

1. Fetch all users with emails
2. For each user:
   - Get watchlist symbols
   - Fetch relevant news (with fallback to general)
   - Limit to 6 articles
3. Generate HTML news summary
4. Send email to all users
5. Track results and failures

**Retry Logic:**

- Failed emails logged and tracked
- Can be manually re-triggered via event

### AI Prompts

**Location:** `/lib/inngest/prompts.ts`

**Welcome Email Prompt:**

- Creates contextualized intro based on user profile
- References investment goals and risk tolerance
- Personalized tone

**News Summary Prompt:**

- Synthesizes multiple articles
- Highlights market implications
- Tailored to user's interests

---

## Key Components

### Header Component

**Location:** `/components/Header.tsx`
**Purpose:** Main navigation and branding
**Features:**

- Logo
- Navigation items
- Stock search (via NavItems)
- User dropdown menu
- Fetches popular stocks on render

### SearchCommand Component

**Location:** `/components/SearchCommand.tsx`
**Purpose:** Stock search dialog
**Features:**

- Command palette interface
- Keyboard shortcut (Cmd/Ctrl + K)
- Debounced search input
- Popular stocks by default
- Loading states
- Navigation to stock details

### UserDropdown Component

**Location:** `/components/UserDropdown.tsx`
**Purpose:** User account menu
**Features:**

- User avatar
- Display name
- Sign out option
- User preferences (if implemented)

### WatchlistButton Component

**Location:** `/components/WatchlistButton.tsx`
**Purpose:** Add/remove from watchlist
**Features:**

- Add to watchlist action
- Remove from watchlist action
- Visual feedback
- Toast notifications
- Loading states

### TradingViewWidget Component

**Location:** `/components/TradingViewWidget.tsx`
**Purpose:** Embed TradingView charts
**Features:**

- Dynamic script loading
- Config injection
- Error handling
- Responsive sizing
- Customizable height and styling

### Form Components

Located in `/components/forms/`

**InputField:**

- Text input wrapper
- React Hook Form integration
- Validation display
- Error states

**SelectField:**

- Select dropdown wrapper
- Custom options
- React Hook Form integration
- Accessible design (Radix UI)

**CountrySelectField:**

- Country dropdown-specific
- Uses react-select-country-list
- Searchable
- Flag display

### UI Components (Radix UI)

Located in `/components/ui/`

Re-exported Radix UI components with Tailwind styling:

- Button
- Input
- Dialog
- Dropdown Menu
- Select
- Command (Cmdk)
- Avatar
- Label
- Popover

---

## Development Guide

### Running Development Server

```bash
npm run dev
```

- Hot reload with Turbopack
- Open http://localhost:3000
- Check terminal for errors

### Building for Production

```bash
npm run build
```

- TypeScript and ESLint errors ignored (configurable)
- Creates optimized Next.js build

### Running Production Build

```bash
npm run start
```

- Runs production server
- Serve from `.next` directory

### Testing Database Connection

```bash
npm run test:db
```

- Connects to MongoDB
- Logs connection status
- Useful for verifying setup

### Linting

```bash
npm run lint
```

- Runs ESLint on codebase
- Can auto-fix with `--fix` flag

### Adding New Features

#### Adding a New Route

1. Create page file in `app/` directory
2. Use app router conventions
3. Protected routes: Put in `(root)` group
4. Public routes: Put in `(auth)` group

#### Adding a New Component

1. Create file in `components/`
2. Use `.tsx` extension
3. Export as default or named
4. Add prop types to `types/global.d.ts`

#### Adding Database Model

1. Create schema in `database/models/`
2. Use Mongoose schema definition
3. Export model using pattern from `watchlist.model.ts`
4. Create server action in `lib/actions/`

#### Adding Server Action

1. Create in `lib/actions/` directory
2. Add `'use server'` directive
3. Connect to database as needed
4. Export async functions
5. Add type definitions

### Environment Variable Updates

When adding new environment variables:

1. Add to `.env.local` locally
2. Update variable list in deployment config
3. Add to this documentation
4. Update deployment guides for team

---

## Deployment

### Prerequisites

- MongoDB Atlas or self-hosted MongoDB
- Finnhub API key
- Google Gemini API key
- Gmail credentials
- Inngest account (optional but recommended)
- Better Auth secret
- Vercel or preferred hosting

### Environment Variables for Production

Set these in your hosting platform's environment variables:

```
MONGODB_URI
BETTER_AUTH_SECRET
BETTER_AUTH_URL (your production domain)
FINNHUB_API_KEY
NEXT_PUBLIC_FINNHUB_API_KEY
GEMINI_API_KEY
NODEMAILER_EMAIL
NODEMAILER_PASSWORD
NODE_ENV=production
INNGEST_SIGNING_KEY
INNGEST_EVENT_KEY
```

### Deployment to Vercel

1. **Connect Repository**

   ```bash
   vercel link
   ```

2. **Set Environment Variables**
   - Go to Vercel dashboard
   - Project Settings → Environment Variables
   - Add all production variables

3. **Deploy**

   ```bash
   vercel deploy --prod
   ```

   Or push to main branch if auto-deploy enabled

4. **Verify**
   - Check build logs
   - Test authentication
   - Verify email sending
   - Check API integrations

### Deployment to Other Platforms

General steps for any Node.js hosting:

1. Install dependencies: `npm install`
2. Build: `npm run build`
3. Set environment variables
4. Start server: `npm start`
5. Configure database access from server
6. Set up SSL/HTTPS
7. Configure email service credentials
8. Test all integrations

### Scaling Considerations

**Database:**

- Enable connection pooling for high traffic
- Set up regular backups
- Monitor query performance

**Caching:**

- Finnhub API calls cached aggressively
- Consider Redis for session caching
- Implement view caching for popular stocks

**Email:**

- Use Gmail or dedicated email service
- Consider SendGrid or AWS SES for higher volume
- Implement email queue system

**Jobs:**

- Inngest handles queuing
- Monitor job execution times
- Set up alerting for failed jobs

---

## Common Issues & Solutions

### MongoDB Connection Fails

**Problem:** `MONGODB_URI is not set` or connection timeout
**Solution:**

1. Check `.env.local` has `MONGODB_URI`
2. Verify connection string format
3. Check IP whitelist in MongoDB Atlas
4. Test connection with `npm run test:db`

### Finnhub API 401 Errors

**Problem:** Invalid API key
**Solution:**

1. Verify `FINNHUB_API_KEY` in environment
2. Check Finnhub dashboard for key validity
3. Ensure `NEXT_PUBLIC_FINNHUB_API_KEY` also set

### Email Not Sending

**Problem:** Nodemailer error
**Solution:**

1. Enable "Less secure apps" in Gmail
2. Use App Password (not account password)
3. Verify SMTP credentials
4. Check firewall/security settings

### Inngest Jobs Not Running

**Problem:** Scheduled jobs not executing
**Solution:**

1. Verify `/api/inngest` route is accessible
2. Check Inngest signing keys
3. Monitor Inngest dashboard
4. Verify cron expression syntax

### TradingView Widgets Not Loading

**Problem:** Blank chart areas
**Solution:**

1. Check browser console for errors
2. Verify symbol configuration
3. Check widget script URLs
4. Disable ad blockers

---

## API Reference

### Server Actions

#### `signUpWithEmail(data: SignUpFormData)`

Create new user account

- **Params:** Email, password, profile info
- **Returns:** Success/error result
- **Triggers:** Welcome email job

#### `searchStocks(query?: string)`

Search for stocks

- **Params:** Optional search term
- **Returns:** Array of stocks with watchlist status
- **Caching:** 1 hour revalidation

#### `getNews(symbols?: string[])`

Fetch market news

- **Params:** Optional stock symbols
- **Returns:** Array of news articles
- **Fallback:** General news if no symbols

#### `getWatchlistSymbolsByEmail(email: string)`

Get user's watchlist

- **Params:** User email
- **Returns:** Array of stock symbols
- **Used by:** News summary job

#### `addToWatchlist(userId, symbol, company)`

Add stock to watchlist

- **Params:** User ID, symbol, company name
- **Returns:** Database result

#### `removeFromWatchlist(userId, symbol)`

Remove stock from watchlist

- **Params:** User ID, symbol
- **Returns:** Database result

---

## Contributing

### Code Standards

- TypeScript strict mode enabled
- React best practices
- Server Actions for data operations
- Props typed in `global.d.ts`
- Proper error handling and logging

### Git Workflow

1. Create feature branch: `git checkout -b feature/description`
2. Make changes
3. Test thoroughly
4. Commit with clear messages
5. Push and create pull request

### Testing

- Manual testing on different devices
- Check API responses in Network tab
- Verify email delivery
- Test authentication flows

---

## License

[Add appropriate license if applicable]

## Support

For issues and questions, please refer to the project repository or contact the development team.

---

## Glossary

- **Better Auth**: Authentication library for building auth systems
- **Finnhub**: Financial API providing stock data and news
- **Inngest**: Serverless job queue for scheduled tasks
- **Mongoose**: MongoDB object modeling tool
- **Next.js**: React framework with file-based routing
- **Radix UI**: Unstyled, accessible component primitives
- **TradingView**: Financial charting platform
- **Turbopack**: JavaScript bundler powering Next.js
- **Watchlist**: User's tracked list of stocks

---

**Last Updated:** February 2026
**Version:** 1.0.0
