# Next.js Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering Next.js for production-ready applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [App Router & Server Components](#app-router--server-components)
3. [Performance Optimization](#performance-optimization)
4. [Data Fetching & Caching](#data-fetching--caching)
5. [Security Best Practices](#security-best-practices)
6. [Deployment Strategies](#deployment-strategies)
7. [Advanced Patterns](#advanced-patterns)
8. [Testing & Quality Assurance](#testing--quality-assurance)
9. [Monitoring & Analytics](#monitoring--analytics)
10. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### Essential Technologies

- **TypeScript** - Type safety and improved maintainability
- **React 18+** - Latest React features including Server Components
- **Node.js** - Runtime environment for server-side execution
- **Git & GitHub** - Version control and collaboration

### Project Structure Best Practices

```
/app                    # App Router (Next.js 13+)
  /api                  # API routes
  /[feature]            # Feature-based organization
    /components         # Feature-specific components
    /actions            # Server Actions
    page.tsx            # Route page
    layout.tsx          # Route layout
    loading.tsx         # Loading UI
    error.tsx           # Error handling
/components             # Shared components
  /ui                   # UI primitives
  /features             # Feature components
/lib                    # Utility functions & configurations
/public                 # Static assets
/styles                 # Global styles
```

### Configuration Files

- `next.config.js` - Next.js configuration
- `tsconfig.json` - TypeScript configuration
- `.env.local` - Environment variables (gitignored)
- `.env.example` - Environment variable template
- `.eslintrc.json` - ESLint rules
- `.prettierrc` - Code formatting rules

---

## App Router & Server Components

> [!IMPORTANT]
> The App Router with React Server Components (RSC) is the **default and recommended** approach for Next.js applications in 2026.

### Server Components (Default)

**Benefits:**
- Zero client-side JavaScript by default
- Direct database/API access
- Improved SEO and initial page load
- Reduced bundle size

**When to use:**
```tsx
// app/dashboard/page.tsx
// Server Component (default - no "use client")
async function DashboardPage() {
  // Direct database access
  const data = await db.query('SELECT * FROM users');
  
  return <div>{/* Render data */}</div>;
}
```

### Client Components

**When to use:**
- Browser APIs (localStorage, window)
- React hooks (useState, useEffect, useContext)
- Event handlers (onClick, onChange)
- Third-party libraries requiring browser environment

```tsx
// components/InteractiveButton.tsx
'use client'

import { useState } from 'react'

export function InteractiveButton() {
  const [count, setCount] = useState(0)
  
  return (
    <button onClick={() => setCount(count + 1)}>
      Clicked {count} times
    </button>
  )
}
```

### Composition Patterns

**Pattern 1: Server Component wrapping Client Component**
```tsx
// app/page.tsx (Server Component)
import { ClientComponent } from './ClientComponent'

async function Page() {
  const data = await fetchData()
  
  return (
    <div>
      <h1>Server-rendered content</h1>
      <ClientComponent initialData={data} />
    </div>
  )
}
```

**Pattern 2: Passing Server Components as props**
```tsx
// Client component accepting children
'use client'

export function ClientWrapper({ children }: { children: React.ReactNode }) {
  return <div className="interactive-wrapper">{children}</div>
}

// Server component using it
async function Page() {
  const data = await fetchData()
  
  return (
    <ClientWrapper>
      {/* This remains a Server Component */}
      <ServerDataDisplay data={data} />
    </ClientWrapper>
  )
}
```

---

## Performance Optimization

### 1. Image Optimization

> [!TIP]
> Always use the `next/image` component for automatic optimization.

```tsx
import Image from 'next/image'

export function OptimizedImage() {
  return (
    <Image
      src="/hero.jpg"
      alt="Hero image"
      width={1200}
      height={600}
      priority // For above-the-fold images
      placeholder="blur" // Blur-up effect
      blurDataURL="data:image/..." // Low-quality placeholder
      sizes="(max-width: 768px) 100vw, 50vw" // Responsive sizing
    />
  )
}
```

**Configuration:**
```js
// next.config.js
module.exports = {
  images: {
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
}
```

### 2. Font Optimization

```tsx
// app/layout.tsx
import { Inter, Roboto_Mono } from 'next/font/google'

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
})

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-roboto-mono',
})

export default function RootLayout({ children }) {
  return (
    <html lang="en" className={`${inter.variable} ${robotoMono.variable}`}>
      <body>{children}</body>
    </html>
  )
}
```

### 3. Code Splitting & Dynamic Imports

```tsx
import dynamic from 'next/dynamic'

// Lazy load heavy components
const HeavyChart = dynamic(() => import('./HeavyChart'), {
  loading: () => <p>Loading chart...</p>,
  ssr: false, // Disable SSR for client-only components
})

// Lazy load third-party libraries
const RichTextEditor = dynamic(
  () => import('react-quill').then((mod) => mod.default),
  { ssr: false }
)
```

### 4. Streaming & Suspense

```tsx
// app/dashboard/page.tsx
import { Suspense } from 'react'

export default function DashboardPage() {
  return (
    <div>
      <h1>Dashboard</h1>
      
      {/* Fast content renders immediately */}
      <QuickStats />
      
      {/* Slow content streams in when ready */}
      <Suspense fallback={<ChartSkeleton />}>
        <SlowChart />
      </Suspense>
      
      <Suspense fallback={<TableSkeleton />}>
        <SlowDataTable />
      </Suspense>
    </div>
  )
}

async function SlowChart() {
  const data = await fetchSlowData()
  return <Chart data={data} />
}
```

### 5. Bundle Analysis

```bash
# Install bundle analyzer
npm install @next/bundle-analyzer

# Add to next.config.js
const withBundleAnalyzer = require('@next/bundle-analyzer')({
  enabled: process.env.ANALYZE === 'true',
})

module.exports = withBundleAnalyzer({
  // your config
})

# Run analysis
ANALYZE=true npm run build
```

---

## Data Fetching & Caching

### Server-Side Data Fetching

**Automatic Request Deduplication:**
```tsx
// Multiple components can call the same fetch
// Next.js automatically deduplicates the request
async function UserProfile({ userId }: { userId: string }) {
  const user = await fetch(`/api/users/${userId}`).then(r => r.json())
  return <div>{user.name}</div>
}

async function UserPosts({ userId }: { userId: string }) {
  const user = await fetch(`/api/users/${userId}`).then(r => r.json())
  // Same request - only fetches once!
  return <div>{user.posts.length} posts</div>
}
```

### Caching Strategies

**1. Static Rendering (Default)**
```tsx
// Cached indefinitely at build time
async function StaticPage() {
  const data = await fetch('https://api.example.com/data')
  return <div>{/* render */}</div>
}
```

**2. Incremental Static Regeneration (ISR)**
```tsx
// Revalidate every 60 seconds
async function ISRPage() {
  const data = await fetch('https://api.example.com/data', {
    next: { revalidate: 60 }
  })
  return <div>{/* render */}</div>
}
```

**3. Dynamic Rendering**
```tsx
// Never cache - always fresh
async function DynamicPage() {
  const data = await fetch('https://api.example.com/data', {
    cache: 'no-store'
  })
  return <div>{/* render */}</div>
}
```

**4. On-Demand Revalidation**
```tsx
// app/api/revalidate/route.ts
import { revalidatePath, revalidateTag } from 'next/cache'

export async function POST(request: Request) {
  const { path, tag } = await request.json()
  
  if (path) {
    revalidatePath(path)
  }
  
  if (tag) {
    revalidateTag(tag)
  }
  
  return Response.json({ revalidated: true })
}

// Usage in data fetching
async function Page() {
  const data = await fetch('https://api.example.com/data', {
    next: { tags: ['products'] }
  })
  return <div>{/* render */}</div>
}
```

### React Cache for Non-Fetch Functions

```tsx
import { cache } from 'react'

// Memoize database queries
const getUser = cache(async (id: string) => {
  return await db.user.findUnique({ where: { id } })
})

// Multiple calls in the same request only execute once
async function UserProfile({ id }: { id: string }) {
  const user = await getUser(id)
  return <div>{user.name}</div>
}

async function UserSettings({ id }: { id: string }) {
  const user = await getUser(id) // Cached!
  return <div>{user.email}</div>
}
```

---

## Security Best Practices

> [!CAUTION]
> Security is critical for production applications. Follow these practices rigorously.

### 1. Environment Variables

```bash
# .env.local (never commit!)
DATABASE_URL="postgresql://..."
API_SECRET_KEY="secret123"
NEXT_PUBLIC_API_URL="https://api.example.com"
```

```tsx
// Server-side only (safe)
const dbUrl = process.env.DATABASE_URL

// Client-side accessible (use NEXT_PUBLIC_ prefix)
const apiUrl = process.env.NEXT_PUBLIC_API_URL
```

### 2. Server-Only Code Protection

```tsx
// lib/server-only-utils.ts
import 'server-only' // Throws error if imported in client

export async function getSecretData() {
  const secret = process.env.API_SECRET_KEY
  return await fetch(`https://api.example.com/secret`, {
    headers: { Authorization: `Bearer ${secret}` }
  })
}
```

### 3. Server Actions Security

```tsx
// app/actions.ts
'use server'

import { z } from 'zod'
import { auth } from '@/lib/auth'

const createPostSchema = z.object({
  title: z.string().min(1).max(100),
  content: z.string().min(1).max(5000),
})

export async function createPost(formData: FormData) {
  // 1. Authenticate
  const session = await auth()
  if (!session) {
    throw new Error('Unauthorized')
  }
  
  // 2. Validate input
  const rawData = {
    title: formData.get('title'),
    content: formData.get('content'),
  }
  
  const validatedData = createPostSchema.parse(rawData)
  
  // 3. Authorize
  if (!session.user.canCreatePost) {
    throw new Error('Forbidden')
  }
  
  // 4. Execute
  const post = await db.post.create({
    data: {
      ...validatedData,
      authorId: session.user.id,
    }
  })
  
  // 5. Revalidate
  revalidatePath('/posts')
  
  return { success: true, postId: post.id }
}
```

### 4. Content Security Policy (CSP)

```tsx
// middleware.ts
import { NextResponse } from 'next/server'

export function middleware(request: Request) {
  const nonce = Buffer.from(crypto.randomUUID()).toString('base64')
  
  const cspHeader = `
    default-src 'self';
    script-src 'self' 'nonce-${nonce}' 'strict-dynamic';
    style-src 'self' 'nonce-${nonce}';
    img-src 'self' blob: data:;
    font-src 'self';
    object-src 'none';
    base-uri 'self';
    form-action 'self';
    frame-ancestors 'none';
    upgrade-insecure-requests;
  `
  
  const response = NextResponse.next()
  response.headers.set('Content-Security-Policy', cspHeader.replace(/\s{2,}/g, ' ').trim())
  response.headers.set('X-Content-Type-Options', 'nosniff')
  response.headers.set('X-Frame-Options', 'DENY')
  response.headers.set('X-XSS-Protection', '1; mode=block')
  
  return response
}
```

### 5. Authentication & Authorization

**Using NextAuth.js (Auth.js):**
```tsx
// app/api/auth/[...nextauth]/route.ts
import NextAuth from 'next-auth'
import GoogleProvider from 'next-auth/providers/google'

export const authOptions = {
  providers: [
    GoogleProvider({
      clientId: process.env.GOOGLE_CLIENT_ID!,
      clientSecret: process.env.GOOGLE_CLIENT_SECRET!,
    }),
  ],
  callbacks: {
    async session({ session, token }) {
      session.user.id = token.sub
      return session
    },
  },
}

const handler = NextAuth(authOptions)
export { handler as GET, handler as POST }
```

**Protecting Routes:**
```tsx
// app/dashboard/page.tsx
import { redirect } from 'next/navigation'
import { getServerSession } from 'next-auth'
import { authOptions } from '@/app/api/auth/[...nextauth]/route'

export default async function DashboardPage() {
  const session = await getServerSession(authOptions)
  
  if (!session) {
    redirect('/login')
  }
  
  return <div>Protected Dashboard</div>
}
```

---

## Deployment Strategies

### 1. Vercel (Recommended)

**Zero-config deployment:**
```bash
# Install Vercel CLI
npm i -g vercel

# Deploy
vercel

# Production deployment
vercel --prod
```

**Benefits:**
- Automatic HTTPS
- Global CDN
- Edge Functions
- Preview deployments
- Analytics built-in
- Zero configuration

### 2. Docker Deployment

```dockerfile
# Dockerfile
FROM node:18-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

ENV NEXT_TELEMETRY_DISABLED 1

RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production
ENV NEXT_TELEMETRY_DISABLED 1

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

```yaml
# docker-compose.yml
version: '3.8'

services:
  nextjs:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DATABASE_URL=${DATABASE_URL}
      - NEXT_PUBLIC_API_URL=${NEXT_PUBLIC_API_URL}
    restart: unless-stopped
```

### 3. Node.js Server

```bash
# Build for production
npm run build

# Start production server
npm run start
```

**Custom server (if needed):**
```js
// server.js
const { createServer } = require('http')
const { parse } = require('url')
const next = require('next')

const dev = process.env.NODE_ENV !== 'production'
const hostname = 'localhost'
const port = process.env.PORT || 3000

const app = next({ dev, hostname, port })
const handle = app.getRequestHandler()

app.prepare().then(() => {
  createServer(async (req, res) => {
    const parsedUrl = parse(req.url, true)
    await handle(req, res, parsedUrl)
  }).listen(port, (err) => {
    if (err) throw err
    console.log(`> Ready on http://${hostname}:${port}`)
  })
})
```

### 4. Static Export

> [!WARNING]
> Static exports don't support Server Components, Server Actions, or dynamic routes with `generateStaticParams`.

```js
// next.config.js
module.exports = {
  output: 'export',
  images: {
    unoptimized: true, // Required for static export
  },
}
```

```bash
# Build static site
npm run build

