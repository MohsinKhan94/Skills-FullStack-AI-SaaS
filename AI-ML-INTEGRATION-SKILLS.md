# AI/ML Integration Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering AI/ML integration for production-ready SaaS applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [OpenAI API Integration](#openai-api-integration)
3. [LangChain & Orchestration](#langchain--orchestration)
4. [Vector Databases & RAG](#vector-databases--rag)
5. [Prompt Engineering](#prompt-engineering)
6. [Cost Optimization](#cost-optimization)
7. [Security & Compliance](#security--compliance)
8. [Production Deployment](#production-deployment)
9. [Monitoring & Observability](#monitoring--observability)
10. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### AI SaaS Architecture 2026

**AI-Native Principles:**
- AI is the **core product logic**, not an add-on feature
- LLM layer is as fundamental as authentication
- Agentic AI for autonomous multi-step workflows
- Continuous learning through data feedback loops

**Key Components:**
```
┌─────────────────────────────────────────┐
│         Frontend (Next.js)              │
├─────────────────────────────────────────┤
│         API Layer (FastAPI/Next.js)     │
├─────────────────────────────────────────┤
│         LLM Orchestration (LangChain)   │
├─────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌────────┐│
│  │ OpenAI   │  │  Vector  │  │  Cache │││
│  │   API    │  │    DB    │  │ (Redis)│││
│  └──────────┘  └──────────┘  └────────┘│
├─────────────────────────────────────────┤
│         Database (Supabase/Postgres)    │
└─────────────────────────────────────────┘
```

---

## OpenAI API Integration

### Setup & Configuration

```bash
npm install openai
```

```typescript
// lib/openai.ts
import OpenAI from 'openai'

if (!process.env.OPENAI_API_KEY) {
  throw new Error('OPENAI_API_KEY is not set')
}

export const openai = new OpenAI({
  apiKey: process.env.OPENAI_API_KEY,
})
```

### Chat Completions

```typescript
// app/api/chat/route.ts
import { NextRequest, NextResponse } from 'next/server'
import { openai } from '@/lib/openai'

export async function POST(req: NextRequest) {
  try {
    const { messages, model = 'gpt-4o' } = await req.json()

    const completion = await openai.chat.completions.create({
      model, // gpt-4o, gpt-4o-mini, gpt-4-turbo
      messages,
      temperature: 0.7,
      max_tokens: 1000,
      stream: false,
    })

    return NextResponse.json({
      message: completion.choices[0].message.content,
      usage: completion.usage,
    })
  } catch (error: any) {
    return NextResponse.json(
      { error: error.message },
      { status: 500 }
    )
  }
}
```

### Streaming Responses

```typescript
// app/api/chat/stream/route.ts
import { OpenAIStream, StreamingTextResponse } from 'ai'
import { openai } from '@/lib/openai'

export async function POST(req: Request) {
  const { messages } = await req.json()

  const response = await openai.chat.completions.create({
    model: 'gpt-4o',
    stream: true,
    messages,
  })

  const stream = OpenAIStream(response)
  return new StreamingTextResponse(stream)
}
```

### Function Calling

```typescript
const tools = [
  {
    type: 'function' as const,
    function: {
      name: 'get_weather',
      description: 'Get the current weather in a location',
      parameters: {
        type: 'object',
        properties: {
          location: {
            type: 'string',
            description: 'The city and state, e.g. San Francisco, CA',
          },
          unit: {
            type: 'string',
            enum: ['celsius', 'fahrenheit'],
          },
        },
        required: ['location'],
      },
    },
  },
]

const completion = await openai.chat.completions.create({
  model: 'gpt-4o',
  messages: [
    { role: 'user', content: 'What is the weather in Boston?' }
  ],
  tools,
  tool_choice: 'auto',
})

const toolCall = completion.choices[0].message.tool_calls?.[0]
if (toolCall?.function.name === 'get_weather') {
  const args = JSON.parse(toolCall.function.arguments)
  const weather = await getWeather(args.location, args.unit)
  
  // Send function result back to model
  const finalCompletion = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
      { role: 'user', content: 'What is the weather in Boston?' },
      completion.choices[0].message,
      {
        role: 'tool',
        tool_call_id: toolCall.id,
        content: JSON.stringify(weather),
      },
    ],
  })
}
```

### Vision (GPT-4 Vision)

```typescript
const completion = await openai.chat.completions.create({
  model: 'gpt-4o',
  messages: [
    {
      role: 'user',
      content: [
        { type: 'text', text: 'What is in this image?' },
        {
          type: 'image_url',
          image_url: {
            url: 'https://example.com/image.jpg',
            // or base64: 'data:image/jpeg;base64,...'
          },
        },
      ],
    },
  ],
})
```

### Embeddings

```typescript
const embedding = await openai.embeddings.create({
  model: 'text-embedding-3-small', // or text-embedding-3-large
  input: 'Your text to embed',
  encoding_format: 'float',
})

const vector = embedding.data[0].embedding // 1536 dimensions
```

---

## LangChain & Orchestration

### Installation

```bash
npm install langchain @langchain/openai @langchain/community
```

### Basic Chain

```typescript
// lib/langchain.ts
import { ChatOpenAI } from '@langchain/openai'
import { PromptTemplate } from '@langchain/core/prompts'
import { StringOutputParser } from '@langchain/core/output_parsers'

const model = new ChatOpenAI({
  modelName: 'gpt-4o',
  temperature: 0.7,
})

const promptTemplate = PromptTemplate.fromTemplate(
  'You are a helpful assistant. Answer this question: {question}'
)

const chain = promptTemplate.pipe(model).pipe(new StringOutputParser())

// Usage
const response = await chain.invoke({
  question: 'What is the capital of France?',
})
```

### Conversation Chain with Memory

```typescript
import { BufferMemory } from 'langchain/memory'
import { ConversationChain } from 'langchain/chains'

const memory = new BufferMemory()

const conversation = new ConversationChain({
  llm: model,
  memory,
})

const response1 = await conversation.call({
  input: 'Hi, my name is Alice',
})

const response2 = await conversation.call({
  input: 'What is my name?',
}) // Will remember "Alice"
```

### Agent with Tools

```typescript
import { initializeAgentExecutorWithOptions } from 'langchain/agents'
import { Calculator } from 'langchain/tools/calculator'
import { SerpAPI } from 'langchain/tools'

const tools = [
  new Calculator(),
  new SerpAPI(process.env.SERPAPI_API_KEY),
]

const agent = await initializeAgentExecutorWithOptions(tools, model, {
  agentType: 'openai-functions',
  verbose: true,
})

const result = await agent.call({
  input: 'What is 25 * 4? Then search for that number of cats.',
})
```

---

## Vector Databases & RAG

### Choosing a Vector Database

**Production Recommendations (2026):**

| Database | Best For | Pros | Cons |
|----------|----------|------|------|
| **Pinecone** | Enterprise, Scale | Managed, Fast, Reliable | Cost |
| **Supabase pgvector** | Existing Postgres | Integrated, SQL | Limited scale |
| **Weaviate** | Multi-modal | Flexible, Open-source | Complex setup |
| **Qdrant** | Self-hosted | Fast, Open-source | Ops overhead |
| **Chroma** | Prototyping | Simple, Free | Not production-ready |

### Supabase pgvector Setup

```sql
-- Enable pgvector extension
CREATE EXTENSION IF NOT EXISTS vector;

-- Create documents table
CREATE TABLE documents (
  id UUID DEFAULT uuid_generate_v4() PRIMARY KEY,
  content TEXT NOT NULL,
  embedding VECTOR(1536), -- OpenAI embedding dimension
  metadata JSONB,
  created_at TIMESTAMPTZ DEFAULT NOW()
);

-- Create index for similarity search
CREATE INDEX ON documents USING ivfflat (embedding vector_cosine_ops)
WITH (lists = 100);
```

### RAG Implementation

```typescript
// lib/rag.ts
import { openai } from './openai'
import { supabase } from './supabase'

// 1. Generate embedding for query
async function generateEmbedding(text: string) {
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: text,
  })
  return response.data[0].embedding
}

// 2. Search similar documents
async function searchSimilarDocuments(
  query: string,
  limit: number = 5
) {
  const embedding = await generateEmbedding(query)

  const { data, error } = await supabase.rpc('match_documents', {
    query_embedding: embedding,
    match_threshold: 0.7,
    match_count: limit,
  })

  if (error) throw error
  return data
}

// 3. Generate answer with context
export async function generateRAGResponse(question: string) {
  // Retrieve relevant documents
  const documents = await searchSimilarDocuments(question)

  // Build context from documents
  const context = documents
    .map((doc: any) => doc.content)
    .join('\n\n')

  // Generate answer with context
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
      {
        role: 'system',
        content: `You are a helpful assistant. Answer questions based on the following context. If the answer is not in the context, say "I don't have enough information to answer that."

Context:
${context}`,
      },
      {
        role: 'user',
        content: question,
      },
    ],
    temperature: 0.3,
  })

  return {
    answer: completion.choices[0].message.content,
    sources: documents,
  }
}
```

### Similarity Search Function (Postgres)

```sql
-- Create similarity search function
CREATE OR REPLACE FUNCTION match_documents(
  query_embedding VECTOR(1536),
  match_threshold FLOAT,
  match_count INT
)
RETURNS TABLE (
  id UUID,
  content TEXT,
  metadata JSONB,
  similarity FLOAT
)
LANGUAGE SQL STABLE
AS $$
  SELECT
    id,
    content,
    metadata,
    1 - (embedding <=> query_embedding) AS similarity
  FROM documents
  WHERE 1 - (embedding <=> query_embedding) > match_threshold
  ORDER BY embedding <=> query_embedding
  LIMIT match_count;
$$;
```

### Document Ingestion

```typescript
// lib/ingest.ts
import { openai } from './openai'
import { supabase } from './supabase'
import { RecursiveCharacterTextSplitter } from 'langchain/text_splitter'

export async function ingestDocument(
  content: string,
  metadata: Record<string, any> = {}
) {
  // 1. Split document into chunks
  const splitter = new RecursiveCharacterTextSplitter({
    chunkSize: 1000,
    chunkOverlap: 200,
  })

  const chunks = await splitter.createDocuments([content])

  // 2. Generate embeddings for each chunk
  for (const chunk of chunks) {
    const embedding = await generateEmbedding(chunk.pageContent)

    // 3. Store in database
    await supabase.from('documents').insert({
      content: chunk.pageContent,
      embedding,
      metadata,
    })
  }
}
```

---

## Prompt Engineering

### Layered Prompt Structure

```typescript
// lib/prompts.ts
export const createLayeredPrompt = ({
  systemIntent,
  taskInstructions,
  context,
  userInput,
  outputConstraints,
}: {
  systemIntent: string
  taskInstructions: string
  context?: string
  userInput: string
  outputConstraints?: string
}) => {
  return [
    {
      role: 'system' as const,
      content: systemIntent,
    },
    {
      role: 'system' as const,
      content: `Task Instructions:\n${taskInstructions}${
        context ? `\n\nContext:\n${context}` : ''
      }${
        outputConstraints ? `\n\nOutput Constraints:\n${outputConstraints}` : ''
      }`,
    },
    {
      role: 'user' as const,
      content: userInput,
    },
  ]
}

// Usage
const messages = createLayeredPrompt({
  systemIntent: 'You are an expert software engineer.',
  taskInstructions: 'Review the code and suggest improvements.',
  context: 'This is a React component for a login form.',
  userInput: codeToReview,
  outputConstraints: 'Provide 3-5 specific suggestions in bullet points.',
})
```

### Prompt Templates

```typescript
// lib/prompt-templates.ts
export const PROMPT_TEMPLATES = {
  codeReview: {
    system: 'You are an expert code reviewer.',
    user: `Review this {language} code and provide feedback:

\`\`\`{language}
{code}
\`\`\`

Focus on:
1. Code quality
2. Best practices
3. Potential bugs
4. Performance`,
  },
  
  summarize: {
    system: 'You are a professional summarizer.',
    user: `Summarize the following text in {length}:

{text}`,
  },
  
  translate: {
    system: 'You are a professional translator.',
    user: 'Translate this text from {from_lang} to {to_lang}:\n\n{text}',
  },
}

// Template renderer
export function renderTemplate(
  template: { system: string; user: string },
  variables: Record<string, string>
) {
  const render = (text: string) => {
    return text.replace(/\{(\w+)\}/g, (_, key) => variables[key] || '')
  }

  return [
    { role: 'system' as const, content: render(template.system) },
    { role: 'user' as const, content: render(template.user) },
  ]
}
```

### Advanced Techniques

**Chain-of-Thought (CoT):**
```typescript
const messages = [
  {
    role: 'system',
    content: 'You are a math tutor. Always show your step-by-step reasoning.',
  },
  {
    role: 'user',
    content: `Solve this problem step by step:
    
If a train travels 120 km in 2 hours, how far will it travel in 5 hours at the same speed?

Think through this carefully and show your work.`,
  },
]
```

**Few-Shot Learning:**
```typescript
const messages = [
  {
    role: 'system',
    content: 'Extract structured data from text.',
  },
  {
    role: 'user',
    content: 'John Smith, 30 years old, lives in New York',
  },
  {
    role: 'assistant',
    content: '{"name": "John Smith", "age": 30, "city": "New York"}',
  },
  {
    role: 'user',
    content: 'Sarah Johnson, 25, from Los Angeles',
  },
  {
    role: 'assistant',
    content: '{"name": "Sarah Johnson", "age": 25, "city": "Los Angeles"}',
  },
  {
    role: 'user',
    content: 'Mike Davis, 35, Chicago resident',
  },
]
```

---

## Cost Optimization

### Token Management

```typescript
// lib/token-counter.ts
import { encoding_for_model } from 'tiktoken'

export function countTokens(text: string, model: string = 'gpt-4o') {
  const encoding = encoding_for_model(model as any)
  const tokens = encoding.encode(text)
  encoding.free()
  return tokens.length
}

// Estimate cost before API call
export function estimateCost(
  inputTokens: number,
  outputTokens: number,
  model: string = 'gpt-4o'
) {
  const pricing = {
    'gpt-4o': { input: 0.005, output: 0.015 }, // per 1K tokens
    'gpt-4o-mini': { input: 0.00015, output: 0.0006 },
    'gpt-4-turbo': { input: 0.01, output: 0.03 },
  }

  const rates = pricing[model as keyof typeof pricing]
  const inputCost = (inputTokens / 1000) * rates.input
  const outputCost = (outputTokens / 1000) * rates.output

  return inputCost + outputCost
}
```

### Caching Strategy

```typescript
// lib/ai-cache.ts
import { Redis } from '@upstash/redis'

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
})

export async function getCachedCompletion(
  cacheKey: string,
  generateFn: () => Promise<string>
) {
  // Check cache
  const cached = await redis.get(cacheKey)
  if (cached) {
    console.log('Cache hit!')
    return cached as string
  }

  // Generate if not cached
  const result = await generateFn()

  // Cache for 1 hour
  await redis.setex(cacheKey, 3600, result)

  return result
}

// Usage
const response = await getCachedCompletion(
  `summary:${documentId}`,
  async () => {
    const completion = await openai.chat.completions.create({
      model: 'gpt-4o-mini',
      messages: [{ role: 'user', content: 'Summarize this...' }],
    })
    return completion.choices[0].message.content!
  }
)
```

### Model Selection Strategy

```typescript
// lib/model-router.ts
export function selectModel(task: {
  complexity: 'simple' | 'medium' | 'complex'
  latency: 'low' | 'medium' | 'high'
  cost: 'low' | 'medium' | 'high'
}) {
  // Simple tasks -> cheap models
  if (task.complexity === 'simple') {
    return 'gpt-4o-mini'
  }

  // Complex tasks -> powerful models
  if (task.complexity === 'complex') {
    return 'gpt-4o'
  }

  // Balance for medium complexity
  return task.latency === 'low' ? 'gpt-4o-mini' : 'gpt-4o'
}
```

### Batch Processing

```typescript
// Process multiple requests in batch
async function batchProcess(items: string[]) {
  const batchSize = 10
  const results = []

  for (let i = 0; i < items.length; i += batchSize) {
    const batch = items.slice(i, i + batchSize)
    
    const batchResults = await Promise.all(
      batch.map(item => processItem(item))
    )
    
    results.push(...batchResults)
    
    // Rate limiting
    await new Promise(resolve => setTimeout(resolve, 1000))
  }

  return results
}
```

---

## Security & Compliance

### API Key Management

```typescript
// ✅ GOOD: Server-side only
import { openai } from '@/lib/openai' // Uses env variable

// ❌ BAD: Never expose API keys
const openai = new OpenAI({
  apiKey: 'sk-...' // NEVER hardcode
})

// ✅ GOOD: Environment variables
OPENAI_API_KEY=sk-...
```

### Data Privacy

```typescript
// lib/data-scrubber.ts
export function scrubSensitiveData(text: string) {
  return text
    .replace(/\b\d{3}-\d{2}-\d{4}\b/g, '[SSN]') // SSN
    .replace(/\b\d{16}\b/g, '[CARD]') // Credit card
    .replace(/\b[\w.-]+@[\w.-]+\.\w+\b/g, '[EMAIL]') // Email
    .replace(/\b\d{3}-\d{3}-\d{4}\b/g, '[PHONE]') // Phone
}

// Use before sending to API
const scrubbedText = scrubSensitiveData(userInput)
const completion = await openai.chat.completions.create({
  messages: [{ role: 'user', content: scrubbedText }],
})
```

### Rate Limiting

```typescript
// lib/rate-limiter.ts
import { Ratelimit } from '@upstash/ratelimit'
import { Redis } from '@upstash/redis'

const ratelimit = new Ratelimit({
  redis: Redis.fromEnv(),
  limiter: Ratelimit.slidingWindow(10, '1 m'), // 10 requests per minute
})

export async function checkRateLimit(userId: string) {
  const { success, limit, remaining, reset } = await ratelimit.limit(userId)

  if (!success) {
    throw new Error(`Rate limit exceeded. Try again in ${reset - Date.now()}ms`)
  }

  return { remaining, reset }
}
```

---

## Production Deployment

### Error Handling

```typescript
// lib/ai-error-handler.ts
export async function withRetry<T>(
  fn: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  let lastError: Error

  for (let i = 0; i < maxRetries; i++) {
    try {
      return await fn()
    } catch (error: any) {
      lastError = error

      // Don't retry on certain errors
      if (error.status === 400 || error.status === 401) {
        throw error
      }

      // Exponential backoff
      const delay = Math.pow(2, i) * 1000
      await new Promise(resolve => setTimeout(resolve, delay))
    }
  }

  throw lastError!
}

// Usage
const completion = await withRetry(() =>
  openai.chat.completions.create({
    model: 'gpt-4o',
    messages,
  })
)
```

### Logging

```typescript
// lib/ai-logger.ts
export function logAIRequest(data: {
  model: string
  inputTokens: number
  outputTokens: number
  cost: number
  latency: number
  userId?: string
}) {
  console.log('AI Request:', {
    timestamp: new Date().toISOString(),
    ...data,
  })

  // Send to analytics/monitoring service
  // analytics.track('ai_request', data)
}
```

---

## Monitoring & Observability

### Usage Tracking

```typescript
// lib/usage-tracker.ts
import { supabase } from './supabase'

export async function trackUsage(data: {
  userId: string
  model: string
  inputTokens: number
  outputTokens: number
  cost: number
}) {
  await supabase.from('ai_usage').insert({
    user_id: data.userId,
    model: data.model,
    input_tokens: data.inputTokens,
    output_tokens: data.outputTokens,
    cost: data.cost,
    created_at: new Date().toISOString(),
  })
}
```

### Performance Monitoring

```typescript
// lib/performance.ts
export async function measurePerformance<T>(
  name: string,
  fn: () => Promise<T>
): Promise<T> {
  const start = Date.now()
  
  try {
    const result = await fn()
    const duration = Date.now() - start
    
    console.log(`${name} completed in ${duration}ms`)
    
    return result
  } catch (error) {
    const duration = Date.now() - start
    console.error(`${name} failed after ${duration}ms`, error)
    throw error
  }
}
```

---

## Production Checklist

### Pre-Deployment

- [ ] **API Configuration**
  - [ ] API keys stored in environment variables
  - [ ] Separate keys for dev/staging/production
  - [ ] API key rotation strategy in place

- [ ] **Cost Management**
  - [ ] Token counting implemented
  - [ ] Cost estimation before requests
  - [ ] Caching strategy implemented
  - [ ] Model selection optimized
  - [ ] Budget alerts configured

- [ ] **Security**
  - [ ] Sensitive data scrubbing implemented
  - [ ] Rate limiting configured
  - [ ] API keys never exposed on client
  - [ ] Input validation in place

- [ ] **Error Handling**
  - [ ] Retry logic with exponential backoff
  - [ ] Graceful degradation
  - [ ] User-friendly error messages
  - [ ] Error logging configured

- [ ] **Performance**
  - [ ] Streaming for long responses
  - [ ] Caching for repeated queries
  - [ ] Batch processing for bulk operations
  - [ ] Timeout handling

### Post-Deployment

- [ ] **Monitoring**
  - [ ] Usage tracking active
  - [ ] Cost monitoring dashboard
  - [ ] Performance metrics collected
  - [ ] Error rates monitored

- [ ] **Optimization**
  - [ ] Token usage optimized
  - [ ] Cache hit rate monitored
  - [ ] Model selection reviewed
  - [ ] Prompt templates refined

---

## Additional Resources

### Official Documentation
- [OpenAI API Documentation](https://platform.openai.com/docs)
- [LangChain Documentation](https://js.langchain.com/docs)
- [Pinecone Documentation](https://docs.pinecone.io)

### Tools & Libraries
- [Vercel AI SDK](https://sdk.vercel.ai/docs)
- [LangSmith](https://smith.langchain.com)
- [tiktoken](https://github.com/openai/tiktoken)

---

## Version History

- **v1.0** (January 2026) - Initial production-level skills guide
  - OpenAI API integration
  - LangChain orchestration
  - Vector databases & RAG
  - Prompt engineering
  - Cost optimization
  - Production deployment

---

> **Note:** This guide is based on 2026 best practices. Always refer to official documentation for the most up-to-date information.
