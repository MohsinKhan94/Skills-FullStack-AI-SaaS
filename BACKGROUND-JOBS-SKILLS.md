# Background Jobs & Task Queues Production-Level Skills Guide

> **Last Updated:** January 2026  
> Essential background job processing for AI SaaS applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [BullMQ Setup](#bullmq-setup)
3. [Job Patterns](#job-patterns)
4. [AI-Specific Jobs](#ai-specific-jobs)
5. [Production Deployment](#production-deployment)

---

## Core Fundamentals

### Why Background Jobs for AI SaaS?

**AI operations are slow:**
- Document processing: 10-60 seconds
- Embedding generation: 5-30 seconds
- AI responses: 5-15 seconds
- Can't block HTTP requests

**Use Cases:**
- Document ingestion & chunking
- Embedding generation (batch)
- Long-running AI tasks
- Scheduled RAG updates
- Email notifications

---

## BullMQ Setup

### Installation

```bash
npm install bullmq ioredis
```

### Queue Setup

```typescript
// lib/queues.ts
import { Queue } from 'bullmq'
import { Redis } from 'ioredis'

const connection = new Redis({
  host: process.env.REDIS_HOST || 'localhost',
  port: 6379,
  maxRetriesPerRequest: null,
})

export const documentQueue = new Queue('documents', { connection })
export const emailQueue = new Queue('emails', { connection })
export const aiQueue = new Queue('ai-tasks', { connection })
```

### Worker Setup

```typescript
// workers/document-worker.ts
import { Worker } from 'bullmq'
import { connection } from '@/lib/queues'

const worker = new Worker('documents', async (job) => {
  console.log(`Processing job ${job.id}`)
  
  const { documentId, userId } = job.data
  
  // Process document
  await processDocument(documentId, userId)
  
  // Update progress
  await job.updateProgress(100)
  
  return { success: true, documentId }
}, {
  connection,
  concurrency: 5, // Process 5 jobs concurrently
})

worker.on('completed', (job) => {
  console.log(`Job ${job.id} completed`)
})

worker.on('failed', (job, err) => {
  console.error(`Job ${job?.id} failed:`, err)
})
```

---

## Job Patterns

### Basic Job

```typescript
// Add job to queue
await documentQueue.add('process-document', {
  documentId: 'doc_123',
  userId: 'user_456',
})
```

### Delayed Job

```typescript
// Process in 1 hour
await emailQueue.add('send-reminder', {
  userId: 'user_123',
  type: 'trial-ending',
}, {
  delay: 60 * 60 * 1000, // 1 hour in ms
})
```

### Scheduled Job (Cron)

```typescript
// Run every day at midnight
await aiQueue.add('update-embeddings', {}, {
  repeat: {
    pattern: '0 0 * * *', // Cron pattern
  },
})
```

### Priority Jobs

```typescript
// High priority job
await aiQueue.add('urgent-query', {
  query: 'Important question',
}, {
  priority: 1, // Lower number = higher priority
})
```

### Retry Strategy

```typescript
await documentQueue.add('process-pdf', {
  fileUrl: 'https://...',
}, {
  attempts: 3,
  backoff: {
    type: 'exponential',
    delay: 1000, // Start with 1 second
  },
})
```

---

## AI-Specific Jobs

### Document Ingestion

```typescript
// workers/document-worker.ts
async function processDocument(documentId: string, userId: string) {
  // 1. Fetch document
  const doc = await getDocument(documentId)
  
  // 2. Extract text
  const text = await extractText(doc.url)
  
  // 3. Chunk document
  const chunks = await chunkDocument(text)
  
  // 4. Generate embeddings (batch)
  const embeddings = await generateEmbeddingsBatch(
    chunks.map(c => c.content)
  )
  
  // 5. Store in vector database
  for (let i = 0; i < chunks.length; i++) {
    await supabase.from('documents').insert({
      content: chunks[i].content,
      embedding: embeddings[i],
      user_id: userId,
      document_id: documentId,
    })
  }
  
  // 6. Update document status
  await supabase
    .from('documents_metadata')
    .update({ status: 'processed' })
    .eq('id', documentId)
}
```

### Batch Embedding Generation

```typescript
// workers/embedding-worker.ts
import { Worker } from 'bullmq'

const worker = new Worker('embeddings', async (job) => {
  const { texts } = job.data
  
  // Process in batches of 100
  const batchSize = 100
  const results = []
  
  for (let i = 0; i < texts.length; i += batchSize) {
    const batch = texts.slice(i, i + batchSize)
    
    const embeddings = await openai.embeddings.create({
      model: 'text-embedding-3-small',
      input: batch,
    })
    
    results.push(...embeddings.data.map(d => d.embedding))
    
    // Update progress
    await job.updateProgress((i / texts.length) * 100)
  }
  
  return results
}, { connection })
```

### Long-Running AI Task

```typescript
// Add AI task to queue
await aiQueue.add('generate-report', {
  userId: 'user_123',
  reportType: 'monthly-summary',
})

// Worker
const worker = new Worker('ai-tasks', async (job) => {
  if (job.name === 'generate-report') {
    const { userId, reportType } = job.data
    
    // This might take 30-60 seconds
    const report = await generateAIReport(userId, reportType)
    
    // Send email with report
    await sendEmail({
      to: user.email,
      subject: 'Your report is ready',
      attachment: report,
    })
    
    return { reportId: report.id }
  }
}, { connection })
```

---

## Production Deployment

### Redis Configuration

```bash
# redis.conf
maxmemory-policy noeviction
appendonly yes
appendfsync everysec
```

### Graceful Shutdown

```typescript
// workers/index.ts
const workers = [documentWorker, emailWorker, aiWorker]

process.on('SIGTERM', async () => {
  console.log('SIGTERM received, closing workers...')
  
  await Promise.all(workers.map(w => w.close()))
  
  process.exit(0)
})
```

### Monitoring Dashboard

```bash
npm install @bull-board/api @bull-board/express
```

```typescript
// app/api/admin/queues/route.ts
import { createBullBoard } from '@bull-board/api'
import { BullMQAdapter } from '@bull-board/api/bullMQAdapter'
import { ExpressAdapter } from '@bull-board/express'

const serverAdapter = new ExpressAdapter()

createBullBoard({
  queues: [
    new BullMQAdapter(documentQueue),
    new BullMQAdapter(emailQueue),
    new BullMQAdapter(aiQueue),
  ],
  serverAdapter,
})

// Access at /admin/queues
```

### Auto-Remove Completed Jobs

```typescript
await documentQueue.add('process', data, {
  removeOnComplete: 100, // Keep last 100 completed
  removeOnFail: 1000, // Keep last 1000 failed for debugging
})
```

---

## Additional Resources

- [BullMQ Documentation](https://docs.bullmq.io)
- [BullMQ Patterns](https://docs.bullmq.io/patterns)

---

> **Note:** Background jobs are essential for AI SaaS. Never block HTTP requests with slow AI operations.