# Output in /out directory
```

### 5. CI/CD Pipeline (GitHub Actions)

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
      - uses: actions/checkout@v3
      
      - name: Setup Node.js
        uses: actions/setup-node@v3
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linter
        run: npm run lint
      
      - name: Run tests
        run: npm run test
      
      - name: Build
        run: npm run build
        env:
          DATABASE_URL: ${{ secrets.DATABASE_URL }}
          NEXT_PUBLIC_API_URL: ${{ secrets.NEXT_PUBLIC_API_URL }}
      
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          vercel-args: '--prod'
```

---

## Advanced Patterns

### 1. Middleware for Edge Computing

```tsx
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  // A/B Testing
  const bucket = request.cookies.get('bucket')?.value || Math.random() < 0.5 ? 'a' : 'b'
  
  const response = NextResponse.next()
  response.cookies.set('bucket', bucket)
  
  // Geo-based redirects
  const country = request.geo?.country || 'US'
  if (country === 'CN' && !request.nextUrl.pathname.startsWith('/cn')) {
    return NextResponse.redirect(new URL('/cn', request.url))
  }
  
  // Authentication check
  const token = request.cookies.get('auth-token')
  if (!token && request.nextUrl.pathname.startsWith('/dashboard')) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  return response
}

export const config = {
  matcher: [
    '/((?!api|_next/static|_next/image|favicon.ico).*)',
  ],
}
```

