# RAG (Retrieval Augmented Generation) Production-Level Skills Guide

> **Last Updated:** January 2026  
> A comprehensive guide to mastering RAG for production AI applications

---

## Table of Contents

1. [Core Fundamentals](#core-fundamentals)
2. [Document Processing & Chunking](#document-processing--chunking)
3. [Embedding Models](#embedding-models)
4. [Vector Search & Retrieval](#vector-search--retrieval)
5. [Advanced RAG Techniques](#advanced-rag-techniques)
6. [Evaluation & Metrics](#evaluation--metrics)
7. [Production Deployment](#production-deployment)
8. [Production Checklist](#production-checklist)

---

## Core Fundamentals

### What is RAG?

RAG combines retrieval systems with LLMs to provide accurate, grounded responses using external knowledge.

**RAG Pipeline:**
```
User Query → Embedding → Vector Search → Context Retrieval → LLM Generation → Response
```

**Benefits:**
- ✅ Reduces hallucinations
- ✅ Provides source citations
- ✅ Updates knowledge without retraining
- ✅ Domain-specific accuracy

---

## Document Processing & Chunking

### Chunking Strategies

**1. Fixed-Size Chunking (Basic)**
```typescript
function fixedSizeChunking(text: string, chunkSize: number = 1000, overlap: number = 200) {
  const chunks: string[] = []
  let start = 0
  
  while (start < text.length) {
    const end = Math.min(start + chunkSize, text.length)
    chunks.push(text.slice(start, end))
    start += chunkSize - overlap
  }
  
  return chunks
}
```

**2. Semantic Chunking (Recommended)**
```typescript
import { RecursiveCharacterTextSplitter } from 'langchain/text_splitter'

const splitter = new RecursiveCharacterTextSplitter({
  chunkSize: 1000,
  chunkOverlap: 200,
  separators: ['\n\n', '\n', '. ', ' ', ''],
})

const chunks = await splitter.createDocuments([text])
```

**3. Context-Aware Chunking (Advanced)**
```typescript
import { MarkdownTextSplitter } from 'langchain/text_splitter'

// Respects markdown structure
const markdownSplitter = new MarkdownTextSplitter({
  chunkSize: 1000,
  chunkOverlap: 200,
})

const chunks = await markdownSplitter.createDocuments([markdownText])
```

**4. Parent-Child Chunking**
```typescript
// Store small chunks for retrieval, large chunks for context
async function parentChildChunking(text: string) {
  const parentSplitter = new RecursiveCharacterTextSplitter({
    chunkSize: 2000,
    chunkOverlap: 400,
  })
  
  const childSplitter = new RecursiveCharacterTextSplitter({
    chunkSize: 500,
    chunkOverlap: 100,
  })
  
  const parents = await parentSplitter.createDocuments([text])
  
  const chunks = []
  for (const parent of parents) {
    const children = await childSplitter.createDocuments([parent.pageContent])
    
    for (const child of children) {
      chunks.push({
        content: child.pageContent,
        parentContent: parent.pageContent, // Store for context
        metadata: parent.metadata,
      })
    }
  }
  
  return chunks
}
```

### Document Ingestion Pipeline

```typescript
// lib/ingest-documents.ts
import { openai } from './openai'
import { supabase } from './supabase'
import { RecursiveCharacterTextSplitter } from 'langchain/text_splitter'

export async function ingestDocument({
  content,
  metadata,
}: {
  content: string
  metadata: Record<string, any>
}) {
  // 1. Clean and preprocess
  const cleanedContent = content
    .replace(/\s+/g, ' ')
    .trim()
  
  // 2. Split into chunks
  const splitter = new RecursiveCharacterTextSplitter({
    chunkSize: 1000,
    chunkOverlap: 200,
  })
  
  const chunks = await splitter.createDocuments([cleanedContent])
  
  // 3. Generate embeddings and store
  for (const [index, chunk] of chunks.entries()) {
    const embedding = await openai.embeddings.create({
      model: 'text-embedding-3-small',
      input: chunk.pageContent,
    })
    
    await supabase.from('documents').insert({
      content: chunk.pageContent,
      embedding: embedding.data[0].embedding,
      metadata: {
        ...metadata,
        chunkIndex: index,
        totalChunks: chunks.length,
      },
    })
  }
}
```

---

## Embedding Models

### Model Selection (2026)

| Model | Dimensions | Best For | Cost |
|-------|-----------|----------|------|
| **text-embedding-3-small** | 1536 | General purpose, cost-effective | $ |
| **text-embedding-3-large** | 3072 | High accuracy, complex queries | $$$ |
| **voyage-3.5** | 1024 | Domain-specific, high performance | $$ |
| **NV-Embed-v2** | 4096 | Enterprise, custom instructions | $$$$ |

### Implementation

```typescript
// lib/embeddings.ts
import { openai } from './openai'

export async function generateEmbedding(text: string) {
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: text,
    encoding_format: 'float',
  })
  
  return response.data[0].embedding
}

// Batch embeddings for efficiency
export async function generateEmbeddingsBatch(texts: string[]) {
  const response = await openai.embeddings.create({
    model: 'text-embedding-3-small',
    input: texts,
  })
  
  return response.data.map(d => d.embedding)
}
```

---

## Vector Search & Retrieval

### Similarity Search

```sql
-- Supabase pgvector similarity search
CREATE OR REPLACE FUNCTION match_documents(
  query_embedding VECTOR(1536),
  match_threshold FLOAT DEFAULT 0.7,
  match_count INT DEFAULT 5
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

### Hybrid Search (Vector + Keyword)

```typescript
// lib/hybrid-search.ts
export async function hybridSearch(query: string, limit: number = 5) {
  // 1. Vector search
  const embedding = await generateEmbedding(query)
  
  const { data: vectorResults } = await supabase.rpc('match_documents', {
    query_embedding: embedding,
    match_count: limit * 2, // Get more for reranking
  })
  
  // 2. Keyword search (full-text)
  const { data: keywordResults } = await supabase
    .from('documents')
    .select('*')
    .textSearch('content', query)
    .limit(limit * 2)
  
  // 3. Combine and deduplicate
  const combined = new Map()
  
  vectorResults?.forEach((doc: any) => {
    combined.set(doc.id, { ...doc, vectorScore: doc.similarity })
  })
  
  keywordResults?.forEach((doc: any) => {
    if (combined.has(doc.id)) {
      combined.get(doc.id).keywordMatch = true
    } else {
      combined.set(doc.id, { ...doc, keywordMatch: true })
    }
  })
  
  // 4. Rerank by combined score
  return Array.from(combined.values())
    .sort((a, b) => {
      const scoreA = (a.vectorScore || 0) + (a.keywordMatch ? 0.2 : 0)
      const scoreB = (b.vectorScore || 0) + (b.keywordMatch ? 0.2 : 0)
      return scoreB - scoreA
    })
    .slice(0, limit)
}
```

### Reranking

```typescript
// lib/rerank.ts
import { openai } from './openai'

export async function rerankDocuments(
  query: string,
  documents: Array<{ content: string; [key: string]: any }>
) {
  // Use LLM to rerank based on relevance
  const prompt = `Given the query: "${query}"
  
Rank these documents by relevance (1 = most relevant):

${documents.map((doc, i) => `${i + 1}. ${doc.content.slice(0, 200)}...`).join('\n\n')}

Return only the ranking as comma-separated numbers (e.g., "3,1,4,2,5")`

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0,
  })
  
  const ranking = completion.choices[0].message.content!
    .split(',')
    .map(n => parseInt(n.trim()) - 1)
  
  return ranking.map(i => documents[i])
}
```

---

## Advanced RAG Techniques

### Query Transformation

```typescript
// lib/query-transformation.ts
export async function transformQuery(originalQuery: string) {
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [
      {
        role: 'system',
        content: 'Generate 3 variations of the user query to improve retrieval.',
      },
      {
        role: 'user',
        content: originalQuery,
      },
    ],
    temperature: 0.7,
  })
  
  const variations = completion.choices[0].message.content!
    .split('\n')
    .filter(v => v.trim())
  
  return [originalQuery, ...variations]
}

// Use multiple queries for better retrieval
export async function multiQueryRetrieval(query: string) {
  const queries = await transformQuery(query)
  
  const allResults = await Promise.all(
    queries.map(q => hybridSearch(q, 3))
  )
  
  // Deduplicate and merge
  const seen = new Set()
  const merged = []
  
  for (const results of allResults) {
    for (const doc of results) {
      if (!seen.has(doc.id)) {
        seen.add(doc.id)
        merged.push(doc)
      }
    }
  }
  
  return merged.slice(0, 5)
}
```

### Contextual Compression

```typescript
// lib/context-compression.ts
export async function compressContext(
  query: string,
  documents: Array<{ content: string }>
) {
  const prompt = `Extract only the information relevant to: "${query}"

Documents:
${documents.map((d, i) => `[${i + 1}] ${d.content}`).join('\n\n')}

Return only the relevant excerpts, maintaining source numbers.`

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0,
  })
  
  return completion.choices[0].message.content!
}
```

### Agentic RAG

```typescript
// lib/agentic-rag.ts
import { initializeAgentExecutorWithOptions } from 'langchain/agents'
import { DynamicTool } from 'langchain/tools'

export async function createRAGAgent() {
  const retrievalTool = new DynamicTool({
    name: 'search_documents',
    description: 'Search the knowledge base for relevant information',
    func: async (query: string) => {
      const results = await hybridSearch(query)
      return results.map(r => r.content).join('\n\n')
    },
  })
  
  const agent = await initializeAgentExecutorWithOptions(
    [retrievalTool],
    model,
    {
      agentType: 'openai-functions',
      verbose: true,
    }
  )
  
  return agent
}
```

---

## Evaluation & Metrics

### Retrieval Metrics

```typescript
// lib/evaluation.ts
export function calculatePrecisionAtK(
  retrieved: string[],
  relevant: string[],
  k: number
) {
  const topK = retrieved.slice(0, k)
  const relevantInTopK = topK.filter(id => relevant.includes(id))
  return relevantInTopK.length / k
}

export function calculateRecallAtK(
  retrieved: string[],
  relevant: string[],
  k: number
) {
  const topK = retrieved.slice(0, k)
  const relevantInTopK = topK.filter(id => relevant.includes(id))
  return relevantInTopK.length / relevant.length
}

export function calculateMRR(retrieved: string[], relevant: string[]) {
  for (let i = 0; i < retrieved.length; i++) {
    if (relevant.includes(retrieved[i])) {
      return 1 / (i + 1)
    }
  }
  return 0
}
```

### Generation Metrics

```typescript
// Faithfulness - is response grounded in context?
export async function evaluateFaithfulness(
  context: string,
  response: string
) {
  const prompt = `Context: ${context}

Response: ${response}

Is the response factually supported by the context? Answer only "yes" or "no".`

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0,
  })
  
  return completion.choices[0].message.content!.toLowerCase().includes('yes')
}

