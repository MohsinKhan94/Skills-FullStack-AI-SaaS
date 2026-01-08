# Software Architecture Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering software architecture for production AI SaaS applications

---

## Table of Contents

1. [Architecture Fundamentals](#architecture-fundamentals)
2. [Architecture Patterns](#architecture-patterns)
3. [Scalability Patterns](#scalability-patterns)
4. [Event-Driven Architecture](#event-driven-architecture)
5. [CQRS & Event Sourcing](#cqrs--event-sourcing)
6. [AI SaaS Architecture](#ai-saas-architecture)
7. [Production Best Practices](#production-best-practices)
8. [Architecture Checklist](#architecture-checklist)

---

## Architecture Fundamentals

### Choosing the Right Architecture

**Decision Framework (2026):**

```
Start Simple → Modular Monolith → Microservices (if needed)
```

| Architecture | Best For | Team Size | Complexity |
|--------------|----------|-----------|------------|
| **Modular Monolith** | Most applications, MVP, startups | 1-20 | Low |
| **Microservices** | Large scale, distributed teams | 20+ | High |
| **Serverless** | Event-driven, variable load | Any | Medium |

> [!IMPORTANT]
> Start with a modular monolith. Microservices are a destination, not a starting point.

---

## Architecture Patterns

### 1. Modular Monolith (Recommended Start)

```
┌─────────────────────────────────────────┐
│         Next.js Application             │
├─────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │   Auth   │  │   User   │  │  AI    ││
│  │  Module  │  │  Module  │  │ Module ││
│  └──────────┘  └──────────┘  └────────┘│
├─────────────────────────────────────────┤
│         Shared Database (Supabase)      │
└─────────────────────────────────────────┘
```

**Structure:**
```
src/
├── modules/
│   ├── auth/
│   │   ├── auth.service.ts
│   │   ├── auth.controller.ts
│   │   └── auth.types.ts
│   ├── users/
│   │   ├── users.service.ts
│   │   ├── users.controller.ts
│   │   └── users.types.ts
│   └── ai/
│       ├── ai.service.ts
│       ├── ai.controller.ts
│       └── ai.types.ts
├── shared/
│   ├── database/
│   ├── utils/
│   └── types/
└── app/
    └── api/
```

**Benefits:**
- ✅ Simple deployment
- ✅ Easy debugging
- ✅ Fast development
- ✅ Clear migration path to microservices

### 2. Layered Architecture

```
┌─────────────────────────────────────────┐
│      Presentation Layer (Next.js)       │
├─────────────────────────────────────────┤
│      Business Logic Layer (Services)    │
├─────────────────────────────────────────┤
│      Data Access Layer (Repositories)   │
├─────────────────────────────────────────┤
│      Database Layer (Supabase)          │
└─────────────────────────────────────────┘
```

**Implementation:**
```typescript
// Data Access Layer
class UserRepository {
  async findById(id: string) {
    return await supabase.from('users').select('*').eq('id', id).single()
  }
}

// Business Logic Layer
class UserService {
  constructor(private userRepo: UserRepository) {}
  
  async getUser(id: string) {
    const user = await this.userRepo.findById(id)
    // Business logic here
    return user
  }
}

// Presentation Layer
export async function GET(req: Request) {
  const userService = new UserService(new UserRepository())
  const user = await userService.getUser(userId)
  return Response.json(user)
}
```

### 3. Microservices (When Needed)

```
┌──────────┐    ┌──────────┐    ┌──────────┐
│   Auth   │    │   User   │    │    AI    │
│ Service  │    │ Service  │    │ Service  │
└────┬─────┘    └────┬─────┘    └────┬─────┘
     │               │               │
     └───────────────┴───────────────┘
                     │
              ┌──────┴──────┐
              │  API Gateway │
              └─────────────┘
```

**When to Use:**
- Team size > 20 developers
- Need independent scaling
- Different tech stacks required
- Massive scale (millions of users)

---

## Scalability Patterns

### Horizontal Scaling

```typescript
// Stateless API design for horizontal scaling
export async function POST(req: Request) {
  // ✅ GOOD: Stateless
  const { userId } = await req.json()
  const user = await getUser(userId) // From database
  
  // ❌ BAD: Stateful
  // const user = globalUserCache[userId] // Won't work across instances
  
  return Response.json(user)
}
```

### Caching Strategy

```typescript
// Multi-layer caching
import { Redis } from '@upstash/redis'

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
})

export async function getUser(userId: string) {
  // 1. Check memory cache (fastest)
  const memoryCache = new Map()
  if (memoryCache.has(userId)) {
    return memoryCache.get(userId)
  }
  
  // 2. Check Redis (fast)
  const cached = await redis.get(`user:${userId}`)
  if (cached) {
    memoryCache.set(userId, cached)
    return cached
  }
  
  // 3. Check database (slowest)
  const user = await supabase
    .from('users')
    .select('*')
    .eq('id', userId)
    .single()
  
  // Cache for future requests
  await redis.setex(`user:${userId}`, 3600, JSON.stringify(user.data))
  memoryCache.set(userId, user.data)
  
  return user.data
}
```

### Load Balancing

```nginx
# nginx.conf
upstream backend {
    least_conn;  # Route to server with fewest connections
    server backend1:3000;
    server backend2:3000;
    server backend3:3000;
}

server {
    listen 80;
    
    location / {
        proxy_pass http://backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

---

## Event-Driven Architecture

### Event Bus Pattern

```typescript
// lib/event-bus.ts
type EventHandler<T = any> = (data: T) => void | Promise<void>

class EventBus {
  private handlers = new Map<string, EventHandler[]>()
  
  on<T>(event: string, handler: EventHandler<T>) {
    if (!this.handlers.has(event)) {
      this.handlers.set(event, [])
    }
    this.handlers.get(event)!.push(handler)
  }
  
  async emit<T>(event: string, data: T) {
    const handlers = this.handlers.get(event) || []
    await Promise.all(handlers.map(h => h(data)))
  }
}

export const eventBus = new EventBus()
```

### Event Handlers

```typescript
// modules/users/user.events.ts
import { eventBus } from '@/lib/event-bus'
import { sendEmail } from '@/lib/email'

// Register event handlers
eventBus.on('user.created', async (user) => {
  console.log('User created:', user.id)
  
  // Send welcome email
  await sendEmail({
    to: user.email,
    subject: 'Welcome!',
    template: 'welcome',
    data: { username: user.name },
  })
})

eventBus.on('user.created', async (user) => {
  // Track analytics
  await analytics.track('User Signed Up', {
    userId: user.id,
    email: user.email,
  })
})

// Emit events
export async function createUser(data: CreateUserInput) {
  const user = await supabase.from('users').insert(data).select().single()
  
  // Emit event
  await eventBus.emit('user.created', user.data)
  
  return user.data
}
```

### Message Queue (Production)

```typescript
// lib/queue.ts
import { Queue } from 'bullmq'
import { Redis } from 'ioredis'

const connection = new Redis({
  host: process.env.REDIS_HOST,
  port: 6379,
  maxRetriesPerRequest: null,
})

export const emailQueue = new Queue('emails', { connection })

// Producer
await emailQueue.add('send-welcome', {
  to: user.email,
  template: 'welcome',
  data: { username: user.name },
})

// Consumer (separate process)
import { Worker } from 'bullmq'

const worker = new Worker('emails', async (job) => {
  await sendEmail(job.data)
}, { connection })
```

---

## CQRS & Event Sourcing

### CQRS Pattern

```typescript
// Separate read and write models

// Write Model (Commands)
class CreateUserCommand {
  constructor(public data: CreateUserInput) {}
}

class UserCommandHandler {
  async handle(command: CreateUserCommand) {
    const user = await supabase
      .from('users')
      .insert(command.data)
      .select()
      .single()
    
    // Emit event
    await eventBus.emit('user.created', user.data)
    
    return user.data
  }
}

// Read Model (Queries)
class GetUserQuery {
  constructor(public userId: string) {}
}

class UserQueryHandler {
  async handle(query: GetUserQuery) {
    // Optimized for reads (denormalized, cached)
    return await redis.get(`user:${query.userId}`) ||
           await supabase.from('users_view').select('*').eq('id', query.userId)
  }
}
```

### Event Sourcing

```typescript
// Store all state changes as events
interface Event {
  id: string
  aggregateId: string
  type: string
  data: any
  timestamp: Date
}

class EventStore {
  async append(event: Event) {
    await supabase.from('events').insert(event)
  }
  
  async getEvents(aggregateId: string) {
    const { data } = await supabase
      .from('events')
      .select('*')
      .eq('aggregateId', aggregateId)
      .order('timestamp', { ascending: true })
    
    return data
  }
  
  async rebuild(aggregateId: string) {
    const events = await this.getEvents(aggregateId)
    
    // Replay events to rebuild state
    let state = {}
    for (const event of events) {
      state = applyEvent(state, event)
    }
    
    return state
  }
}
```

---

## AI SaaS Architecture

### AI-Native Architecture

```
┌─────────────────────────────────────────┐
│         Frontend (Next.js)              │
├─────────────────────────────────────────┤
│         API Gateway                     │
├─────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │   RAG    │  │  LLM     │  │ Vector ││
│  │ Service  │  │ Service  │  │   DB   ││
│  └──────────┘  └──────────┘  └────────┘│
├─────────────────────────────────────────┤
│         Event Bus (Redis/Kafka)         │
├─────────────────────────────────────────┤
│         Database (Supabase)             │
└─────────────────────────────────────────┘
```

### AI Request Flow

```typescript
// AI request with caching and monitoring
export async function POST(req: Request) {
  const { question } = await req.json()
  
  // 1. Check cache
  const cacheKey = `ai:${hashQuestion(question)}`
  const cached = await redis.get(cacheKey)
  if (cached) {
    return Response.json({ answer: cached, cached: true })
  }
  
  // 2. Retrieve context (RAG)
  const context = await retrieveContext(question)
  
  // 3. Generate response
  const answer = await generateAnswer(question, context)
  
  // 4. Cache result
  await redis.setex(cacheKey, 3600, answer)
  
  // 5. Track usage
  await trackUsage({
    userId: req.headers.get('user-id'),
    question,
    tokensUsed: answer.usage.total_tokens,
  })
  
  // 6. Emit event for analytics
  await eventBus.emit('ai.query', {
    question,
    answer,
    context,
  })
  
  return Response.json({ answer, cached: false })
}
```

---

## Production Best Practices

### Health Checks

```typescript
// app/api/health/route.ts
export async function GET() {
  const checks = {
    database: false,
    redis: false,
    ai: false,
  }
  
  try {
    // Check database
    await supabase.from('users').select('count').limit(1)
    checks.database = true
  } catch (e) {}
  
  try {
    // Check Redis
    await redis.ping()
    checks.redis = true
  } catch (e) {}
  
  try {
    // Check AI service
    await openai.models.list()
    checks.ai = true
  } catch (e) {}
  
  const healthy = Object.values(checks).every(v => v)
  
  return Response.json(
    { status: healthy ? 'healthy' : 'unhealthy', checks },
    { status: healthy ? 200 : 503 }
  )
}
```

### Circuit Breaker

```typescript
// lib/circuit-breaker.ts
class CircuitBreaker {
  private failures = 0
  private lastFailTime = 0
  private state: 'closed' | 'open' | 'half-open' = 'closed'
  
  constructor(
    private threshold = 5,
    private timeout = 60000
  ) {}
  
  async execute<T>(fn: () => Promise<T>): Promise<T> {
    if (this.state === 'open') {
      if (Date.now() - this.lastFailTime > this.timeout) {
        this.state = 'half-open'
      } else {
        throw new Error('Circuit breaker is open')
      }
    }
    
    try {
      const result = await fn()
      this.onSuccess()
      return result
    } catch (error) {
      this.onFailure()
      throw error
    }
  }
  
  private onSuccess() {
    this.failures = 0
    this.state = 'closed'
  }
  
  private onFailure() {
    this.failures++
    this.lastFailTime = Date.now()
    
    if (this.failures >= this.threshold) {
      this.state = 'open'
    }
  }
}

// Usage
const aiCircuitBreaker = new CircuitBreaker()

export async function callAI(prompt: string) {
  return aiCircuitBreaker.execute(() => openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [{ role: 'user', content: prompt }],
  }))
}
```

---

## Architecture Checklist

### Design Phase
- [ ] **Architecture Pattern**
  - [ ] Modular monolith chosen for MVP
  - [ ] Clear module boundaries defined
  - [ ] Migration path to microservices planned (if needed)

- [ ] **Scalability**
  - [ ] Horizontal scaling strategy defined
  - [ ] Caching layers identified
  - [ ] Database sharding considered

- [ ] **Event-Driven**
  - [ ] Event bus implemented
  - [ ] Event handlers registered
  - [ ] Message queue for async tasks

### Implementation Phase
- [ ] **Code Organization**
  - [ ] Layered architecture implemented
  - [ ] Dependency injection used
  - [ ] Shared code in common modules

- [ ] **AI Integration**
  - [ ] RAG pipeline implemented
  - [ ] Caching for AI responses
  - [ ] Usage tracking configured

- [ ] **Resilience**
  - [ ] Circuit breakers implemented
  - [ ] Retry logic with exponential backoff
  - [ ] Graceful degradation

### Production Phase
- [ ] **Monitoring**
  - [ ] Health checks implemented
  - [ ] Metrics collected
  - [ ] Distributed tracing configured

- [ ] **Performance**
  - [ ] Load testing completed
  - [ ] Bottlenecks identified and resolved
  - [ ] Auto-scaling configured

---

## Additional Resources

- [Martin Fowler - Architecture](https://martinfowler.com/architecture/)
- [System Design Primer](https://github.com/donnemartin/system-design-primer)
- [Microservices Patterns](https://microservices.io/patterns/)

---

> **Note:** Architecture evolves with your product. Start simple, measure, and scale when needed.