### 2. Route Groups & Layouts

```
/app
  /(marketing)          # Route group (doesn't affect URL)
    /about
      page.tsx          # /about
    /pricing
      page.tsx          # /pricing
    layout.tsx          # Marketing layout
  /(dashboard)
    /analytics
      page.tsx          # /analytics
    /settings
      page.tsx          # /settings
    layout.tsx          # Dashboard layout
  layout.tsx            # Root layout
```

### 3. Parallel Routes & Intercepting Routes

```tsx
// app/@modal/(.)photo/[id]/page.tsx
// Intercepts /photo/[id] when navigating from same page
export default function PhotoModal({ params }: { params: { id: string } }) {
  return (
    <div className="modal">
      <Image src={`/photos/${params.id}.jpg`} />
    </div>
  )
}

// app/layout.tsx
export default function Layout({
  children,
  modal,
}: {
  children: React.ReactNode
  modal: React.ReactNode
}) {
  return (
    <>
      {children}
      {modal}
    </>
  )
}
```

### 4. Error Handling

```tsx
// app/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  useEffect(() => {
    // Log to error reporting service
    console.error(error)
  }, [error])

  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  )
}

// app/global-error.tsx (catches errors in root layout)
'use client'

export default function GlobalError({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <html>
      <body>
        <h2>Application Error</h2>
        <button onClick={() => reset()}>Try again</button>
      </body>
    </html>
  )
}
```

