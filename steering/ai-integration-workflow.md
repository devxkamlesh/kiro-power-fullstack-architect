# AI Integration Workflow

## When to Use This Workflow

Activate when user:
- Integrates LLM APIs (OpenAI, Anthropic)
- Builds RAG systems
- Implements vector search
- Designs AI-powered features
- Optimizes AI costs
- Plans embedding pipelines

---

## Production-Grade AI Integration

### Phase 1: RAG System Architecture

**Complete RAG System Structure:**

```
ai-system/
├── services/
│   ├── embedding.service.ts      # Generate embeddings
│   ├── vector.service.ts         # Vector database operations
│   ├── llm.service.ts            # LLM API calls
│   └── rag.service.ts            # RAG orchestration
├── pipelines/
│   ├── ingestion.pipeline.ts     # Document ingestion
│   ├── chunking.pipeline.ts      # Text chunking
│   └── retrieval.pipeline.ts     # Retrieval logic
├── utils/
│   ├── text-splitter.ts          # Text splitting utilities
│   ├── token-counter.ts          # Token counting
│   └── prompt-builder.ts         # Prompt templates
└── types/
    └── ai.types.ts               # TypeScript types
```

---

### Phase 2: Embedding Service

```typescript
// services/embedding.service.ts
import { Injectable } from '@nestjs/common';
import OpenAI from 'openai';

@Injectable()
export class EmbeddingService {
  private openai: OpenAI;
  private readonly model = 'text-embedding-3-small'; // 1536 dimensions, cheaper
  // Alternative: 'text-embedding-3-large' for better quality

  constructor() {
    this.openai = new OpenAI({
      apiKey: process.env.OPENAI_API_KEY,
    });
  }

  async generateEmbedding(text: string): Promise<number[]> {
    try {
      const response = await this.openai.embeddings.create({
        model: this.model,
        input: text,
        encoding_format: 'float',
      });

      return response.data[0].embedding;
    } catch (error) {
      console.error('Embedding generation failed:', error);
      throw new Error('Failed to generate embedding');
    }
  }

  async generateBatchEmbeddings(texts: string[]): Promise<number[][]> {
    // OpenAI allows up to 2048 inputs per request
    const batchSize = 2048;
    const batches: string[][] = [];

    for (let i = 0; i < texts.length; i += batchSize) {
      batches.push(texts.slice(i, i + batchSize));
    }

    const allEmbeddings: number[][] = [];

    for (const batch of batches) {
      try {
        const response = await this.openai.embeddings.create({
          model: this.model,
          input: batch,
          encoding_format: 'float',
        });

        allEmbeddings.push(...response.data.map(d => d.embedding));
      } catch (error) {
        console.error('Batch embedding failed:', error);
        throw error;
      }
    }

    return allEmbeddings;
  }

  // Calculate cosine similarity between two embeddings
  cosineSimilarity(a: number[], b: number[]): number {
    const dotProduct = a.reduce((sum, val, i) => sum + val * b[i], 0);
    const magnitudeA = Math.sqrt(a.reduce((sum, val) => sum + val * val, 0));
    const magnitudeB = Math.sqrt(b.reduce((sum, val) => sum + val * val, 0));
    return dotProduct / (magnitudeA * magnitudeB);
  }
}
```

---

### Phase 3: Vector Database Integration

**Pinecone Integration:**

