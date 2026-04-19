# 🔬 X-Tool: Exhaustive Codebase Deep Dive

> **Project:** AI Tweet Writer (x-tool)  
> **Stats:** 142 source files · 401 KB of code · 16 database migrations · 26 React components  
> **Analysis Date:** April 18, 2026

---

## Table of Contents

1. [The Big Picture — What Is This App?](#1-the-big-picture)
2. [Architecture Layers — How Is It Organized?](#2-architecture-layers)
3. [Technology-by-Technology Deep Dive](#3-technology-deep-dive)
4. [Database — Every Table Explained](#4-database-schema)
5. [Full Request Lifecycles — Tracing User Actions](#5-request-lifecycles)
6. [Component-by-Component UI Breakdown](#6-component-breakdown)
7. [Security Analysis](#7-security-analysis)
8. [Code Quality Observations + Improvement Ideas](#8-code-quality)

---

## 1. The Big Picture

### What does x-tool actually do?

X-tool is a **SaaS web application** that lets users:

1. **Generate** AI-powered tweets and threads using multiple AI models
2. **Edit** generated content in a live Twitter-like preview
3. **Post** directly to X/Twitter via OAuth
4. **Schedule** tweets for future posting via cron jobs
5. **Save** favorite tweets for later
6. **Track** analytics on posted content
7. **Manage** writing styles through "Avatars" (persona templates)
8. **Report** bugs and give feedback through a voting board
9. **Use a Chrome extension** to interact with x-tool from within twitter.com

### The Restaurant Analogy 🍽️

Think of your entire app like running a restaurant:

| Restaurant Part | X-Tool Equivalent | Actual Code |
|---|---|---|
| **The Menu** | Landing page — shows what you offer | `app/(landing)/` |
| **The Front Door** | Login / Sign-up | `LoginForm.tsx`, `SignUpForm.tsx` |
| **The Kitchen** | AI generation engine — cooks the tweets | `lib/ai-generation.ts`, `lib/providers/` |
| **The Chefs** | AI Models (8 different ones) | `config/models.ts` |
| **The Recipe Book** | System prompts that tell the AI how to write | `config/system_prompt.txt`, inline templates |
| **The Dining Room** | Dashboard — where users see and edit tweets | `Dashboard.tsx`, `EditableTweetPreview.tsx` |
| **The Waiter** | API routes — take orders from the frontend to the kitchen | `app/api/` |
| **The Reservation Book** | Scheduling system | `scheduled_posts` table, cron API |
| **The Cash Register** | Supabase — stores all data | `lib/supabase/` |
| **The Security Guard** | Middleware + RLS — blocks unauthorized access | `proxy.ts`, RLS policies |
| **The Delivery Service** | Twitter API — posts tweets to your timeline | `server/actions/tweet.actions.ts` |
| **The Suggestion Box** | Feedback board with upvoting | `board_items` table, `FeedbackBoardClient.tsx` |
| **The Drive-Through Window** | Chrome extension — interact without visiting the website | `apps/extension/` |

---

## 2. Architecture Layers

### The Layer Cake

Your app has **6 distinct layers**, each with a clear responsibility:

```mermaid
graph TB
    subgraph "Layer 1: User Interface"
        A1[React Components - TSX]
        A2[TailwindCSS + Framer Motion]
        A3[Radix UI Primitives]
    end

    subgraph "Layer 2: State & Client Logic"
        B1[React useState/useEffect/useCallback]
        B2[Supabase Browser Client]
        B3[Sonner Toast Notifications]
    end

    subgraph "Layer 3: Routing & Middleware"
        C1["Next.js App Router (file-based)"]
        C2["Middleware — proxy.ts"]
        C3["Route Protection — routes.ts"]
    end

    subgraph "Layer 4: Server Logic"
        D1["API Routes — app/api/*"]
        D2["Server Actions — 'use server'"]
        D3["Supabase Server Client"]
    end

    subgraph "Layer 5: External Services"
        E1[OpenRouter API — 8 AI Models]
        E2[Twitter/X API v2]
        E3[Vercel Cron Jobs]
    end

    subgraph "Layer 6: Data"
        F1[Supabase PostgreSQL]
        F2["RLS Policies (Row-Level Security)"]
        F3["16 Migration Files"]
    end

    A1 --> B1
    B1 --> C1
    C1 --> C2
    C2 --> D1
    D1 --> D2
    D2 --> E1
    D2 --> E2
    D1 --> D3
    D3 --> F1
    F1 --> F2
    E3 --> D1
```

### What Each Layer Does

| Layer | Analogy | Purpose | Key Files |
|---|---|---|---|
| **1. UI** | What you *see* | Buttons, forms, previews, animations | All `.tsx` in `components/` |
| **2. Client Logic** | What *happens* when you click | State management, API calls from browser | `useState`, `useEffect` in components |
| **3. Routing** | The *address system* | URL → page mapping + security gate | `app/` folders, `proxy.ts`, `routes.ts` |
| **4. Server Logic** | The *kitchen* (hidden from user) | Business logic, auth checks, data processing | `server/actions/`, `app/api/` |
| **5. External APIs** | *Suppliers* (AI models, Twitter) | Third-party services your app depends on | `lib/providers/`, `twitter-api-v2` |
| **6. Data** | The *database vault* | Permanent storage with security | `supabase/migrations/`, RLS policies |

---

## 3. Technology Deep Dive

### 3.1 TypeScript — The Language

**What it is:** JavaScript with a type system bolted on top.

**Why it matters for YOUR code specifically:**

Your [zod.ts](file:///c:/Sawantsites/x-tool/apps/web/lib/zod.ts) file is the best example. Look at this:

```typescript
export const avatarSchema = z.object({
  id: z.string().uuid(),          // Must be a UUID string
  name: z.string(),                // Must be a string, can't be null or number
  description: z.string(),
  isPredefined: z.boolean().optional(),
  niches: z.array(z.string()),    // Must be an array of strings
  user_id: z.string().uuid(),
  created_at: z.string().datetime(),
});

export type Avatar = z.infer<typeof avatarSchema>;
```

This does TWO things:
1. **Compile-time safety** — TypeScript won't let you pass a `number` where an `Avatar` expects a `string`
2. **Runtime validation** — Zod checks the data at runtime too (when data comes from the API, you can't trust it)

**The dual defense analogy:**
```
TypeScript types   = A spell-checker in your editor (catches typos BEFORE you send)
Zod schemas        = A bouncer at the club (checks IDs at the DOOR, after someone arrives)
```

You need BOTH because:
- TypeScript can only check YOUR code, not data from external APIs
- Zod can validate data at runtime when an API sends you unexpected garbage

**Your 225-line zod.ts defines schemas for:**

| Schema | What It Validates | Used Where |
|---|---|---|
| `avatarSchema` | Writing style personas | Dashboard, API endpoints |
| `tweetSchema` | Single tweet (1-280 chars) | Posting to X |
| `scheduleSchema` | Scheduled posts | Calendar feature |
| `openRouterResponseSchema` | AI API responses | After calling OpenRouter |
| `promptDataSchema` | User's generation request | Before calling AI |
| `tweetGenerationResponseSchema` | AI's output | After receiving AI response |
| `boardItemSchema` | Bug reports / feedback | Feedback board |
| `feedbackSchema` | User satisfaction feedback | Feedback form |
| `supabaseTweetSchema` | Saved tweets from DB | Saved tweets page |
| `twitterApiErrorSchema` | Twitter API errors | Error handling for X API |
| `databaseTweetContentSchema` | Flexible content format | Handles string OR array OR object |
| `generatedContentSchema` | Discriminated union | Single tweet vs. thread |

> [!NOTE]
> **Discriminated unions** (line 131) are an advanced TypeScript pattern. Your `generatedContentSchema` uses `z.discriminatedUnion("type", [...])` — which means the system looks at the `type` field first to decide which shape the data should have. This is cleaner than a generic `union` because it gives better error messages.

---

### 3.2 Next.js 16 — The Framework

**What makes Next.js unique** is that it runs code in THREE different places:

```
┌──────────────────────────────────────────────────────────┐
│                    YOUR NEXT.JS APP                       │
│                                                          │
│  ┌─────────────────┐    ┌────────────────────────────┐   │
│  │  SERVER SIDE     │    │  CLIENT SIDE               │   │
│  │  (Node.js)       │    │  (Browser)                 │   │
│  │                  │    │                            │   │
│  │  • layout.tsx    │    │  • "use client" components │   │
│  │  • page.tsx      │    │  • useState, useEffect     │   │
│  │  • API routes    │    │  • onClick handlers        │   │
│  │  • Server Actions│    │  • Animations              │   │
│  │  • Middleware     │    │  • Form interactions       │   │
│  │                  │    │                            │   │
│  │  Can access:     │    │  Can access:               │   │
│  │  ✅ Database     │    │  ✅ Browser APIs            │   │
│  │  ✅ API keys     │    │  ✅ localStorage            │   │
│  │  ✅ File system  │    │  ✅ DOM manipulation        │   │
│  │  ❌ Browser      │    │  ❌ Database directly       │   │
│  │  ❌ localStorage │    │  ❌ API keys / secrets      │   │
│  └─────────────────┘    └────────────────────────────┘   │
│                                                          │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  EDGE (Middleware)                                   │ │
│  │  • proxy.ts — runs before EVERY request              │ │
│  │  • Checks auth, redirects, rewrites                  │ │
│  └─────────────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────────────┘
```

**How YOUR files map to this model:**

| File | Runs Where | How You Know | What It Does |
|---|---|---|---|
| [layout.tsx](file:///c:/Sawantsites/x-tool/apps/web/app/layout.tsx) | Server | No `"use client"` at top | Fetches user data, renders shell |
| [Dashboard.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/dashboard/Dashboard.tsx) | Client | Has `"use client"` | Manages state, handles clicks |
| [TweetComposer.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/TweetComposer.tsx) | Client | Has `"use client"` | Interactive tweet creation form |
| [tweet.actions.ts](file:///c:/Sawantsites/x-tool/apps/web/server/actions/tweet.actions.ts) | Server | Has `"use server"` | Posts tweets, accesses DB |
| [proxy.ts](file:///c:/Sawantsites/x-tool/apps/web/proxy.ts) | Edge | Exported as middleware config | Auth gate before every page |
| API routes in `app/api/` | Server | Convention (route.ts files) | REST endpoints |

**The Newspaper Analogy:**
```
Server Components  = The printing press (prepares the newspaper)
Client Components  = The interactive crossword puzzle (the reader interacts with it)
Middleware         = The delivery guy at the door (checks if you're a subscriber before giving you the paper)
Server Actions     = The "letters to the editor" mailbox (takes user input and securely processes it)
```

---

### 3.3 React 19 — UI Components

**Your component architecture:**

```mermaid
graph TD
    Layout["RootLayout (Server)"] --> Navbar
    Layout --> Page["Dashboard Page (Server)"]
    Page --> Dashboard["Dashboard (Client)"]
    
    Dashboard --> TweetComposer
    Dashboard --> EditableTweetPreview
    Dashboard --> LatestTweets
    
    TweetComposer --> Textarea["Textarea (Radix)"]
    TweetComposer --> Button
    
    EditableTweetPreview --> EditableTweetCard
    EditableTweetPreview --> ConfirmationModal
    EditableTweetPreview --> LoadingSpinner
    EditableTweetPreview --> CharacterCount
    EditableTweetPreview --> TwitterAction
    
    Navbar --> ImageDropdown
    Navbar --> PhoneMenu
    Navbar --> Button
    
    style Dashboard fill:#2563eb,color:#fff
    style TweetComposer fill:#2563eb,color:#fff
    style EditableTweetPreview fill:#2563eb,color:#fff
    style LatestTweets fill:#2563eb,color:#fff
    style Layout fill:#059669,color:#fff
    style Page fill:#059669,color:#fff
```

> 🟢 Green = Server Components | 🔵 Blue = Client Components

**Component Size Analysis:**

| Component | Lines | KB | Complexity | Purpose |
|---|---|---|---|---|
| [EditableTweetPreview.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/EditableTweetPreview.tsx) | 541 | 19.5 | 🔴 High | Tweet preview with editing, saving, posting, thread support |
| [TweetComposer.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/TweetComposer.tsx) | 358 | 14.5 | 🟡 Medium | Tweet creation form with model selection, thread toggle |
| [AvatarActions.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/AvatarActions.tsx) | ~250 | 9.8 | 🟡 Medium | CRUD for avatar personas |
| [FeedbackBoardClient.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/FeedbackBoardClient.tsx) | ~220 | 8.5 | 🟡 Medium | Bug reports + feedback with voting |
| [LatestTweets.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/LatestTweets.tsx) | ~200 | 7.8 | 🟡 Medium | Fetches and shows recent tweets from X |
| [Dashboard.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/dashboard/Dashboard.tsx) | 145 | 4.9 | 🟢 Low | Orchestrator — connects composer ↔ preview |
| [LoginForm.tsx](file:///c:/Sawantsites/x-tool/apps/web/components/LoginForm.tsx) | 139 | 5.4 | 🟢 Low | Email/password + X OAuth login |

**Key React Patterns Used in Your Code:**

| Pattern | Where You Use It | What It Does |
|---|---|---|
| `useState` | Everywhere | Local component state |
| `useEffect` | TweetComposer (model validation), LoginForm (auth listener) | Side effects — API calls on mount, localStorage sync |
| `useCallback` | TweetComposer → `handleGenerateTweet` | Memoizes a function so it doesn't recreate every render |
| `AnimatePresence` | TweetComposer (advanced options) | Framer Motion — animates components entering/leaving the DOM |
| `motion.div` | EditableTweetPreview (card animations) | Smooth fade-in and slide-up effects |
| Lifting State Up | Dashboard passes `avatars`, `selectedAvatarId` to children | Parent holds the state, children receive via props |
| Conditional Rendering | `{taskType === "thread" && (...)}` | Show/hide sections based on state |

---

### 3.4 TailwindCSS 4 — Styling

**Your design system** is defined in [globals.css](file:///c:/Sawantsites/x-tool/apps/web/styles/globals.css) (289 lines):

**Color Palette:**

| Color Token | Hex | Usage |
|---|---|---|
| `space_cadet-300` | `#191b27` | Main background (very dark navy) |
| `space_cadet-500` | `#2b2d42` | Card backgrounds |
| `space_cadet-700` | `#6d71a0` | Borders, subtle text |
| `anti-flash_white` | `#edf2f4` | Primary text color |
| `cool_gray-400` to `700` | `#697994`→`#bbc2cf` | Secondary text, labels |
| `fire_engine_red` | `#d90429` | Primary CTA buttons, accents |
| `red_pantone` | `#ef233c` | Destructive actions, alerts |
| `primaryBlue` | `#319dff` | Links, focus rings |

**Design choices:**
- **Dark-only theme** — No light mode. The entire app is built for dark backgrounds.
- **Custom breakpoints** — You have 7 breakpoints from `mobile (260px)` to `4k (3840px)`
- **Fluid Typography** — CSS clamp functions like `clamp(1rem, 5vw, 3rem)` for responsive text
- **Custom animations** — `aurora` (60s gradient loop) and `shimmer` (loading skeleton effect)

**UI Component Library — Radix UI:**

You use Radix UI primitives via [components/ui/](file:///c:/Sawantsites/x-tool/apps/web/components/ui/):
- `Dialog` — modals (confirmation before posting)
- `Label` — accessible form labels
- `Select` — custom dropdowns
- `Slot` — component composition
- `Textarea` — text input areas

These are **unstyled by default** — you add Tailwind classes on top. This is the "headless UI" pattern.

---

### 3.5 Supabase — Database + Auth + Realtime

**Your Supabase setup has 3 client types:**

```
┌──────────────────────────────────────────────────────────┐
│                  SUPABASE CLIENTS                        │
│                                                          │
│  ┌─────────────────┐  ┌─────────────┐  ┌──────────────┐ │
│  │  Browser Client  │  │ Server Client│  │ Admin Client │ │
│  │  (client.ts)     │  │ (server.ts)  │  │ (server.ts)  │ │
│  │                  │  │              │  │              │ │
│  │  Uses: anon key  │  │ Uses: anon   │  │ Uses: service│ │
│  │                  │  │ key + cookies│  │ role key     │ │
│  │  RLS: ✅ Enforced│  │ RLS: ✅      │  │ RLS: ❌      │ │
│  │                  │  │              │  │ BYPASSES ALL │ │
│  │  Used in:        │  │ Used in:     │  │ Used in:     │ │
│  │  LoginForm       │  │ API routes   │  │ Admin user   │ │
│  │  (auth only)     │  │ Server Acts  │  │ metadata     │ │
│  └─────────────────┘  └─────────────┘  │ updates      │ │
│                                         └──────────────┘ │
└──────────────────────────────────────────────────────────┘
```

> [!IMPORTANT]
> The **Admin Client** (service role key) bypasses ALL Row Level Security. It's used in [layout.tsx line 54](file:///c:/Sawantsites/x-tool/apps/web/app/layout.tsx#L54) to update user metadata. This is powerful but dangerous — if this key leaks, anyone can read/write ALL data.

---

## 4. Database Schema

### Complete Table Map

Your 16 migration files create and evolve this schema:

```mermaid
erDiagram
    auth_users ||--o{ avatars : "creates"
    auth_users ||--o{ tweets : "generates"
    auth_users ||--o{ ideas : "saves"
    auth_users ||--|| user_x_accounts : "connects"
    auth_users ||--o{ scheduled_posts : "schedules"
    auth_users ||--o{ feedback : "submits"
    auth_users ||--o{ board_items : "reports"
    auth_users ||--o{ board_item_votes : "votes on"
    avatars ||--o{ tweets : "styled by"
    board_items ||--o{ board_item_votes : "receives"
    
    auth_users {
        uuid id PK
        string email
        jsonb user_metadata
    }
    
    avatars {
        uuid id PK
        uuid user_id FK
        text name
        text description
        boolean is_predefined
        text_array niches
        timestamptz created_at
    }
    
    tweets {
        uuid id PK
        uuid user_id FK
        uuid avatar_id FK
        text content
        text niche
        text prompt
        text model_name
        timestamptz scheduled_at
        timestamptz posted_at
        text image_url
    }
    
    user_x_accounts {
        uuid id PK
        uuid user_id FK
        text x_user_id
        text x_username
        text access_token
        text refresh_token
        timestamptz expires_at
        integer post_count
        timestamptz last_post_reset
        text avatar_color
    }
    
    scheduled_posts {
        uuid id PK
        uuid user_id FK
        text content
        timestamptz scheduled_at
        text status
        text avatar_style
    }
    
    board_items {
        uuid id PK
        uuid user_id FK
        text title
        text description
        text type
        text status
        text priority
        integer score
    }
    
    board_item_votes {
        uuid item_id FK
        uuid user_id FK
        integer vote_value
    }
    
    feedback {
        uuid id PK
        uuid user_id FK
        text feedback_text
        integer rating
        text category
    }
    
    cache {
        text prompt_hash PK
        text model
        jsonb response
        timestamptz expires_at
    }
    
    api_logs {
        uuid id PK
        text model
        text status
        text prompt
        text response
        text error
    }
    
    post_analytics {
        uuid id PK
        text post_id
        integer likes
        integer retweets
        integer impressions
    }
```

### Table-by-Table Explanation

| Table | Rows Created By | Purpose | Key Fields |
|---|---|---|---|
| `auth.users` | Supabase Auth (auto) | User accounts | email, user_metadata (avatar_color) |
| `avatars` | User creates in UI | Writing style personas ("Elon Musk", "Naval") | name, description, niches |
| `tweets` | AI generation + save | All saved/generated tweets | content, prompt, model_name, avatar_id |
| `ideas` | User saves ideas | Idea bank for future tweets | content, niche |
| `user_x_accounts` | X OAuth callback | Linked Twitter accounts | access_token, refresh_token, post_count |
| `scheduled_posts` | User schedules | Future tweet queue | content, scheduled_at, status |
| `feedback` | User submits | App satisfaction ratings | feedback_text, rating (1-5) |
| `board_items` | User reports | Bug reports + feature requests | title, description, type (bug/feedback), score |
| `board_item_votes` | User votes | Upvote/downvote system | vote_value (+1 or -1) |
| `cache` | Auto (generation) | Avoids re-generating same prompts | prompt_hash (SHA-256), response, expires_at (5 min TTL) |
| `api_logs` | Auto (generation) | Debugging — every AI call logged | model, status, prompt, response/error |
| `post_analytics` | Mocked data | Tweet performance stats | likes, retweets, impressions |

---

## 5. Request Lifecycles

### Lifecycle 1: User Generates a Tweet

This is the **core flow** of your entire app. Let's trace it click by click:

```mermaid
sequenceDiagram
    actor U as User
    participant TC as TweetComposer
    participant DB as Dashboard
    participant API as /api/generate-tweet
    participant AIG as ai-generation.ts
    participant SB as Supabase (cache)
    participant OR as OpenRouter API
    participant EP as EditableTweetPreview

    U->>TC: Types prompt + selects avatar/model
    U->>TC: Clicks "Generate" (or Ctrl+Enter)
    TC->>DB: Calls onGenerateTweet(avatar, niche, prompt, model, ...)
    DB->>DB: setLoading(true), setGeneratedResult(null)
    DB->>API: POST /api/generate-tweet {avatar, niche, prompt, model, taskType}
    
    API->>AIG: generateWithFallback({prompt, avatar, niche, model, ...})
    AIG->>AIG: Hash prompt → SHA-256
    AIG->>SB: Check cache — SELECT WHERE prompt_hash = ?
    
    alt Cache HIT (not expired)
        SB-->>AIG: Return cached response
        AIG-->>API: Return {tweet, model, fromCache: true}
    else Cache MISS
        AIG->>OR: POST openrouter.ai/api/v1/chat/completions
        Note over OR: Tries primary model first
        
        alt Primary model succeeds
            OR-->>AIG: 200 OK + generated content
        else Primary fails (404/429/500)
            AIG->>OR: Try fallback model #2
            OR-->>AIG: 200 OK (hopefully)
        end
        
        AIG->>AIG: processTweetContent() — strip markdown, hashtags, dashes
        AIG->>SB: Cache response (5 min TTL) + Log to api_logs
        AIG-->>API: Return {tweet, model}
    end
    
    API-->>DB: 200 OK {tweet: "Generated text..."}
    DB->>DB: setGeneratedResult(data.tweet)
    DB->>EP: Pass generatedResult as prop
    EP->>EP: Render tweet in Twitter-style card
    U->>EP: Sees the generated tweet!
```

**What happens inside `processTweetContent()`:**

```typescript
function processTweetContent(content: string): string {
  let tweet = content.trim();
  tweet = tweet.replace(/\*\*/g, "");        // Remove **bold** markdown
  tweet = tweet.replace(/#\w+/g, "").trim(); // Remove #hashtags
  tweet = tweet.replace(/--+/g, ",");        // Replace -- dashes with commas
  tweet = tweet.replace(/;/g, ",");          // Replace semicolons with commas
  tweet = tweet.replace(/-/g, " ");          // Replace single dashes with spaces
  return tweet.substring(0, 280);            // Enforce 280 char limit
}
```

This is **post-processing** — even though your system prompt tells the AI "no hashtags, no dashes," AI models don't always listen. So you clean it up programmatically as a safety net.

---

### Lifecycle 2: User Logs In

```mermaid
sequenceDiagram
    actor U as User
    participant LF as LoginForm
    participant SB as Supabase Auth
    participant MW as Middleware (proxy.ts)
    participant LY as Layout.tsx
    participant DB as Dashboard

    U->>LF: Enters email + password
    U->>LF: Clicks "Login"
    LF->>SB: supabase.auth.signInWithPassword({email, password})
    
    alt Valid credentials
        SB-->>LF: session + user object
        SB->>SB: Sets auth cookies automatically
        LF->>LF: router.push("/dashboard")
        LF->>LF: toast.success("Logged in!")
    else Invalid
        SB-->>LF: error object
        LF->>LF: toast.error(error.message)
    end

    Note over U,DB: On next page load...
    
    U->>MW: GET /dashboard
    MW->>MW: updateSession(request) — reads cookies
    MW->>SB: supabase.auth.getUser() — validates session
    
    alt Has valid session
        MW-->>LY: Allow request through
        LY->>SB: Fetch user data, avatar color, X username
        LY->>DB: Render dashboard with user data
    else No session
        MW-->>U: 302 Redirect → /auth/login?callbackUrl=/dashboard
    end
```

---

### Lifecycle 3: X/Twitter OAuth 2.0 (PKCE Flow)

This is the most complex auth flow in your app:

```mermaid
sequenceDiagram
    actor U as User
    participant App as x-tool
    participant XAuth as x.com OAuth Server
    participant CB as /api/auth/callback/twitter
    participant SB as Supabase

    U->>App: Clicks "Sign in with X"
    App->>App: Generate PKCE challenge (code_verifier + code_challenge)
    App->>App: Generate random state token
    App->>App: Store state + code_verifier in HTTP-only cookies (15 min)
    App->>XAuth: Redirect to x.com/i/oauth2/authorize?<br/>client_id=...&redirect_uri=...&<br/>scope=tweet.read+tweet.write+users.read+offline.access&<br/>code_challenge=...&code_challenge_method=S256&state=...
    
    U->>XAuth: Reviews permissions, clicks "Authorize"
    XAuth->>CB: Redirect to /api/auth/callback/twitter?code=...&state=...
    
    CB->>CB: Verify state matches cookie (CSRF protection)
    CB->>CB: Read code_verifier from cookie
    CB->>XAuth: Exchange code + code_verifier for access_token + refresh_token
    XAuth-->>CB: {access_token, refresh_token, expires_in}
    
    CB->>XAuth: GET /2/users/me — fetch username, user ID
    CB->>SB: UPSERT user_x_accounts with tokens + username
    CB->>U: Redirect to /dashboard
```

**Why PKCE?** Without PKCE, someone could intercept the authorization code during the redirect and steal it. PKCE adds a secret (code_verifier) that only your app knows, making the code useless to interceptors.

**Scopes your app requests:**

| Scope | Permission | Why You Need It |
|---|---|---|
| `tweet.read` | Read user's tweets | Show latest tweets in dashboard |
| `tweet.write` | Post tweets on their behalf | The core feature |
| `users.read` | Read user profile | Get username for display |
| `offline.access` | Get refresh token | Keep the connection alive when access token expires |
| `like.read` / `like.write` | Read and create likes | Future feature (not actively used) |

---

### Lifecycle 4: Posting a Tweet to X

```mermaid
sequenceDiagram
    actor U as User
    participant EP as EditableTweetPreview
    participant CM as ConfirmationModal
    participant API as /api/tweet/post
    participant XA as x.actions.ts
    participant TA as tweet.actions.ts
    participant XApi as Twitter API v2
    participant SB as Supabase

    U->>EP: Clicks "Post" button
    EP->>CM: Opens confirmation modal
    U->>CM: Clicks "Confirm Post"
    CM->>EP: handlePostTweet() called
    
    alt Single Tweet
        EP->>API: POST /api/tweet/post {content}
        API->>TA: postTweetNow(content)
    else Thread
        EP->>TA: postTweetThread(tweets[]) — Server Action
    end
    
    TA->>SB: Get user session
    TA->>SB: Get user_x_accounts {post_count, last_post_reset}
    
    alt Monthly limit check
        Note over TA: Max 15 posts/month
        TA->>TA: If post_count >= 15, return error
    end
    
    TA->>XA: getXClient() — get authenticated Twitter client
    XA->>SB: Read access_token, refresh_token, expires_at
    
    alt Token expired
        XA->>XApi: Refresh OAuth token
        XApi-->>XA: New access_token + refresh_token
        XA->>SB: Update stored tokens
    end
    
    XA-->>TA: TwitterApi client (authenticated)
    TA->>XApi: client.v2.tweet(content) or client.v2.tweetThread(tweets)
    XApi-->>TA: Success — tweet posted!
    TA->>SB: Increment post_count
    TA-->>EP: {success: true}
    EP->>EP: toast.success("Tweet posted!")
```

> [!WARNING]
> **Monthly post limit: 15 posts**. This is enforced in [tweet.actions.ts line 59](file:///c:/Sawantsites/x-tool/apps/web/server/actions/tweet.actions.ts#L59). The counter resets when the month changes. For threads, each tweet in the thread counts as a separate post. So a 5-tweet thread uses 5 of 15.

---

### Lifecycle 5: Scheduled Tweet Cron Job

```mermaid
sequenceDiagram
    participant VC as Vercel Cron
    participant API as /api/cron/post-scheduled
    participant TA as tweet.actions.ts
    participant SB as Supabase
    participant XA as x.actions.ts
    participant XApi as Twitter API

    Note over VC: Every day at midnight UTC (0 0 * * *)
    VC->>API: GET /api/cron/post-scheduled
    API->>API: Verify CRON_SECRET header
    API->>TA: processScheduledTweets()
    TA->>SB: SELECT * FROM scheduled_posts<br/>WHERE status = 'scheduled'<br/>AND scheduled_at <= NOW()
    
    loop For each due post
        TA->>XA: getXClientForUser(post.user_id)
        XA->>SB: Get that user's X tokens
        XA-->>TA: Authenticated client for that user
        TA->>XApi: client.v2.tweet(post.content)
        
        alt Success
            TA->>SB: UPDATE status = 'posted'
        else Failure
            TA->>SB: UPDATE status = 'failed'
        end
    end
```

---

## 6. Component Breakdown

### EditableTweetPreview — The Biggest Component (541 lines)

This is practically a mini-app inside your app. Here's what it contains:

```
EditableTweetPreview.tsx (541 lines)
├── CharacterCount component (45 lines)
│   └── SVG circular progress indicator
│   └── Color changes: blue → yellow (85%) → red (95%)
│
├── TwitterAction component (12 lines)
│   └── Reusable icon button (like, retweet, reply, share)
│
├── EditableTweetCard component (112 lines)
│   └── Avatar with gradient background
│   └── Username + handle display
│   └── Click-to-edit content area
│   └── Thread connection lines (vertical bars)
│   └── Inline editing with Save/Cancel
│   └── Fake Twitter engagement counts (random)
│
└── EditableTweetPreview (main, 283 lines)
    ├── States: editableContent, isSaving, isPosting, isModalOpen
    ├── Loading state: shimmer skeleton animation
    ├── Empty state: "Ready to create" prompt
    ├── Single tweet rendering
    ├── Thread rendering (map over array)
    ├── Save button → POST /api/save-tweet
    ├── Post button → opens ConfirmationModal → postTweetThread or POST /api/tweet/post
    └── Regenerate button → onRegenerate callback
```

---

### TweetComposer — The Input Form (358 lines)

```
TweetComposer.tsx (358 lines)
├── States: prompt, niche, taskType, threadLength, narrativeArc, selectedModel, toneStyle, showAdvanced
│
├── useEffect: Model validation (fetches /api/models, resets if invalid)
├── useEffect: Persists showAdvanced to localStorage
├── useEffect: Ctrl+Enter keyboard shortcut
├── useCallback: handleGenerateTweet (memoized)
│
├── UI Sections:
│   ├── Header with gear icon toggle
│   ├── Textarea (prompt input, 280 or 2000 char max)
│   ├── Essential Controls (4-column grid):
│   │   ├── Avatar/Style selector
│   │   ├── Niche/Category selector (7 options)
│   │   ├── Tweet/Thread toggle switch
│   │   └── Generate button with loading state
│   ├── Thread Length slider (2-15, only when thread mode)
│   └── Advanced Options (collapsible with animation):
│       ├── Tone & Style selector (6 options)
│       ├── Narrative Style selector (8 options, thread only)
│       └── Quick Stats bar (word count, type, style)
```

---

## 7. Security Analysis

### Layer 1: Middleware (Edge)

[proxy.ts](file:///c:/Sawantsites/x-tool/apps/web/proxy.ts) runs **before every page request**:

```
Request comes in
     │
     ├── Is it /api/auth/*?  → Allow through (auth endpoints always open)
     │
     ├── Is it /auth/login or /auth/sign-up?
     │   ├── User logged in?  → Redirect to /dashboard (no need to login again)
     │   └── Not logged in?   → Allow through
     │
     ├── Is it / or /privacy-policy or /terms-of-service?
     │   └── Allow through (public pages)
     │
     └── Everything else (/dashboard, /saved, /analytics, etc.)
         ├── User logged in?  → Allow through
         └── Not logged in?   → Redirect to /auth/login?callbackUrl=...
```

### Layer 2: Row Level Security (RLS)

Every table has RLS enabled. Here's the policy matrix:

| Table | SELECT | INSERT | UPDATE | DELETE |
|---|---|---|---|---|
| `avatars` | ✅ Anyone | Own only | Own only | Own only |
| `tweets` | Own only | Own only | Own only | Own only |
| `ideas` | Own only | Own only | Own only | Own only |
| `user_x_accounts` | Own only | Own only | Own only | Own only |
| `scheduled_posts` | Own only | Own only | Own only | Own only |
| `feedback` | Own only | Own only | Own only | Own only |
| `board_items` | ✅ Anyone | ✅ Authenticated | Superadmin only | Superadmin only |
| `board_item_votes` | ✅ Authenticated | ✅ Authenticated | N/A | Own only |
| `post_analytics` | ✅ Anyone | N/A | N/A | N/A |

> [!CAUTION]
> **Avatars have public SELECT** (line 45-48 of migration 0000). This means ANY authenticated user can see ALL avatars from ALL users. This is intentional (predefined styles are shared), but custom user avatars are also visible. You may want to add a filter.

### Layer 3: API-Level Checks

Every server action starts with:
```typescript
const supabase = await createClient();
const { data: { user } } = await supabase.auth.getUser();
if (!user) {
  return { error: "You must be logged in..." };
}
```

This is defense-in-depth — even if middleware fails, server actions also check auth.

### Layer 4: OAuth Cookie Security

```typescript
cookieStore.set("x_oauth_state", state, {
  path: "/",
  maxAge: 60 * 15,      // 15 minutes — expires quickly
  httpOnly: true,        // JavaScript can't read this cookie
  secure: process.env.NODE_ENV === "production",  // HTTPS only in production
});
```

---

## 8. Code Quality Observations + Improvement Suggestions

### ✅ Things You Did Well

| What | Where | Why It's Good |
|---|---|---|
| **AI Fallback Chain** | `ai-generation.ts` | If model A fails, it tries B, C, D... — production-grade resilience |
| **Response Caching** | `cache` table with SHA-256 hash + TTL | Avoids wasting AI API calls for same prompt |
| **API Logging** | `api_logs` table | Every AI call is logged — essential for debugging |
| **Zod Schemas** | `lib/zod.ts` (225 lines) | Runtime validation for all data shapes |
| **PKCE OAuth** | `x.actions.ts` | Industry-standard secure OAuth — not the easy but insecure version |
| **Token Refresh** | `getXClientForUser()` | Automatically refreshes expired X tokens — users don't get logged out |
| **Post Rate Limiting** | 15 posts/month | Prevents API abuse on the free X API tier |
| **SQL Migrations** | 16 migration files | Schema changes are versioned and reproducible |
| **Monorepo Shared Packages** | `packages/api-client`, `packages/shared` | Code reuse between web app and extension |

### ⚠️ Things to Improve

| Issue | Where | Why It Matters | Suggested Fix |
|---|---|---|---|
| **Stray `x` on line 99** | [zod.ts:99](file:///c:/Sawantsites/x-tool/apps/web/lib/zod.ts#L99) | `z.array(z.string()).optional(),x` — The `x` will cause a compilation error | Remove the `x` |
| **Trailing `//` comment** | [Dashboard.tsx:6](file:///c:/Sawantsites/x-tool/apps/web/components/dashboard/Dashboard.tsx#L6) | `import { toast } from "sonner";//` — dangling empty comment | Remove the `//` |
| **Duplicated system prompt** | `openrouter.ts` + `zai.ts` + `ai-generation.ts` | The same 20-line prompt template exists in 3 files | Extract to a shared `prompts.ts` utility |
| **Duplicated `processTweetContent()`** | `openrouter.ts` + `zai.ts` + `ai-generation.ts` | Same function copy-pasted 3 times | Extract to `lib/tweet-utils.ts` |
| **`any` types** | `ai-generation.ts` lines 71, 153, 172, 197 | `body: any`, `supabase: any` — defeats TypeScript safety | Use proper types from Supabase/Zod |
| **Random engagement counts** | [EditableTweetPreview.tsx:230](file:///c:/Sawantsites/x-tool/apps/web/components/EditableTweetPreview.tsx#L230) | `Math.floor(Math.random() * 50)` changes on every render | Use `useMemo` or static values |
| **No error boundary** | Entire app | If any component crashes, the whole page goes white | Add React Error Boundaries |
| **No loading page** | Dashboard | Server component fetches user data, no skeleton during load | Add `loading.tsx` files |
| **Hardcoded model in Dashboard** | [Dashboard.tsx:21](file:///c:/Sawantsites/x-tool/apps/web/components/dashboard/Dashboard.tsx#L21) | `useState("moonshotai/kimi-k2:free")` — this model isn't in your models.ts config! | Use `aiModels[0].id` or sync with config |
| **Thread prompt path issue** | [openrouter.ts:40](file:///c:/Sawantsites/x-tool/apps/web/lib/providers/openrouter.ts#L40) | `path.join(process.cwd(), "src/config/system_prompt.txt")` — but your file is at `config/system_prompt.txt` (no `src/`) | Fix path or add fallback (you have one, but it's silent) |

---

### 📊 Codebase Statistics Summary

| Metric | Value |
|---|---|
| Total source files | 142 |
| Total code size | 401.6 KB |
| React components | 26 + subcomponents |
| API routes | 10 |
| Server actions | 6 files, ~15 functions |
| Database tables | 10+ (across 16 migrations) |
| AI models configured | 8 |
| AI providers | 2 (OpenRouter active, Z.ai disabled) |
| Auth methods | 3 (email/password, X OAuth, extension OAuth) |
| App router pages | 13+ |
| Zod schemas | 15 |
| Custom CSS variables | 90+ |
| Total breakpoints | 7 |

---

### 🗺️ Complete File Map

```
x-tool/
├── .env                          ← API keys, DB URLs (NEVER commit this!)
├── package.json                  ← Root — workspace scripts
├── pnpm-workspace.yaml           ← Declares apps/* and packages/* as workspace members
├── tsconfig.base.json            ← Shared TypeScript config
│
├── apps/
│   ├── web/                      ← THE MAIN APP (Next.js 16)
│   │   ├── app/                  ← Next.js App Router
│   │   │   ├── layout.tsx        ← Root layout (Server — fetches user, renders navbar)
│   │   │   ├── (landing)/        ← Landing/marketing page
│   │   │   ├── dashboard/        ← Main feature page
│   │   │   ├── auth/             ← Login, signup, forgot password, OAuth callback
│   │   │   ├── analytics/        ← Tweet performance stats
│   │   │   ├── avatar/           ← Manage writing style personas
│   │   │   ├── calendar/         ← Schedule tweets
│   │   │   ├── saved/            ← Saved tweets
│   │   │   ├── feedback/         ← Submit feedback
│   │   │   ├── feedback-board/   ← Public bug/feedback board
│   │   │   ├── privacy-policy/   ← Legal page
│   │   │   ├── terms-of-service/ ← Legal page
│   │   │   ├── offline/          ← PWA offline fallback
│   │   │   └── api/              ← Backend REST endpoints
│   │   │       ├── generate-tweet/   ← POST — AI tweet generation
│   │   │       ├── generate-stream/  ← POST — Streaming generation
│   │   │       ├── save-tweet/       ← POST — Save to Supabase
│   │   │       ├── tweet/            ← POST — Post to X/Twitter
│   │   │       ├── models/           ← GET — Available AI models
│   │   │       ├── auth/             ← OAuth callbacks
│   │   │       ├── analytics/        ← GET — Analytics data
│   │   │       ├── calendar/         ← GET — Calendar data
│   │   │       ├── feedback/         ← POST — Submit feedback
│   │   │       └── cron/             ← GET — Scheduled tweet processing
│   │   │
│   │   ├── components/           ← All React components
│   │   │   ├── dashboard/        ← Dashboard-specific components
│   │   │   ├── ui/               ← Radix UI primitives (shadcn/ui)
│   │   │   ├── TweetComposer.tsx ← Input form (358 lines)
│   │   │   ├── EditableTweetPreview.tsx ← Preview with editing (541 lines)
│   │   │   ├── LoginForm.tsx     ← Email + X OAuth login
│   │   │   ├── SignUpForm.tsx    ← Registration form
│   │   │   ├── Navbar.tsx        ← Top navigation bar
│   │   │   └── ... (26 total)
│   │   │
│   │   ├── server/actions/       ← Server Actions ("use server")
│   │   │   ├── tweet.actions.ts  ← Generate, post, schedule tweets
│   │   │   ├── x.actions.ts      ← Twitter OAuth, API calls
│   │   │   ├── avatar.actions.ts ← CRUD for writing personas
│   │   │   ├── analytics.actions.ts ← Fetch analytics/calendar data
│   │   │   ├── board.actions.ts  ← Feedback board operations
│   │   │   └── feedback.actions.ts ← Submit feedback
│   │   │
│   │   ├── lib/                  ← Core utilities
│   │   │   ├── ai-generation.ts  ← AI orchestration + fallback chain (371 lines)
│   │   │   ├── providers/
│   │   │   │   ├── openrouter.ts ← OpenRouter API integration (150 lines)
│   │   │   │   └── zai.ts       ← Z.ai API integration (213 lines, disabled)
│   │   │   ├── supabase/
│   │   │   │   ├── client.ts    ← Browser Supabase client
│   │   │   │   ├── server.ts    ← Server Supabase client + Admin client
│   │   │   │   └── middleware.ts ← Session management for middleware
│   │   │   ├── zod.ts           ← All validation schemas (225 lines)
│   │   │   ├── utils.ts         ← cn() utility for merging classes
│   │   │   └── geturl.ts        ← URL resolver for dev/prod
│   │   │
│   │   ├── config/
│   │   │   ├── models.ts        ← AI model definitions (8 models)
│   │   │   └── system_prompt.txt ← Thread generation prompt template
│   │   │
│   │   ├── styles/
│   │   │   └── globals.css      ← Design system (289 lines, 90+ CSS variables)
│   │   │
│   │   ├── supabase/migrations/ ← 16 SQL migration files
│   │   ├── proxy.ts             ← Middleware — auth gate
│   │   ├── routes.ts            ← Public/auth/protected route definitions
│   │   ├── next.config.ts       ← PWA, caching, Turbopack config
│   │   └── vercel.json          ← Cron job config (daily at midnight)
│   │
│   └── extension/               ← CHROME EXTENSION (Vite + CRXJS)
│       ├── src/
│       │   ├── background/
│       │   │   └── service-worker.ts  ← Background listener (17KB — biggest file!)
│       │   ├── content/
│       │   │   ├── twitter-tracker.ts ← Injects into twitter.com (9KB)
│       │   │   └── auth-bridge.ts     ← Syncs auth between web ↔ extension
│       │   └── sidepanel/
│       │       ├── SidePanelApp.tsx    ← Extension UI
│       │       ├── components/        ← Extension-specific components
│       │       ├── styles.css         ← Extension styling
│       │       └── index.html         ← Extension entry point
│       └── vite.config.ts             ← CRXJS plugin for Chrome extension build
│
└── packages/                     ← SHARED CODE
    ├── api-client/               ← Shared API call functions
    └── shared/                   ← Shared types, constants
```

---

> [!TIP]
> **How to use this document:** Bookmark it. Whenever you're confused about how a feature works, search for its lifecycle diagram above. Whenever you're asked "what does your project use?" in an interview, reference the technology table in Part 3. Whenever you need to debug an issue, trace the request lifecycle step by step.