### 5. Metadata & SEO

```tsx
// app/layout.tsx
import type { Metadata } from 'next'

export const metadata: Metadata = {
  title: {
    default: 'My App',
    template: '%s | My App',
  },
  description: 'My awesome Next.js application',
  keywords: ['Next.js', 'React', 'TypeScript'],
  authors: [{ name: 'Your Name' }],
  openGraph: {
    title: 'My App',
    description: 'My awesome Next.js application',
    url: 'https://myapp.com',
    siteName: 'My App',
    images: [
      {
        url: 'https://myapp.com/og.png',
        width: 1200,
        height: 630,
      },
    ],
    locale: 'en_US',
    type: 'website',
  },
  twitter: {
    card: 'summary_large_image',
    title: 'My App',
    description: 'My awesome Next.js application',
    images: ['https://myapp.com/og.png'],
  },
  robots: {
    index: true,
    follow: true,
  },
}

// app/blog/[slug]/page.tsx
export async function generateMetadata({ params }): Promise<Metadata> {
  const post = await getPost(params.slug)
  
  return {
    title: post.title,
    description: post.excerpt,
    openGraph: {
      title: post.title,
      description: post.excerpt,
      images: [post.coverImage],
    },
  }
}
```

---

## Testing & Quality Assurance

### 1. Unit Testing (Jest + React Testing Library)