```typescript
// services/vector.service.ts
import { Injectable } from '@nestjs/common';
import { Pinecone } from '@pinecone-database/pinecone';

interface VectorMetadata {
  text: string;
  source: string;
  timestamp: number;
  [key: string]: any;
}

@Injectable()
export class VectorService {
  private pinecone: Pinecone;
  private indexName = 'documents';

  constructor() {
    this.pinecone = new Pinecone({
      apiKey: process.env.PINECONE_API_KEY,
    });
  }

  async upsertVectors(
    vectors: Array<{
      id: string;
      values: number[];
      metadata: VectorMetadata;
    }>
  ) {
    const index = this.pinecone.index(this.indexName);

    // Upsert in batches of 100
    const batchSize = 100;
    for (let i = 0; i < vectors.length; i += batchSize) {
      const batch = vectors.slice(i, i + batchSize);
      await index.upsert(batch);
    }
  }

  async queryVectors(
    queryVector: number[],
    topK: number = 5,
    filter?: Record<string, any>
  ) {
    const index = this.pinecone.index(this.indexName);

    const results = await index.query({
      vector: queryVector,
      topK,
      includeMetadata: true,
      filter,
    });

    return results.matches.map(match => ({
      id: match.id,
      score: match.score,
      text: match.metadata?.text as string,
      source: match.metadata?.source as string,
      metadata: match.metadata,
    }));
  }

  async deleteVectors(ids: string[]) {
    const index = this.pinecone.index(this.indexName);
    await index.deleteMany(ids);
  }

  async deleteByFilter(filter: Record<string, any>) {
    const index = this.pinecone.index(this.indexName);
    await index.deleteMany({ filter });
  }
}
```

**PostgreSQL pgvector (Alternative):**

```typescript
// services/vector-pg.service.ts
import { Injectable } from '@nestjs/common';
import { Pool } from 'pg';

@Injectable()
export class VectorPgService {
  private pool: Pool;

  constructor() {
    this.pool = new Pool({
      connectionString: process.env.DATABASE_URL,
    });

    this.initializeExtension();
  }

  private async initializeExtension() {
    await this.pool.query('CREATE EXTENSION IF NOT EXISTS vector');
    
    // Create table with vector column
    await this.pool.query(`
      CREATE TABLE IF NOT EXISTS document_embeddings (
        id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
        content TEXT NOT NULL,
        embedding vector(1536),
        metadata JSONB,
        created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
      )
    `);

    // Create index for fast similarity search
    await this.pool.query(`
      CREATE INDEX IF NOT EXISTS embedding_idx 
      ON document_embeddings 
      USING ivfflat (embedding vector_cosine_ops)
      WITH (lists = 100)
    `);
  }

  async upsertVector(
    content: string,
    embedding: number[],
    metadata?: Record<string, any>
  ) {
    const query = `
      INSERT INTO document_embeddings (content, embedding, metadata)
      VALUES ($1, $2, $3)
      RETURNING id
    `;

    const result = await this.pool.query(query, [
      content,
      JSON.stringify(embedding),
      metadata ? JSON.stringify(metadata) : null,
    ]);

    return result.rows[0].id;
  }

  async searchSimilar(
    queryEmbedding: number[],
    limit: number = 5,
    threshold: number = 0.7
  ) {
    const query = `
      SELECT 
        id,
        content,
        metadata,
        1 - (embedding <=> $1::vector) AS similarity
      FROM document_embeddings
      WHERE 1 - (embedding <=> $1::vector) > $2
      ORDER BY embedding <=> $1::vector
      LIMIT $3
    `;

    const result = await this.pool.query(query, [
      JSON.stringify(queryEmbedding),
      threshold,
      limit,
    ]);

    return result.rows;
  }
}
```

---

### Phase 4: Text Chunking Strategy

