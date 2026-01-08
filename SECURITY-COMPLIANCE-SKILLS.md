# Security & Compliance Production-Level Skills Guide

> **Last Updated:** January 2026  
> Essential security and compliance for enterprise-ready AI SaaS

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [Authentication & Authorization](#authentication--authorization)
3. [Data Privacy & GDPR](#data-privacy--gdpr)
4. [API Security](#api-security)
5. [SOC 2 Compliance](#soc-2-compliance)
6. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### Why Security & Compliance?

**Critical for AI SaaS:**
- Handling sensitive user data
- AI outputs can leak training data
- Enterprise customers require SOC 2
- GDPR compliance for EU users
- API security (rate limiting critical for AI costs)

---

## Authentication & Authorization

### JWT Best Practices

```typescript
// lib/auth.ts
import jwt from 'jsonwebtoken'

export function generateToken(userId: string) {
  return jwt.sign(
    { userId },
    process.env.JWT_SECRET!,
    { expiresIn: '7d' }
  )
}

export function verifyToken(token: string) {
  try {
    return jwt.verify(token, process.env.JWT_SECRET!)
  } catch (error) {
    return null
  }
}
```

### Middleware Protection

```typescript
// middleware.ts
import { NextResponse } from 'next/server'
import type { NextRequest } from 'next/server'

export function middleware(request: NextRequest) {
  const token = request.cookies.get('auth-token')?.value
  
  if (!token) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  const user = verifyToken(token)
  if (!user) {
    return NextResponse.redirect(new URL('/login', request.url))
  }
  
  return NextResponse.next()
}

export const config = {
  matcher: ['/dashboard/:path*', '/api/:path*'],
}
```

### Row-Level Security (RLS)

```sql
-- Enable RLS on tables
ALTER TABLE documents ENABLE ROW LEVEL SECURITY;

-- Users can only see their own documents
CREATE POLICY "Users can view own documents"
ON documents FOR SELECT
USING (auth.uid() = user_id);

-- Users can only insert their own documents
CREATE POLICY "Users can insert own documents"
ON documents FOR INSERT
WITH CHECK (auth.uid() = user_id);
```

---

## Data Privacy & GDPR

### Data Minimization

```typescript
// Only collect what you need
interface UserData {
  id: string
  email: string
  name: string
  // ❌ Don't collect: SSN, address, phone (unless needed)
}
```

### User Data Export

```typescript
// app/api/user/export/route.ts
export async function GET(req: Request) {
  const userId = req.headers.get('user-id')!
  
  // Collect all user data
  const [profile, documents, queries, usage] = await Promise.all([
    supabase.from('users').select('*').eq('id', userId).single(),
    supabase.from('documents').select('*').eq('user_id', userId),
    supabase.from('ai_queries').select('*').eq('user_id', userId),
    supabase.from('ai_usage').select('*').eq('user_id', userId),
  ])
  
  return Response.json({
    profile: profile.data,
    documents: documents.data,
    queries: queries.data,
    usage: usage.data,
  })
}
```

### User Data Deletion

```typescript
// app/api/user/delete/route.ts
export async function DELETE(req: Request) {
  const userId = req.headers.get('user-id')!
  
  // Delete all user data (GDPR right to be forgotten)
  await Promise.all([
    supabase.from('documents').delete().eq('user_id', userId),
    supabase.from('ai_queries').delete().eq('user_id', userId),
    supabase.from('ai_usage').delete().eq('user_id', userId),
    supabase.from('users').delete().eq('id', userId),
  ])
  
  return Response.json({ success: true })
}
```

### Cookie Consent

```typescript
// components/cookie-consent.tsx
'use client'

import { useState, useEffect } from 'react'

export function CookieConsent() {
  const [show, setShow] = useState(false)
  
  useEffect(() => {
    const consent = localStorage.getItem('cookie-consent')
    if (!consent) setShow(true)
  }, [])
  
  const accept = () => {
    localStorage.setItem('cookie-consent', 'accepted')
    setShow(false)
    // Enable analytics
    posthog.opt_in_capturing()
  }
  
  if (!show) return null
  
  return (
    <div className="fixed bottom-0 left-0 right-0 bg-black text-white p-4">
      <p>We use cookies to improve your experience.</p>
      <button onClick={accept}>Accept</button>
    </div>
  )
}
```

---

## API Security

### Rate Limiting

```typescript
// lib/rate-limit.ts
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'), // 10 requests per minute
})

export async function checkRateLimit(userId: string) {
  const { success, limit, remaining, reset } = await ratelimit.limit(userId)
  
  if (!success) {
    throw new Error('Rate limit exceeded')
  }
  
  return { remaining, reset }
}
```

### API Key Management

```typescript
// Generate API key
import crypto from 'crypto'

export function generateApiKey() {
  return `sk_${crypto.randomBytes(32).toString('hex')}`
}

// Verify API key
export async function verifyApiKey(apiKey: string) {
  const { data } = await supabase
    .from('api_keys')
    .select('*')
    .eq('key', apiKey)
    .eq('active', true)
    .single()
  
  return data
}
```

### Input Validation

```typescript
// lib/validation.ts
import { z } from 'zod'

export const createDocumentSchema = z.object({
  title: z.string().min(1).max(200),
  content: z.string().min(1).max(100000),
  userId: z.string().uuid(),
})

// Usage
export async function POST(req: Request) {
  const body = await req.json()
  
  const validated = createDocumentSchema.parse(body)
  
  // Safe to use validated data
  await createDocument(validated)
}
```

### Prompt Injection Protection

```typescript
// Sanitize user input before sending to AI
function sanitizePrompt(userInput: string) {
  // Remove potential injection attempts
  return userInput
    .replace(/ignore previous instructions/gi, '')
    .replace(/system:/gi, '')
    .replace(/assistant:/gi, '')
    .slice(0, 2000) // Limit length
}
```

---

## SOC 2 Compliance

### Audit Logging

```typescript
// lib/audit-log.ts
export async function logAuditEvent(event: {
  userId: string
  action: string
  resource: string
  metadata?: Record<string, any>
}) {
  await supabase.from('audit_logs').insert({
    user_id: event.userId,
    action: event.action,
    resource: event.resource,
    metadata: event.metadata,
    ip_address: req.headers.get('x-forwarded-for'),
    user_agent: req.headers.get('user-agent'),
    timestamp: new Date().toISOString(),
  })
}

// Usage
await logAuditEvent({
  userId: 'user_123',
  action: 'document.delete',
  resource: 'doc_456',
})
```

### Data Encryption

```typescript
// Encrypt sensitive data at rest
import crypto from 'crypto'

const algorithm = 'aes-256-gcm'
const key = Buffer.from(process.env.ENCRYPTION_KEY!, 'hex')

export function encrypt(text: string) {
  const iv = crypto.randomBytes(16)
  const cipher = crypto.createCipheriv(algorithm, key, iv)
  
  let encrypted = cipher.update(text, 'utf8', 'hex')
  encrypted += cipher.final('hex')
  
  const authTag = cipher.getAuthTag()
  
  return {
    encrypted,
    iv: iv.toString('hex'),
    authTag: authTag.toString('hex'),
  }
}

export function decrypt(encrypted: string, iv: string, authTag: string) {
  const decipher = crypto.createDecipheriv(
    algorithm,
    key,
    Buffer.from(iv, 'hex')
  )
  
  decipher.setAuthTag(Buffer.from(authTag, 'hex'))
  
  let decrypted = decipher.update(encrypted, 'hex', 'utf8')
  decrypted += decipher.final('utf8')
  
  return decrypted
}
```

### Security Headers

```typescript
// next.config.js
module.exports = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-Frame-Options',
            value: 'DENY',
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff',
          },
          {
            key: 'Referrer-Policy',
            value: 'strict-origin-when-cross-origin',
          },
          {
            key: 'Permissions-Policy',
            value: 'camera=(), microphone=(), geolocation=()',
          },
        ],
      },
    ]
  },
}
```

---

## Production Checklist

### Security
- [ ] HTTPS enabled everywhere
- [ ] JWT tokens with expiration
- [ ] Row-level security (RLS) configured
- [ ] Rate limiting implemented
- [ ] Input validation on all endpoints
- [ ] API keys securely stored
- [ ] Prompt injection protection
- [ ] Security headers configured

### GDPR Compliance
- [ ] Cookie consent banner
- [ ] Privacy policy published
- [ ] Data export endpoint
- [ ] Data deletion endpoint
- [ ] Data minimization practiced
- [ ] User consent tracked

### SOC 2 Compliance
- [ ] Audit logging implemented
- [ ] Data encryption at rest
- [ ] Access controls (MFA)
- [ ] Incident response plan
- [ ] Regular security audits
- [ ] Vendor risk assessment

---

## Additional Resources

- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GDPR Compliance Guide](https://gdpr.eu)
- [SOC 2 Framework](https://www.aicpa.org/soc2)

---

> **Note:** Security is not optional. It's required for enterprise customers and legal compliance.