```tsx
// components/__tests__/Button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react'
import { Button } from '../Button'

describe('Button', () => {
  it('renders correctly', () => {
    render(<Button>Click me</Button>)
    expect(screen.getByText('Click me')).toBeInTheDocument()
  })
  
  it('calls onClick when clicked', () => {
    const handleClick = jest.fn()
    render(<Button onClick={handleClick}>Click me</Button>)
    
    fireEvent.click(screen.getByText('Click me'))
    expect(handleClick).toHaveBeenCalledTimes(1)
  })
})
```

### 2. E2E Testing (Playwright)

```typescript
// tests/e2e/login.spec.ts
import { test, expect } from '@playwright/test'

test('user can log in', async ({ page }) => {
  await page.goto('http://localhost:3000/login')
  
  await page.fill('input[name="email"]', 'user@example.com')
  await page.fill('input[name="password"]', 'password123')
  await page.click('button[type="submit"]')
  
  await expect(page).toHaveURL('http://localhost:3000/dashboard')
  await expect(page.locator('h1')).toContainText('Dashboard')
})
```

### 3. ESLint Configuration

```json
// .eslintrc.json
{
  "extends": [
    "next/core-web-vitals",
    "plugin:@typescript-eslint/recommended",
    "prettier"
  ],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn",
    "react/no-unescaped-entities": "off"
  }
}
```

### 4. Type Safety

```tsx
// types/index.ts
export interface User {
  id: string
  name: string
  email: string
  role: 'admin' | 'user'
}

export interface Post {
  id: string
  title: string
  content: string
  authorId: string
  createdAt: Date
  updatedAt: Date
}

// Use strict TypeScript
// tsconfig.json
{
  "compilerOptions": {
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  }
}
```

---

## Monitoring & Analytics

### 1. Vercel Analytics

```tsx
// app/layout.tsx
import { Analytics } from '@vercel/analytics/react'
import { SpeedInsights } from '@vercel/speed-insights/next'

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  )
}
```

### 2. Error Tracking (Sentry)