```typescript
// utils/text-splitter.ts
export class TextSplitter {
  private chunkSize: number;
  private chunkOverlap: number;

  constructor(chunkSize: number = 1000, chunkOverlap: number = 200) {
    this.chunkSize = chunkSize;
    this.chunkOverlap = chunkOverlap;
  }

  // Split by character count
  splitByCharacters(text: string): string[] {
    const chunks: string[] = [];
    let start = 0;

    while (start < text.length) {
      const end = start + this.chunkSize;
      chunks.push(text.slice(start, end));
      start = end - this.chunkOverlap;
    }

    return chunks;
  }

  // Split by sentences (better for semantic coherence)
  splitBySentences(text: string): string[] {
    const sentences = text.match(/[^.!?]+[.!?]+/g) || [text];
    const chunks: string[] = [];
    let currentChunk = '';

    for (const sentence of sentences) {
      if ((currentChunk + sentence).length > this.chunkSize) {
        if (currentChunk) {
          chunks.push(currentChunk.trim());
        }
        currentChunk = sentence;
      } else {
        currentChunk += sentence;
      }
    }

    if (currentChunk) {
      chunks.push(currentChunk.trim());
    }

    return chunks;
  }

  // Split by paragraphs (best for documents)
  splitByParagraphs(text: string): string[] {
    const paragraphs = text.split(/\n\n+/);
    const chunks: string[] = [];
    let currentChunk = '';

    for (const paragraph of paragraphs) {
      if ((currentChunk + paragraph).length > this.chunkSize) {
        if (currentChunk) {
          chunks.push(currentChunk.trim());
        }
        currentChunk = paragraph;
      } else {
        currentChunk += (currentChunk ? '\n\n' : '') + paragraph;
      }
    }

    if (currentChunk) {
      chunks.push(currentChunk.trim());
    }

    return chunks;
  }

  // Markdown-aware splitting
  splitMarkdown(text: string): string[] {
    const sections = text.split(/^#{1,6}\s/gm);
    const chunks: string[] = [];
    let currentChunk = '';

    for (const section of sections) {
      if ((currentChunk + section).length > this.chunkSize) {
        if (currentChunk) {
          chunks.push(currentChunk.trim());
        }
        currentChunk = section;
      } else {
        currentChunk += section;
      }
    }

    if (currentChunk) {
      chunks.push(currentChunk.trim());
    }

    return chunks;
  }
}
```

---

### Phase 5: RAG Orchestration

```typescript
// services/rag.service.ts
import { Injectable } from '@nestjs/common';
import { EmbeddingService } from './embedding.service';
import { VectorService } from './vector.service';
import { LLMService } from './llm.service';

@Injectable()
export class RAGService {
  constructor(
    private embeddingService: EmbeddingService,
    private vectorService: VectorService,
    private llmService: LLMService,
  ) {}

  async ingestDocument(
    content: string,
    metadata: Record<string, any>
  ): Promise<void> {
    // 1. Split text into chunks
    const splitter = new TextSplitter(1000, 200);
    const chunks = splitter.splitBySentences(content);

    // 2. Generate embeddings for each chunk
    const embeddings = await this.embeddingService.generateBatchEmbeddings(chunks);

    // 3. Store in vector database
    const vectors = chunks.map((chunk, index) => ({
      id: `${metadata.documentId}-chunk-${index}`,
      values: embeddings[index],
      metadata: {
        text: chunk,
        ...metadata,
        chunkIndex: index,
      },
    }));

    await this.vectorService.upsertVectors(vectors);
  }

  async query(
    question: string,
    options?: {
      topK?: number;
      filter?: Record<string, any>;
      temperature?: number;
    }
  ): Promise<{
    answer: string;
    sources: Array<{ text: string; source: string; score: number }>;
  }> {
    const { topK = 5, filter, temperature = 0.7 } = options || {};

    // 1. Generate embedding for question
    const questionEmbedding = await this.embeddingService.generateEmbedding(question);

    // 2. Retrieve relevant chunks
    const relevantChunks = await this.vectorService.queryVectors(
      questionEmbedding,
      topK,
      filter
    );

    // 3. Build context from retrieved chunks
    const context = relevantChunks
      .map((chunk, i) => `[${i + 1}] ${chunk.text}`)
      .join('\n\n');

    // 4. Generate answer using LLM
    const prompt = this.buildRAGPrompt(question, context);
    const answer = await this.llmService.generateCompletion(prompt, {
      temperature,
      maxTokens: 500,
    });

    return {
      answer,
      sources: relevantChunks.map(chunk => ({
        text: chunk.text,
        source: chunk.source,
        score: chunk.score || 0,
      })),
    };
  }

  private buildRAGPrompt(question: string, context: string): string {
    return `You are a helpful assistant. Answer the question based on the provided context.

