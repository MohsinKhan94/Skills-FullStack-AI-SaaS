# Analytics & Product Metrics Production-Level Skills Guide

> **Last Updated:** January 2026  
> Essential analytics skills for tracking AI SaaS product performance and user behavior

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [PostHog Setup](#posthog-setup)
3. [Event Tracking](#event-tracking)
4. [AI-Specific Metrics](#ai-specific-metrics)
5. [Feature Flags & A/B Testing](#feature-flags--ab-testing)
6. [Production Best Practices](#production-best-practices)

---

## Core Fundamentals

### Why Analytics for AI SaaS?

**Critical Metrics to Track:**
- AI usage patterns (which features users actually use)
- Token consumption per user
- AI response quality/satisfaction
- Conversion from free → paid
- Feature adoption rates
- Churn prediction

---

## PostHog Setup

### Installation

```bash
npm install posthog-js posthog-node
```

### Client-Side Setup

```typescript
// lib/posthog-client.ts
import posthog from 'posthog-js'

if (typeof window !== 'undefined') {
  posthog.init(process.env.NEXT_PUBLIC_POSTHOG_KEY!, {
    api_host: process.env.NEXT_PUBLIC_POSTHOG_HOST || 'https://app.posthog.com',
    loaded: (posthog) => {
      if (process.env.NODE_ENV === 'development') posthog.debug()
    },
  })
}

export default posthog
```

### Provider Component

```typescript
// components/posthog-provider.tsx
'use client'

import { useEffect } from 'react'
import { usePathname, useSearchParams } from 'next/navigation'
import posthog from '@/lib/posthog-client'

export function PostHogProvider({ children }: { children: React.ReactNode }) {
  const pathname = usePathname()
  const searchParams = useSearchParams()

  useEffect(() => {
    if (pathname) {
      let url = window.origin + pathname
      if (searchParams && searchParams.toString()) {
        url = url + `?${searchParams.toString()}`
      }
      posthog.capture('$pageview', {
        $current_url: url,
      })
    }
  }, [pathname, searchParams])

  return <>{children}</>
}
```

---

## Event Tracking

### Basic Events

```typescript
// Track user signup
posthog.capture('user_signed_up', {
  method: 'email', // or 'google', 'github'
  plan: 'free',
})

// Track AI query
posthog.capture('ai_query_sent', {
  model: 'gpt-4o',
  tokens_used: 150,
  response_time_ms: 2500,
  user_satisfied: true,
})

// Track feature usage
posthog.capture('feature_used', {
  feature_name: 'document_upload',
  file_type: 'pdf',
  file_size_mb: 2.5,
})
```

### Identify Users

```typescript
// After user logs in
posthog.identify(user.id, {
  email: user.email,
  name: user.name,
  plan: user.subscription?.plan || 'free',
  created_at: user.createdAt,
})
```

### Server-Side Tracking

```typescript
// lib/posthog-server.ts
import { PostHog } from 'posthog-node'

export const posthogServer = new PostHog(
  process.env.POSTHOG_API_KEY!,
  {
    host: process.env.POSTHOG_HOST || 'https://app.posthog.com',
  }
)

// Usage in API routes
export async function POST(req: Request) {
  const { userId, question } = await req.json()
  
  // Track server-side event
  posthogServer.capture({
    distinctId: userId,
    event: 'ai_query_processed',
    properties: {
      question_length: question.length,
      timestamp: new Date().toISOString(),
    },
  })
  
  return Response.json({ success: true })
}
```

---

## AI-Specific Metrics

### Token Usage Tracking

```typescript
// Track token consumption
async function trackAIUsage(data: {
  userId: string
  model: string
  inputTokens: number
  outputTokens: number
  cost: number
}) {
  posthog.capture('ai_tokens_used', {
    model: data.model,
    input_tokens: data.inputTokens,
    output_tokens: data.outputTokens,
    total_tokens: data.inputTokens + data.outputTokens,
    cost_usd: data.cost,
  })
  
  // Also track in database for billing
  await supabase.from('ai_usage').insert({
    user_id: data.userId,
    ...data,
  })
}
```

### Response Quality

```typescript
// Track user satisfaction
function trackAIFeedback(feedback: {
  queryId: string
  rating: 1 | 2 | 3 | 4 | 5
  helpful: boolean
}) {
  posthog.capture('ai_feedback', {
    query_id: feedback.queryId,
    rating: feedback.rating,
    helpful: feedback.helpful,
  })
}
```

### Funnel Analysis

```typescript
// Track conversion funnel
posthog.capture('funnel_step', {
  funnel_name: 'ai_onboarding',
  step: 1,
  step_name: 'viewed_welcome',
})

posthog.capture('funnel_step', {
  funnel_name: 'ai_onboarding',
  step: 2,
  step_name: 'uploaded_document',
})

posthog.capture('funnel_step', {
  funnel_name: 'ai_onboarding',
  step: 3,
  step_name: 'asked_first_question',
})
```

---

## Feature Flags & A/B Testing

### Feature Flags

```typescript
// Check feature flag
const showNewUI = posthog.isFeatureEnabled('new-ui-design')

if (showNewUI) {
  return <NewDashboard />
} else {
  return <OldDashboard />
}
```

### A/B Testing

```typescript
// Get variant
const variant = posthog.getFeatureFlag('ai-model-test')

const model = variant === 'test' ? 'gpt-4o' : 'gpt-4o-mini'

// Track which variant user saw
posthog.capture('ab_test_viewed', {
  test_name: 'ai-model-test',
  variant,
  model,
})
```

---

## Production Best Practices

### Privacy & GDPR

```typescript
// Opt-out tracking
if (userOptedOut) {
  posthog.opt_out_capturing()
}

// Opt-in tracking
if (userOptedIn) {
  posthog.opt_in_capturing()
}

// Reset user data
posthog.reset()
```

### Performance

```typescript
// Batch events
posthog.capture('event_1', { data: 'value' })
posthog.capture('event_2', { data: 'value' })
// Events are automatically batched and sent together
```

---

## Additional Resources

- [PostHog Documentation](https://posthog.com/docs)
- [PostHog Next.js Guide](https://posthog.com/docs/libraries/next-js)

---

> **Note:** Track what matters. Focus on metrics that drive product decisions.
