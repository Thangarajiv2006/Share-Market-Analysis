# API Integration Guide - Signalist

This guide provides detailed information about integrating and using external APIs in Signalist.

## Table of Contents

1. [Finnhub API](#finnhub-api)
2. [Google Gemini API](#google-gemini-api)
3. [TradingView Widgets](#tradingview-widgets)
4. [Gmail/Nodemailer](#gmailnodemailer)
5. [Better Auth](#better-auth)
6. [Inngest](#inngest)

---

## Finnhub API

### Overview

Finnhub is a comprehensive financial data API providing real-time stock quotes, company news, profiles, and market data.

**Documentation:** https://finnhub.io/docs/api
**Free Tier:** 60 API calls/minute

### Authentication

All requests require API key as query parameter:

```
https://finnhub.io/api/v1/endpoint?token=YOUR_API_KEY
```

### Endpoints Used in Signalist

#### 1. Stock Symbol Search

**Purpose:** Find stocks by symbol or company name

**Endpoint:** `GET /stock/symbol`

**Parameters:**

- `q` (string): Search query (symbol or company name)
- `token` (string): API key

**Example Request:**

```typescript
const url = `https://finnhub.io/api/v1/stock/symbol?q=apple&token=${API_KEY}`;
const response = await fetch(url);
const data = await response.json();
```

**Response:**

```json
{
  "count": 10,
  "result": [
    {
      "symbol": "AAPL",
      "description": "Apple Inc",
      "displaySymbol": "AAPL",
      "type": "Common Stock",
      "figi": "BBG000B9XRY4",
      "isin": "US0378331005",
      "mic": "XNAS"
    }
  ]
}
```

**Implementation:** `/lib/actions/finnhub.actions.ts` → `searchStocks()`

**Caching:** 1 hour revalidation (configurable)

**Error Handling:**

```typescript
try {
  const results = await searchStocks(query);
  return results;
} catch (err) {
  console.error("Search error:", err);
  return []; // Graceful fallback
}
```

---

#### 2. Company News

**Purpose:** Get news articles for specific stocks

**Endpoint:** `GET /company-news`

**Parameters:**

- `symbol` (string): Stock symbol (e.g., "AAPL")
- `from` (date): Start date (YYYY-MM-DD)
- `to` (date): End date (YYYY-MM-DD)
- `token` (string): API key

**Example Request:**

```typescript
const url = `https://finnhub.io/api/v1/company-news?symbol=AAPL&from=2024-01-01&to=2024-01-31&token=${API_KEY}`;
const response = await fetch(url);
const articles = await response.json();
```

**Response:**

```json
[
  {
    "id": 12345,
    "category": "company news",
    "datetime": 1674259200,
    "headline": "Apple Reports Strong Quarterly Results",
    "image": "https://...",
    "related": "AAPL",
    "source": "Reuters",
    "summary": "Apple Inc reported...",
    "url": "https://..."
  }
]
```

**Implementation:** `/lib/actions/finnhub.actions.ts` → `getNews(symbols)`

**Features:**

- Fetches news for multiple symbols
- Round-robin selection (varies articles per symbol)
- Validates articles (checks for required fields)
- Fallback to general news if symbol news unavailable
- Caches with 5-minute revalidation

---

#### 3. General Market News

**Purpose:** Get general market news when symbol news unavailable

**Endpoint:** `GET /news`

**Parameters:**

- `category` (string): News category ("general", "forex", "crypto", "merger")
- `token` (string): API key

**Example Request:**

```typescript
const url = `https://finnhub.io/api/v1/news?category=general&token=${API_KEY}`;
const response = await fetch(url);
const articles = await response.json();
```

**Implementation:** Fallback in `getNews()` when no symbols provided

---

#### 4. Company Profile

**Purpose:** Get detailed company information

**Endpoint:** `GET /stock/profile2`

**Parameters:**

- `symbol` (string): Stock symbol
- `token` (string): API key

**Example Request:**

```typescript
const url = `https://finnhub.io/api/v1/stock/profile2?symbol=AAPL&token=${API_KEY}`;
const response = await fetch(url);
const profile = await response.json();
```

**Response:**

```json
{
  "country": "US",
  "currency": "USD",
  "exchange": "NASDAQ",
  "finnhubIndustry": "Technology",
  "ipo": "1980-12-12",
  "logo": "https://...",
  "marketCapitalization": 2800000,
  "name": "Apple Inc",
  "phone": "14089961010",
  "shareOutstanding": 16000,
  "ticker": "AAPL",
  "weburl": "https://www.apple.com/"
}
```

**Implementation:** Used in `searchStocks()` to enrich search results

**Caching:** 1 hour revalidation (popular stocks)

---

### Finnhub Error Handling

**Common Errors:**

```typescript
// 401 Unauthorized - Invalid API key
401: {"error":"Invalid API key"}

// 429 Too Many Requests - Rate limit exceeded
429: {"error":"Rate limit exceeded"}

// 400 Bad Request - Invalid parameters
400: {"error":"Invalid symbol"}
```

**Implementation in Code:**

```typescript
export async function fetchJSON<T>(
  url: string,
  revalidate?: number,
): Promise<T> {
  const options: RequestInit = {
    cache: revalidate ? "force-cache" : "no-store",
    ...(revalidate && { next: { revalidate } }),
  };

  const res = await fetch(url, options);

  if (!res.ok) {
    const text = await res.text();
    throw new Error(`Fetch failed ${res.status}: ${text}`);
  }

  return (await res.json()) as T;
}
```

---

### Finnhub Rate Limiting

**Free Tier:** 60 API calls/minute

**Strategies:**

1. **Caching:**

   ```typescript
   // Revalidate every hour for profiles
   fetchJSON(url, 3600);

   // No caching for real-time data
   fetchJSON(url, undefined); // Uses no-store
   ```

2. **Batch Requests:**

   ```typescript
   // Fetch multiple symbols in parallel
   await Promise.all(symbols.map((sym) => fetchJSON(url)));
   ```

3. **Pagination:**
   - Limited to 10 results per search
   - News limited to 6 articles per user daily

---

## Google Gemini API

### Overview

Google Gemini is a large language model API used for AI-powered content generation in Signalist.

**Documentation:** https://ai.google.dev/docs
**Model:** gemini-2.5-flash-lite (fast and lightweight)

### Use Cases in Signalist

1. **Welcome Email Generation**
   - Create personalized intro based on user profile
   - Generate friendly, contextual message

2. **News Summary**
   - Synthesize multiple news articles
   - Extract key insights for user

### Configuration

**Client Setup:**

```typescript
// /lib/inngest/client.ts
export const inngest = new Inngest({
  id: "signalist",
  ai: {
    gemini: {
      apiKey: process.env.GEMINI_API_KEY!,
    },
  },
});
```

**Authorization:**

- API key passed via environment variable
- Inngest handles authentication automatically
- Key must have Gemini API enabled in Google Cloud

### API Usage in Inngest

#### Welcome Email Generation

**Implementation:**

```typescript
// /lib/inngest/functions.ts
const response = await step.ai.infer("generate-welcome-intro", {
  model: step.ai.models.gemini({ model: "gemini-2.5-flash-lite" }),
  body: {
    contents: [
      {
        role: "user",
        parts: [{ text: prompt }],
      },
    ],
  },
});
```

**Prompt Template:**

```
Generate a personalized welcome intro for a new Signalist user with the following profile:
{{userProfile}}

The intro should be friendly, encouraging, and reference their investment profile.
Keep it to 2-3 sentences maximum.
```

**Prompt Injection:**

```typescript
const userProfile = `
    - Country: ${event.data.country}
    - Investment goals: ${event.data.investmentGoals}
    - Risk tolerance: ${event.data.riskTolerance}
    - Preferred industry: ${event.data.preferredIndustry}
`;

const prompt = PERSONALIZED_WELCOME_EMAIL_PROMPT.replace(
  "{{userProfile}}",
  userProfile,
);
```

**Response Extraction:**

```typescript
const part = response.candidates?.[0]?.content?.parts?.[0];
const introText =
  (part && "text" in part ? part.text : null) || "Default fallback text";
```

---

#### News Summary Generation

**Prompt Structure:**

```
Analyze the following news articles about [user's interests] and provide a brief market summary:

[Article 1 title and summary]
[Article 2 title and summary]
...

Generate a 100-150 word summary highlighting:
1. Key market movements
2. Sector-specific trends
3. Investment implications for this user

Keep tone professional but accessible.
```

**Implementation:**

- Located in `/lib/inngest/prompts.ts`
- Used in `sendDailyNewsSummary()` function
- Step-based processing:
  1. Collect user news
  2. Generate summary via Gemini
  3. Format for email
  4. Send via Nodemailer

---

### Gemini Rate Limiting

**Free Tier:** 60 requests/minute

**Optimization:**

1. **Batch Processing:**
   - Generate summaries once per user daily
   - Not per request

2. **Caching:**
   - Cache user profile data
   - Reuse compiled prompts

3. **Fallbacks:**
   - If API fails, use default text
   - No email missing due to AI failure

---

## TradingView Widgets

### Overview

TradingView provides embedded widgets for financial charts and data visualization. Signalist uses 10+ different widgets.

**Documentation:** https://www.tradingview.com/charting-library/
**Pricing:** Free to embed (limited features)

### Widget Implementation

**Component:** `/components/TradingViewWidget.tsx`

**Basic Structure:**

```typescript
<TradingViewWidget
    scriptUrl={`${scriptUrl}filename.js`}
    config={CONFIG_OBJECT}
    height={600}
    className="custom-chart"
/>
```

**How It Works:**

1. Script URL points to TradingView's CDN
2. Config object with settings injected
3. Script runs on component mount
4. Creates widget in DOM

**Widget Loading:**

```typescript
useEffect(() => {
  const script = document.createElement("script");
  script.src = scriptUrl;
  script.async = true;
  script.innerHTML = `window.tvWidget = ${JSON.stringify(config)}`;
  container?.appendChild(script);

  return () => script.remove();
}, [scriptUrl, config]);
```

---

### Widgets Used

#### 1. Market Overview

**File:** `market-overview.js`
**Shows:** Top stocks by sector
**Config Location:** `MARKET_OVERVIEW_WIDGET_CONFIG`

#### 2. Stock Heatmap

**File:** `stock-heatmap.js`
**Shows:** Market sectors by market cap
**Config Location:** `HEATMAP_WIDGET_CONFIG`

#### 3. Symbol Info

**File:** `symbol-info.js`
**Shows:** Current price, volume, trading data
**Config Location:** `SYMBOL_INFO_WIDGET_CONFIG(symbol)`
**Dynamic:** Yes (symbol parameter)

#### 4. Advanced Chart

**File:** `advanced-chart.js`
**Shows:** Candlestick charts, technical indicators
**Config Location:** `CANDLE_CHART_WIDGET_CONFIG(symbol)`, `BASELINE_WIDGET_CONFIG(symbol)`
**Dynamic:** Yes (symbol parameter)

#### 5. Technical Analysis

**File:** `technical-analysis.js`
**Shows:** Technical indicators and analysis
**Config Location:** `TECHNICAL_ANALYSIS_WIDGET_CONFIG(symbol)`
**Dynamic:** Yes

#### 6. Company Profile

**File:** `company-profile.js`
**Shows:** Company info, fundamentals
**Config Location:** `COMPANY_PROFILE_WIDGET_CONFIG(symbol)`
**Dynamic:** Yes

#### 7. Financials

**File:** `financials.js`
**Shows:** Financial statements, ratios
**Config Location:** `COMPANY_FINANCIALS_WIDGET_CONFIG(symbol)`
**Dynamic:** Yes

#### 8. Timeline

**File:** `timeline.js`
**Shows:** News and events timeline
**Config Location:** `TOP_STORIES_WIDGET_CONFIG`

#### 9. Market Quotes

**File:** `market-quotes.js`
**Shows:** Top traded stocks
**Config Location:** `MARKET_DATA_WIDGET_CONFIG`

---

### Widget Configuration

**Location:** `/lib/constants.ts`

**Structure:**

```typescript
export const SYMBOL_INFO_WIDGET_CONFIG = (symbol: string) => ({
  symbol: symbol,
  colorTheme: "dark",
  isTransparent: true,
  autosize: true,
  locale: "en",
});
```

**Common Properties:**

- `symbol` - Stock ticker (e.g., "AAPL")
- `colorTheme` - "dark" or "light"
- `locale` - Language (e.g., "en", "es")
- `isTransparent` - Transparent background
- `autosize` - Auto-fit container
- `width` / `height` - Fixed dimensions
- `timezone` - Data timezone display

---

### Widget Styling

**CSS Classes:** `/app/globals.css`

```css
.custom-chart {
  border-radius: 8px;
  overflow: hidden;
  background: linear-gradient(to bottom, #1a1a1a, #141414);
}
```

---

### Common Issues & Solutions

**Widgets Not Loading:**

- Check script URL accessibility
- Verify browser console for errors
- Disable ad blockers
- Check CSP headers

**Symbol Not Updating:**

- Verify symbol format (all caps)
- Check if symbol exists on TradingView
- Hard refresh browser

**Blank White Boxes:**

- Check network request for script
- Verify config object syntax
- Check for JavaScript errors

---

## Gmail/Nodemailer

### Overview

Nodemailer is used to send emails (welcome, news summary) via Gmail SMTP.

**Documentation:** https://nodemailer.com/
**SMTP Provider:** Gmail

### Configuration

**Setup:**

```typescript
// /lib/nodemailer/index.ts
import nodemailer from "nodemailer";

export const transporter = nodemailer.createTransport({
  service: "gmail",
  auth: {
    user: process.env.NODEMAILER_EMAIL,
    pass: process.env.NODEMAILER_PASSWORD, // App password
  },
});
```

**Gmail Requirements:**

1. 2-Factor Authentication enabled
2. App-specific password (not account password)
3. "Less secure apps" disabled (for app passwords)

---

### Sending Emails

**Welcome Email:**

```typescript
export const sendWelcomeEmail = async ({
  email,
  name,
  intro,
}: WelcomeEmailData) => {
  const htmlTemplate = WELCOME_EMAIL_TEMPLATE.replace("{{name}}", name).replace(
    "{{intro}}",
    intro,
  );

  const mailOptions = {
    from: `"Signalist" <signalist@jsmastery.pro>`,
    to: email,
    subject: `Welcome to Signalist - your stock market toolkit is ready!`,
    html: htmlTemplate,
  };

  await transporter.sendMail(mailOptions);
};
```

**News Summary Email:**

```typescript
export const sendNewsSummaryEmail = async ({
  email,
  date,
  newsContent,
}: NewsEmailData) => {
  const htmlTemplate = NEWS_SUMMARY_EMAIL_TEMPLATE.replace(
    "{{date}}",
    date,
  ).replace("{{newsContent}}", newsContent);

  const mailOptions = {
    from: `"Signalist News" <signalist@jsmastery.pro>`,
    to: email,
    subject: `📈 Market News Summary Today - ${date}`,
    html: htmlTemplate,
  };

  await transporter.sendMail(mailOptions);
};
```

---

### Email Templates

**Location:** `/lib/nodemailer/templates.ts`

**Template Structure:**

```html
<table width="100%" style="...">
  <tr>
    <td>
      <h1>Welcome, {{name}}!</h1>
      <p>{{intro}}</p>
      <p>Start exploring stocks: <a href="...">Open Signalist</a></p>
    </td>
  </tr>
</table>
```

**Variables:**

- `{{name}}` - User's full name
- `{{intro}}` - AI-generated intro
- `{{date}}` - Email date
- `{{newsContent}}` - Formatted news articles

---

### Error Handling

**Common Errors:**

```typescript
// Invalid credentials
throw new Error("Invalid login - 535-5.7.8 Username and password not accepted");

// Gmail security block
throw new Error("Please log in via your web browser");

// App password missing
throw new Error("Bad credentials - Incorrect user or password");
```

**Solution:**

```typescript
try {
  await sendWelcomeEmail(data);
} catch (err) {
  console.error("Email error:", err.message);
  // Log error but don't block user signup
}
```

---

### Testing Email Setup

```bash
node -e "
const nodemailer = require('nodemailer');
const transporter = nodemailer.createTransport({
    service: 'gmail',
    auth: {
        user: process.env.NODEMAILER_EMAIL,
        pass: process.env.NODEMAILER_PASSWORD
    }
});

transporter.verify((err, success) => {
    if (err) console.log('Error:', err);
    else console.log('Email auth valid:', success);
});
"
```

---

## Better Auth

### Overview

Better Auth handles user authentication, session management, and database abstraction.

**Documentation:** https://www.better-auth.com/
**Features:** Email/password auth, OAuth ready, MongoDB adapter

### Configuration

**Setup:**

```typescript
// /lib/better-auth/auth.ts
import { betterAuth } from "better-auth";
import { mongodbAdapter } from "better-auth/adapters/mongodb";

const authInstance = betterAuth({
  database: mongodbAdapter(db),
  secret: process.env.BETTER_AUTH_SECRET,
  baseURL: process.env.BETTER_AUTH_URL,
  emailAndPassword: {
    enabled: true,
    disableSignUp: false,
    minPasswordLength: 8,
    maxPasswordLength: 128,
    autoSignIn: true,
  },
  plugins: [nextCookies()],
});
```

---

### Key Methods

**Sign Up:**

```typescript
// /lib/actions/auth.actions.ts
export const signUpWithEmail = async (data: SignUpFormData) => {
  const response = await auth.api.signUpEmail({
    email: data.email,
    password: data.password,
    name: data.fullName,
    callbackURL: "/",
  });

  // Store additional user data
  await updateUserProfile(user.id, {
    country: data.country,
    investmentGoals: data.investmentGoals,
    riskTolerance: data.riskTolerance,
    preferredIndustry: data.preferredIndustry,
  });

  // Trigger welcome email job
  await inngest.send({
    name: "app/user.created",
    data: {
      ...data,
      userId: user.id,
    },
  });
};
```

**Sign In:**

```typescript
export const signInWithEmail = async (data: SignInFormData) => {
  return await auth.api.signInEmail({
    email: data.email,
    password: data.password,
    callbackURL: "/",
  });
};
```

**Get Session:**

```typescript
export const getSession = async () => {
  return await auth.api.getSession({
    headers: await headers(), // Server-side headers
  });
};
```

---

### Database Collections (Auto-created)

**user:**

```json
{
    "_id": ObjectId,
    "id": "user_xxx",
    "email": "user@example.com",
    "name": "John Doe",
    "emailVerified": true,
    "image": null,
    "createdAt": Date,
    "updatedAt": Date,
    "country": "US",
    "investmentGoals": "Growth",
    "riskTolerance": "Medium",
    "preferredIndustry": "Technology"
}
```

**sessions:**

```json
{
    "token": "session_token_xxx",
    "expiresAt": Date,
    "userId": "user_xxx",
    "ipAddress": "192.168.1.1",
    "userAgent": "Mozilla/5.0..."
}
```

---

### Session Management

**Middleware Check:**

```typescript
// /middleware/index.ts
export async function middleware(request: NextRequest) {
  const sessionCookie = getSessionCookie(request);

  if (!sessionCookie) {
    return NextResponse.redirect(new URL("/", request.url));
  }

  return NextResponse.next();
}
```

---

## Inngest

### Overview

Inngest is a serverless job queue for scheduling and running background tasks.

**Documentation:** https://www.inngest.com/docs
**Use Cases:** Welcome emails, daily news digests, scheduled reports

### Configuration

**Client Setup:**

```typescript
// /lib/inngest/client.ts
import { Inngest } from "inngest";

export const inngest = new Inngest({
  id: "signalist",
  ai: {
    gemini: {
      apiKey: process.env.GEMINI_API_KEY!,
    },
  },
});
```

**API Route:**

```typescript
// /app/api/inngest/route.ts
import { serve } from "inngest/next";
import { inngest } from "@/lib/inngest/client";
import { sendSignUpEmail, sendDailyNewsSummary } from "@/lib/inngest/functions";

export const { GET, POST, PUT } = serve({
  client: inngest,
  functions: [sendSignUpEmail, sendDailyNewsSummary],
});
```

---

### Job Definition

**Structure:**

```typescript
export const jobName = inngest.createFunction(
  { id: "unique-job-id" },
  { event: "trigger-event" }, // or cron pattern
  async ({ event, step }) => {
    // Job code
  },
);
```

**Welcome Email Job:**

```typescript
export const sendSignUpEmail = inngest.createFunction(
    { id: 'sign-up-email' },
    { event: 'app/user.created' },
    async ({ event, step }) => {
        // Build prompt
        const prompt = buildPrompt(event.data);

        // Generate with AI
        const response = await step.ai.infer('generate-intro', {
            model: step.ai.models.gemini({...}),
            body: {...}
        })

        // Send email
        await step.run('send-email', () =>
            sendWelcomeEmail(email, name, intro)
        )

        return { success: true }
    }
)
```

**Scheduled Job (Cron):**

```typescript
export const sendDailyNewsSummary = inngest.createFunction(
  { id: "daily-news-summary" },
  [
    { event: "app/send.daily.news" }, // Or trigger manually
    { cron: "0 12 * * *" }, // Every day at 12 PM UTC
  ],
  async ({ step }) => {
    const users = await step.run("get-users", getAllUsersForNewsEmail);

    for (const user of users) {
      await step.run(`email-${user.id}`, async () => {
        const symbols = await getWatchlistSymbolsByEmail(user.email);
        const news = await getNews(symbols);
        return await sendNewsSummaryEmail({
          email: user.email,
          newsContent: formatNews(news),
        });
      });
    }

    return { success: true };
  },
);
```

---

### Event Triggering

**Manual Trigger:**

```typescript
// Inside server action or API route
await inngest.send({
  name: "app/user.created",
  data: {
    user: userId,
    email: userEmail,
    // ... other data
  },
});
```

**Response:**

```json
{
  "ids": ["evt_xxx"]
}
```

---

### Inngest Dashboard

**URL:** https://inngest.com/dashboard
**Features:**

- View job executions
- Monitor success/failures
- Replay failed jobs
- View logs
- Test functions

---

### Error Handling in Jobs

```typescript
export const jobWithRetry = inngest.createFunction(
  {
    id: "job-with-retry",
    retryBackoff: {
      initialDelayMs: 1000, // 1 second
      maxAttempts: 3,
    },
  },
  { event: "app/event" },
  async ({ event, step }) => {
    try {
      // Job logic
    } catch (err) {
      console.error("Job failed:", err);
      // Inngest will retry based on config
      throw err;
    }
  },
);
```

---

## Summary

**External API Usage:**

| API              | Purpose          | Endpoint Count | Rate Limit | Error Impact        |
| ---------------- | ---------------- | -------------- | ---------- | ------------------- |
| Finnhub          | Stock data, news | 4              | 60/min     | Graceful fallback   |
| Gemini           | AI content       | 1              | 60/min     | Use default text    |
| TradingView      | Charts           | 10 widgets     | Free tier  | Missing charts      |
| Gmail/Nodemailer | Email            | 1              | 300/day    | Log error, continue |
| Better Auth      | Auth             | N/A            | N/A        | Block user action   |
| Inngest          | Jobs             | 2              | Unlimited  | Retry on failure    |

---

**Last Updated:** February 2026