Context:
${context}

Question: ${question}

Instructions:
- Answer based only on the provided context
- If the context doesn't contain enough information, say "I don't have enough information to answer that"
- Cite sources using [1], [2], etc. when referencing specific information
- Be concise and accurate

Answer:`;
  }
}
```

---

### Phase 6: LLM Service with Caching

```typescript
// services/llm.service.ts
import { Injectable } from '@nestjs/common';
import OpenAI from 'openai';
import { Redis } from 'ioredis';
import crypto from 'crypto';

@Injectable()
export class LLMService {
  private openai: OpenAI;
  private redis: Redis;

  constructor() {
    this.openai = new OpenAI({
      apiKey: process.env.OPENAI_API_KEY,
    });

    this.redis = new Redis({
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT || '6379'),
    });
  }

  async generateCompletion(
    prompt: string,
    options?: {
      model?: string;
      temperature?: number;
      maxTokens?: number;
      useCache?: boolean;
    }
  ): Promise<string> {
    const {
      model = 'gpt-4-turbo-preview',
      temperature = 0.7,
      maxTokens = 1000,
      useCache = true,
    } = options || {};

    // Check cache
    if (useCache) {
      const cacheKey = this.getCacheKey(prompt, model, temperature);
      const cached = await this.redis.get(cacheKey);
      
      if (cached) {
        console.log('Cache hit for LLM response');
        return cached;
      }
    }

    // Generate completion
    const response = await this.openai.chat.completions.create({
      model,
      messages: [{ role: 'user', content: prompt }],
      temperature,
      max_tokens: maxTokens,
    });

    const completion = response.choices[0].message.content || '';

    // Cache response for 1 hour
    if (useCache) {
      const cacheKey = this.getCacheKey(prompt, model, temperature);
      await this.redis.setex(cacheKey, 3600, completion);
    }

    return completion;
  }

  async generateStreamingCompletion(
    prompt: string,
    onChunk: (chunk: string) => void,
    options?: {
      model?: string;
      temperature?: number;
      maxTokens?: number;
    }
  ): Promise<void> {
    const {
      model = 'gpt-4-turbo-preview',
      temperature = 0.7,
      maxTokens = 1000,
    } = options || {};

    const stream = await this.openai.chat.completions.create({
      model,
      messages: [{ role: 'user', content: prompt }],
      temperature,
      max_tokens: maxTokens,
      stream: true,
    });

    for await (const chunk of stream) {
      const content = chunk.choices[0]?.delta?.content || '';
      if (content) {
        onChunk(content);
      }
    }
  }

  private getCacheKey(prompt: string, model: string, temperature: number): string {
    const hash = crypto
      .createHash('sha256')
      .update(`${prompt}-${model}-${temperature}`)
      .digest('hex');
    return `llm:cache:${hash}`;
  }

  // Token counting (approximate)
  estimateTokens(text: string): number {
    // Rough estimate: 1 token ≈ 4 characters
    return Math.ceil(text.length / 4);
  }

  // Cost estimation
  estimateCost(
    inputTokens: number,
    outputTokens: number,
    model: string = 'gpt-4-turbo-preview'
  ): number {
    const pricing: Record<string, { input: number; output: number }> = {
      'gpt-4-turbo-preview': { input: 0.01, output: 0.03 }, // per 1K tokens
      'gpt-3.5-turbo': { input: 0.0005, output: 0.0015 },
      'text-embedding-3-small': { input: 0.00002, output: 0 },
    };

    const modelPricing = pricing[model] || pricing['gpt-4-turbo-preview'];
    
    return (
      (inputTokens / 1000) * modelPricing.input +
      (outputTokens / 1000) * modelPricing.output
    );
  }
}
```