// Answer Relevance - does response address the question?
export async function evaluateRelevance(
  question: string,
  response: string
) {
  const prompt = `Question: ${question}

Response: ${response}

Does the response directly address the question? Answer only "yes" or "no".`

  const completion = await openai.chat.completions.create({
    model: 'gpt-4o-mini',
    messages: [{ role: 'user', content: prompt }],
    temperature: 0,
  })
  
  return completion.choices[0].message.content!.toLowerCase().includes('yes')
}
```

---

## Production Deployment

### Complete RAG System

```typescript
// lib/rag-system.ts
export async function ragQuery(question: string) {
  // 1. Query transformation
  const queries = await transformQuery(question)
  
  // 2. Hybrid retrieval
  const documents = await multiQueryRetrieval(question)
  
  // 3. Reranking
  const reranked = await rerankDocuments(question, documents)
  
  // 4. Context compression
  const compressedContext = await compressContext(question, reranked.slice(0, 3))
  
  // 5. Generate response
  const completion = await openai.chat.completions.create({
    model: 'gpt-4o',
    messages: [
      {
        role: 'system',
        content: `You are a helpful assistant. Answer questions based on the provided context. If the answer is not in the context, say "I don't have enough information to answer that."

Context:
${compressedContext}`,
      },
      {
        role: 'user',
        content: question,
      },
    ],
    temperature: 0.3,
  })
  
  const answer = completion.choices[0].message.content!
  
  // 6. Evaluate
  const faithful = await evaluateFaithfulness(compressedContext, answer)
  const relevant = await evaluateRelevance(question, answer)
  
  return {
    answer,
    sources: reranked.slice(0, 3),
    metrics: {
      faithful,
      relevant,
      documentsRetrieved: documents.length,
    },
  }
}
```

### Caching for Performance

```typescript
// lib/rag-cache.ts
import { Redis } from '@upstash/redis'