```tsx
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  tracesSampleRate: 1.0,
  environment: process.env.NODE_ENV,
})

// sentry.server.config.ts
import * as Sentry from '@sentry/nextjs'

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  tracesSampleRate: 1.0,
  environment: process.env.NODE_ENV,
})
```

### 3. Performance Monitoring

```tsx
// lib/performance.ts
export function reportWebVitals(metric: any) {
  switch (metric.name) {
    case 'FCP':
      // First Contentful Paint
      console.log('FCP:', metric.value)
      break
    case 'LCP':
      // Largest Contentful Paint
      console.log('LCP:', metric.value)
      break
    case 'CLS':
      // Cumulative Layout Shift
      console.log('CLS:', metric.value)
      break
    case 'FID':
      // First Input Delay
      console.log('FID:', metric.value)
      break
    case 'TTFB':
      // Time to First Byte
      console.log('TTFB:', metric.value)
      break
  }
  
  // Send to analytics
  if (window.gtag) {
    window.gtag('event', metric.name, {
      value: Math.round(metric.value),
      metric_id: metric.id,
      metric_value: metric.value,
      metric_delta: metric.delta,
    })
  }
}

// app/layout.tsx
import { reportWebVitals } from '@/lib/performance'

export { reportWebVitals }
```

---

## Production Checklist

### Pre-Deployment

- [ ] **Environment Variables**
  - [ ] All secrets in `.env.local` (not committed)
  - [ ] `.env.example` created for team reference
  - [ ] Production environment variables configured on hosting platform

- [ ] **Security**
  - [ ] CSP headers configured
  - [ ] Authentication implemented
  - [ ] Input validation on all forms
  - [ ] Server Actions properly secured
  - [ ] `server-only` package used for sensitive code

- [ ] **Performance**
  - [ ] Images optimized with `next/image`
  - [ ] Fonts optimized with `next/font`
  - [ ] Bundle size analyzed
  - [ ] Lighthouse score > 90
  - [ ] Core Web Vitals passing

- [ ] **Code Quality**
  - [ ] TypeScript strict mode enabled
  - [ ] ESLint passing with no errors
  - [ ] Prettier formatting applied
  - [ ] All tests passing
  - [ ] No console.logs in production code

- [ ] **SEO**
  - [ ] Metadata configured for all pages
  - [ ] Open Graph tags added
  - [ ] Sitemap generated
  - [ ] robots.txt configured
  - [ ] Structured data added where applicable

- [ ] **Accessibility**
  - [ ] ARIA labels on interactive elements
  - [ ] Keyboard navigation working
  - [ ] Color contrast ratios passing
  - [ ] Screen reader tested

### Post-Deployment

- [ ] **Monitoring**
  - [ ] Analytics tracking working
  - [ ] Error tracking configured (Sentry)
  - [ ] Performance monitoring active
  - [ ] Uptime monitoring setup

- [ ] **Testing**
  - [ ] Production smoke tests passed
  - [ ] Critical user flows tested
  - [ ] Mobile responsiveness verified
  - [ ] Cross-browser testing completed

- [ ] **Documentation**
  - [ ] README.md updated
  - [ ] API documentation current
  - [ ] Deployment process documented
  - [ ] Environment setup guide created

---

## Additional Resources

### Official Documentation
- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs)

### Learning Platforms
- [Next.js Learn Course](https://nextjs.org/learn)
- [Vercel Templates](https://vercel.com/templates)
- [Next.js Examples](https://github.com/vercel/next.js/tree/canary/examples)

### Community
- [Next.js Discord](https://nextjs.org/discord)
- [Next.js GitHub Discussions](https://github.com/vercel/next.js/discussions)
- [r/nextjs on Reddit](https://reddit.com/r/nextjs)

---

## Version History

- **v1.0** (January 2026) - Initial production-level skills guide
  - App Router focus
  - React Server Components patterns
  - Production deployment strategies
  - Security best practices
  - Performance optimization techniques

---

> **Note:** This guide is based on Next.js 14+ with the App Router. Always refer to the [official documentation](https://nextjs.org/docs) for the most up-to-date information.