---

### Phase 7: Prompt Engineering

```typescript
// utils/prompt-builder.ts
export class PromptBuilder {
  // System prompts for different use cases
  static readonly SYSTEM_PROMPTS = {
    assistant: 'You are a helpful, accurate, and concise assistant.',
    coder: 'You are an expert programmer. Provide clean, efficient code with explanations.',
    analyst: 'You are a data analyst. Provide insights based on data and context.',
    summarizer: 'You are a summarization expert. Create concise, accurate summaries.',
  };

  // Few-shot examples
  static buildFewShotPrompt(
    task: string,
    examples: Array<{ input: string; output: string }>,
    newInput: string
  ): string {
    const exampleText = examples
      .map((ex, i) => `Example ${i + 1}:\nInput: ${ex.input}\nOutput: ${ex.output}`)
      .join('\n\n');

    return `${task}

${exampleText}

Now, process this input:
Input: ${newInput}
Output:`;
  }

  // Chain-of-thought prompting
  static buildCoTPrompt(question: string): string {
    return `${question}

Let's approach this step-by-step:
1) First, let's identify the key information
2) Then, let's reason through the problem
3) Finally, let's arrive at the answer

Step-by-step reasoning:`;
  }

  // Structured output prompting
  static buildStructuredPrompt(
    task: string,
    outputFormat: Record<string, string>
  ): string {
    const formatDescription = Object.entries(outputFormat)
      .map(([key, description]) => `- ${key}: ${description}`)
      .join('\n');

    return `${task}

Provide your response in the following JSON format:
${formatDescription}

Response:`;
  }
}
```

---

### Phase 8: Cost Optimization

```typescript
// services/ai-cost-optimizer.service.ts
import { Injectable } from '@nestjs/common';

@Injectable()
export class AICostOptimizerService {
  // Use cheaper models for simple tasks
  selectModel(taskComplexity: 'simple' | 'medium' | 'complex'): string {
    const modelMap = {
      simple: 'gpt-3.5-turbo',      // $0.0005/1K input tokens
      medium: 'gpt-4-turbo-preview', // $0.01/1K input tokens
      complex: 'gpt-4',              // $0.03/1K input tokens
    };

    return modelMap[taskComplexity];
  }

  // Truncate context to fit within token limits
  truncateContext(
    context: string,
    maxTokens: number = 4000
  ): string {
    const estimatedTokens = Math.ceil(context.length / 4);
    
    if (estimatedTokens <= maxTokens) {
      return context;
    }

    const ratio = maxTokens / estimatedTokens;
    const targetLength = Math.floor(context.length * ratio);
    
    return context.slice(0, targetLength) + '...';
  }

  // Batch similar requests
  async batchRequests<T>(
    items: T[],
    processor: (batch: T[]) => Promise<any>,
    batchSize: number = 10
  ): Promise<any[]> {
    const results: any[] = [];

    for (let i = 0; i < items.length; i += batchSize) {
      const batch = items.slice(i, i + batchSize);
      const batchResults = await processor(batch);
      results.push(...batchResults);
    }

    return results;
  }
}
```

---

## Production Checklist

Before deploying AI features:

- [ ] API keys secured in environment variables
- [ ] Rate limiting implemented
- [ ] Response caching configured
- [ ] Error handling for API failures
- [ ] Token counting and cost tracking
- [ ] Fallback strategies for API downtime
- [ ] User input sanitization
- [ ] Output validation
- [ ] Monitoring and logging
- [ ] Cost alerts configured
- [ ] Vector database indexed
- [ ] Embedding model selected
- [ ] Chunk size optimized
- [ ] Prompt templates tested
- [ ] Streaming implemented for long responses

---

This workflow ensures production-grade AI integration with cost optimization and reliability.