const redis = new Redis({
  url: process.env.UPSTASH_REDIS_URL!,
  token: process.env.UPSTASH_REDIS_TOKEN!,
})

export async function cachedRAGQuery(question: string) {
  const cacheKey = `rag:${question}`
  
  // Check cache
  const cached = await redis.get(cacheKey)
  if (cached) {
    return JSON.parse(cached as string)
  }
  
  // Generate
  const result = await ragQuery(question)
  
  // Cache for 1 hour
  await redis.setex(cacheKey, 3600, JSON.stringify(result))
  
  return result
}
```

---

## Production Checklist

### Pre-Deployment

- [ ] **Data Quality**
  - [ ] Documents cleaned and preprocessed
  - [ ] Chunking strategy optimized
  - [ ] Metadata properly structured
  - [ ] Deduplication implemented

- [ ] **Retrieval**
  - [ ] Embedding model selected
  - [ ] Vector database configured
  - [ ] Similarity threshold tuned
  - [ ] Hybrid search implemented
  - [ ] Reranking configured

- [ ] **Generation**
  - [ ] System prompts optimized
  - [ ] Temperature tuned
  - [ ] Citation format defined
  - [ ] Fallback responses configured

- [ ] **Evaluation**
  - [ ] Test dataset created
  - [ ] Metrics implemented
  - [ ] Baseline established
  - [ ] Evaluation pipeline automated

### Post-Deployment

- [ ] **Monitoring**
  - [ ] Retrieval quality tracked
  - [ ] Generation quality tracked
  - [ ] Latency monitored
  - [ ] Cost monitored

- [ ] **Optimization**
  - [ ] Cache hit rate optimized
  - [ ] Query patterns analyzed
  - [ ] Model selection reviewed
  - [ ] Chunking strategy refined

---

## Additional Resources

- [LangChain RAG](https://js.langchain.com/docs/use_cases/question_answering/)
- [Pinecone RAG Guide](https://www.pinecone.io/learn/retrieval-augmented-generation/)
- [RAGAS Framework](https://github.com/explodinggradients/ragas)

---

> **Note:** RAG is rapidly evolving. Focus on evaluation and continuous improvement for production success.
