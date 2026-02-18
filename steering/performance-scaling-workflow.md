# Performance & Scaling Workflow

## When to Use This Workflow

Activate when user:
- Optimizes application performance
- Plans scaling strategies
- Debugs slow queries or endpoints
- Implements caching
- Designs load balancing
- Analyzes bottlenecks

---

## Production-Grade Performance Optimization

### Phase 1: Performance Analysis

**Identify Bottleneck Type:**

```typescript
// utils/performance-profiler.ts
export class PerformanceProfiler {
  static async profileEndpoint(
    name: string,
    fn: () => Promise<any>
  ): Promise<{
    result: any;
    duration: number;
    memory: { before: number; after: number; delta: number };
  }> {
    const memBefore = process.memoryUsage().heapUsed;
    const start = performance.now();

    const result = await fn();

    const end = performance.now();
    const memAfter = process.memoryUsage().heapUsed;

    const profile = {
      result,
      duration: end - start,
      memory: {
        before: memBefore,
        after: memAfter,
        delta: memAfter - memBefore,
      },
    };

    console.log(`[${name}] Duration: ${profile.duration.toFixed(2)}ms`);
    console.log(`[${name}] Memory: ${(profile.memory.delta / 1024 / 1024).toFixed(2)}MB`);

    return profile;
  }

  static async profileDatabase(
    query: string,
    params: any[]
  ): Promise<{ rows: any[]; duration: number }> {
    const start = performance.now();
    const rows = await db.query(query, params);
    const duration = performance.now() - start;

    if (duration > 100) {
      console.warn(`Slow query (${duration.toFixed(2)}ms): ${query}`);
    }

    return { rows, duration };
  }
}
```

**CPU vs I/O Bound Detection:**

```typescript
// Middleware to detect bottleneck type
export function performanceMiddleware(
  req: Request,
  res: Response,
  next: NextFunction
) {
  const start = process.hrtime.bigint();
  const cpuStart = process.cpuUsage();

  res.on('finish', () => {
    const end = process.hrtime.bigint();
    const cpuEnd = process.cpuUsage(cpuStart);

    const totalTime = Number(end - start) / 1_000_000; // Convert to ms
    const cpuTime = (cpuEnd.user + cpuEnd.system) / 1000; // Convert to ms

    const cpuPercent = (cpuTime / totalTime) * 100;

    if (cpuPercent > 70) {
      console.log(`CPU-bound: ${req.path} (${cpuPercent.toFixed(1)}% CPU)`);
    } else {
      console.log(`I/O-bound: ${req.path} (${cpuPercent.toFixed(1)}% CPU)`);
    }
  });

  next();
}
```

---

### Phase 2: Database Optimization

**Query Optimization:**

```typescript
// ❌ Bad: N+1 Query
async function getOrdersWithItems() {
  const orders = await db.order.findMany();
  
  for (const order of orders) {
    order.items = await db.orderItem.findMany({
      where: { orderId: order.id },
    });
  }
  
  return orders;
}

// ✅ Good: Single Query with Eager Loading
async function getOrdersWithItems() {
  return db.order.findMany({
    include: {
      items: {
        include: {
          product: true,
        },
      },
      user: {
        select: {
          id: true,
          name: true,
          email: true,
        },
      },
    },
  });
}

// ❌ Bad: Loading all data
async function searchProducts(query: string) {
  const allProducts = await db.product.findMany();
  return allProducts.filter(p => p.name.includes(query));
}

// ✅ Good: Database-level filtering
async function searchProducts(query: string, page: number = 1, limit: number = 20) {
  const skip = (page - 1) * limit;

  const [products, total] = await Promise.all([
    db.product.findMany({
      where: {
        name: {
          contains: query,
          mode: 'insensitive',
        },
      },
      skip,
      take: limit,
      orderBy: { createdAt: 'desc' },
    }),
    db.product.count({
      where: {
        name: {
          contains: query,
          mode: 'insensitive',
        },
      },
    }),
  ]);

  return {
    data: products,
    meta: {
      page,
      limit,
      total,
      totalPages: Math.ceil(total / limit),
    },
  };
}
```

**Connection Pooling:**

```typescript
// Optimized connection pool configuration
import { Pool } from 'pg';

const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT || '5432'),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  
  // Pool configuration
  min: 2,                    // Minimum connections
  max: 20,                   // Maximum connections
  idleTimeoutMillis: 30000,  // Close idle connections after 30s
  connectionTimeoutMillis: 2000, // Timeout if no connection available
  
  // Performance tuning
  statement_timeout: 30000,  // Query timeout (30s)
  query_timeout: 30000,
});

// Monitor pool health
pool.on('connect', () => {
  console.log('New database connection established');
});

pool.on('error', (err) => {
  console.error('Unexpected database error:', err);
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await pool.end();
});
```

**Database Indexing Strategy:**

```sql
-- Analyze query performance
EXPLAIN ANALYZE
SELECT * FROM orders 
WHERE user_id = '123' AND status = 'completed'
ORDER BY created_at DESC
LIMIT 20;

-- Create composite index for common query pattern
CREATE INDEX idx_orders_user_status_created 
ON orders(user_id, status, created_at DESC);

-- Partial index for active records only
CREATE INDEX idx_orders_active 
ON orders(user_id, created_at) 
WHERE deleted_at IS NULL;

-- Full-text search index
CREATE INDEX idx_products_search 
ON products 
USING GIN(to_tsvector('english', name || ' ' || description));
```

---

### Phase 3: Caching Strategy

**Multi-Layer Caching:**

```typescript
// services/cache.service.ts
import { Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';
import NodeCache from 'node-cache';

@Injectable()
export class CacheService {
  private redis: Redis;
  private memoryCache: NodeCache;

  constructor() {
    // Layer 1: In-memory cache (fastest, limited size)
    this.memoryCache = new NodeCache({
      stdTTL: 60,           // 1 minute default TTL
      checkperiod: 120,     // Check for expired keys every 2 minutes
      maxKeys: 1000,        // Maximum 1000 keys
    });

    // Layer 2: Redis cache (shared across instances)
    this.redis = new Redis({
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT || '6379'),
      password: process.env.REDIS_PASSWORD,
      retryStrategy: (times) => {
        const delay = Math.min(times * 50, 2000);
        return delay;
      },
    });
  }

  // Get with fallback to database
  async get<T>(
    key: string,
    fetchFn: () => Promise<T>,
    ttl: number = 300
  ): Promise<T> {
    // Try memory cache first
    const memCached = this.memoryCache.get<T>(key);
    if (memCached !== undefined) {
      return memCached;
    }

    // Try Redis cache
    const redisCached = await this.redis.get(key);
    if (redisCached) {
      const parsed = JSON.parse(redisCached) as T;
      // Store in memory cache for faster subsequent access
      this.memoryCache.set(key, parsed, Math.min(ttl, 60));
      return parsed;
    }

    // Cache miss - fetch from database
    const data = await fetchFn();

    // Store in both caches
    await Promise.all([
      this.redis.setex(key, ttl, JSON.stringify(data)),
      this.memoryCache.set(key, data, Math.min(ttl, 60)),
    ]);

    return data;
  }

  // Invalidate cache
  async invalidate(pattern: string): Promise<void> {
    // Clear memory cache
    this.memoryCache.flushAll();

    // Clear Redis cache
    const keys = await this.redis.keys(pattern);
    if (keys.length > 0) {
      await this.redis.del(...keys);
    }
  }

  // Cache-aside pattern
  async cacheAside<T>(
    key: string,
    fetchFn: () => Promise<T>,
    ttl: number = 300
  ): Promise<T> {
    return this.get(key, fetchFn, ttl);
  }

  // Write-through pattern
  async writeThrough<T>(
    key: string,
    data: T,
    saveFn: () => Promise<T>,
    ttl: number = 300
  ): Promise<T> {
    // Save to database
    const saved = await saveFn();

    // Update cache
    await Promise.all([
      this.redis.setex(key, ttl, JSON.stringify(saved)),
      this.memoryCache.set(key, saved, Math.min(ttl, 60)),
    ]);

    return saved;
  }
}
```

**HTTP Caching Headers:**

```typescript
// middleware/cache-control.middleware.ts
export function cacheControl(duration: number) {
  return (req: Request, res: Response, next: NextFunction) => {
    // Don't cache authenticated requests
    if (req.headers.authorization) {
      res.setHeader('Cache-Control', 'private, no-cache, no-store, must-revalidate');
      return next();
    }

    // Cache public resources
    res.setHeader('Cache-Control', `public, max-age=${duration}`);
    res.setHeader('Expires', new Date(Date.now() + duration * 1000).toUTCString());
    
    next();
  };
}

// Usage
app.get('/api/products', cacheControl(300), getProducts); // Cache for 5 minutes
app.get('/api/static-content', cacheControl(86400), getStaticContent); // Cache for 24 hours
```

---

### Phase 4: API Response Optimization

**Pagination:**

```typescript
// utils/pagination.ts
export interface PaginationOptions {
  page: number;
  limit: number;
  sortBy?: string;
  sortOrder?: 'asc' | 'desc';
}

export interface PaginatedResponse<T> {
  data: T[];
  meta: {
    page: number;
    limit: number;
    total: number;
    totalPages: number;
    hasNextPage: boolean;
    hasPreviousPage: boolean;
  };
}

export async function paginate<T>(
  query: any,
  options: PaginationOptions
): Promise<PaginatedResponse<T>> {
  const { page, limit, sortBy = 'createdAt', sortOrder = 'desc' } = options;
  const skip = (page - 1) * limit;

  const [data, total] = await Promise.all([
    query
      .skip(skip)
      .take(limit)
      .orderBy({ [sortBy]: sortOrder }),
    query.count(),
  ]);

  const totalPages = Math.ceil(total / limit);

  return {
    data,
    meta: {
      page,
      limit,
      total,
      totalPages,
      hasNextPage: page < totalPages,
      hasPreviousPage: page > 1,
    },
  };
}
```

**Field Selection:**

```typescript
// Allow clients to select only needed fields
app.get('/api/users', async (req, res) => {
  const fields = req.query.fields?.split(',') || ['id', 'name', 'email'];
  
  const users = await db.user.findMany({
    select: fields.reduce((acc, field) => {
      acc[field] = true;
      return acc;
    }, {} as any),
  });

  res.json(users);
});

// Usage: GET /api/users?fields=id,name,email
```

**Response Compression:**

```typescript
import compression from 'compression';

app.use(compression({
  level: 6,                    // Compression level (0-9)
  threshold: 1024,             // Only compress responses > 1KB
  filter: (req, res) => {
    // Don't compress if client doesn't support it
    if (req.headers['x-no-compression']) {
      return false;
    }
    return compression.filter(req, res);
  },
}));
```

---

### Phase 5: Load Balancing

**Nginx Load Balancer:**

```nginx
# nginx.conf
upstream backend {
    least_conn;  # Use least connections algorithm
    
    server backend1:4000 weight=3 max_fails=3 fail_timeout=30s;
    server backend2:4000 weight=3 max_fails=3 fail_timeout=30s;
    server backend3:4000 weight=2 max_fails=3 fail_timeout=30s;
    
    keepalive 32;  # Keep connections alive
}

server {
    listen 80;
    server_name api.example.com;

    location / {
        proxy_pass http://backend;
        proxy_http_version 1.1;
        
        # Headers
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # Buffering
        proxy_buffering on;
        proxy_buffer_size 4k;
        proxy_buffers 8 4k;
        
        # Keep-alive
        proxy_set_header Connection "";
    }

    # Health check endpoint
    location /health {
        access_log off;
        proxy_pass http://backend/health;
    }
}
```

**Application-Level Load Balancing:**

```typescript
// cluster.ts - Use Node.js cluster module
import cluster from 'cluster';
import os from 'os';

if (cluster.isPrimary) {
  const numCPUs = os.cpus().length;
  console.log(`Master process ${process.pid} is running`);
  console.log(`Forking ${numCPUs} workers...`);

  // Fork workers
  for (let i = 0; i < numCPUs; i++) {
    cluster.fork();
  }

  // Restart worker if it dies
  cluster.on('exit', (worker, code, signal) => {
    console.log(`Worker ${worker.process.pid} died. Restarting...`);
    cluster.fork();
  });
} else {
  // Workers share the same port
  import('./main').then(({ bootstrap }) => {
    bootstrap();
  });

  console.log(`Worker ${process.pid} started`);
}
```

---

### Phase 6: Horizontal Scaling

**Stateless Application Design:**

```typescript
// ❌ Bad: Storing state in memory
const sessions = new Map(); // Lost when instance restarts

app.post('/login', (req, res) => {
  const sessionId = generateId();
  sessions.set(sessionId, { userId: req.body.userId });
  res.json({ sessionId });
});

// ✅ Good: Store state in Redis
import { Redis } from 'ioredis';
const redis = new Redis();

app.post('/login', async (req, res) => {
  const sessionId = generateId();
  await redis.setex(
    `session:${sessionId}`,
    3600,
    JSON.stringify({ userId: req.body.userId })
  );
  res.json({ sessionId });
});
```

**Session Management:**

```typescript
// services/session.service.ts
import { Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';

@Injectable()
export class SessionService {
  private redis: Redis;

  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT || '6379'),
    });
  }

  async createSession(userId: string, data: any): Promise<string> {
    const sessionId = this.generateSessionId();
    const sessionData = {
      userId,
      ...data,
      createdAt: Date.now(),
    };

    await this.redis.setex(
      `session:${sessionId}`,
      86400, // 24 hours
      JSON.stringify(sessionData)
    );

    return sessionId;
  }

  async getSession(sessionId: string): Promise<any | null> {
    const data = await this.redis.get(`session:${sessionId}`);
    return data ? JSON.parse(data) : null;
  }

  async deleteSession(sessionId: string): Promise<void> {
    await this.redis.del(`session:${sessionId}`);
  }

  async refreshSession(sessionId: string): Promise<void> {
    await this.redis.expire(`session:${sessionId}`, 86400);
  }

  private generateSessionId(): string {
    return crypto.randomBytes(32).toString('hex');
  }
}
```

---

### Phase 7: CDN Integration

**Static Asset Optimization:**

```typescript
// next.config.js
module.exports = {
  images: {
    domains: ['cdn.example.com'],
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2048, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
  
  // Use CDN for static assets
  assetPrefix: process.env.NODE_ENV === 'production' 
    ? 'https://cdn.example.com' 
    : '',
};
```

**CloudFront Configuration (AWS):**

```typescript
// Upload to S3 with proper cache headers
import { S3Client, PutObjectCommand } from '@aws-sdk/client-s3';

const s3 = new S3Client({ region: 'us-east-1' });

async function uploadToS3(file: Buffer, key: string, contentType: string) {
  await s3.send(new PutObjectCommand({
    Bucket: 'my-bucket',
    Key: key,
    Body: file,
    ContentType: contentType,
    CacheControl: 'public, max-age=31536000, immutable', // 1 year
    Metadata: {
      'uploaded-at': new Date().toISOString(),
    },
  }));

  return `https://cdn.example.com/${key}`;
}
```

---

### Phase 8: Monitoring & Metrics

**Performance Monitoring:**

```typescript
// services/metrics.service.ts
import { Injectable } from '@nestjs/common';
import { Counter, Histogram, Registry } from 'prom-client';

@Injectable()
export class MetricsService {
  private registry: Registry;
  private httpRequestDuration: Histogram;
  private httpRequestTotal: Counter;
  private databaseQueryDuration: Histogram;

  constructor() {
    this.registry = new Registry();

    // HTTP request duration
    this.httpRequestDuration = new Histogram({
      name: 'http_request_duration_seconds',
      help: 'Duration of HTTP requests in seconds',
      labelNames: ['method', 'route', 'status_code'],
      buckets: [0.1, 0.5, 1, 2, 5],
      registers: [this.registry],
    });

    // HTTP request count
    this.httpRequestTotal = new Counter({
      name: 'http_requests_total',
      help: 'Total number of HTTP requests',
      labelNames: ['method', 'route', 'status_code'],
      registers: [this.registry],
    });

    // Database query duration
    this.databaseQueryDuration = new Histogram({
      name: 'database_query_duration_seconds',
      help: 'Duration of database queries in seconds',
      labelNames: ['operation'],
      buckets: [0.01, 0.05, 0.1, 0.5, 1],
      registers: [this.registry],
    });
  }

  recordHttpRequest(method: string, route: string, statusCode: number, duration: number) {
    this.httpRequestDuration.observe(
      { method, route, status_code: statusCode },
      duration / 1000
    );
    this.httpRequestTotal.inc({ method, route, status_code: statusCode });
  }

  recordDatabaseQuery(operation: string, duration: number) {
    this.databaseQueryDuration.observe({ operation }, duration / 1000);
  }

  async getMetrics(): Promise<string> {
    return this.registry.metrics();
  }
}
```

---

## Production Checklist

Before optimizing performance:

- [ ] Identify bottleneck type (CPU vs I/O)
- [ ] Database queries optimized
- [ ] Indexes created for common queries
- [ ] N+1 queries eliminated
- [ ] Caching strategy implemented
- [ ] Connection pooling configured
- [ ] Pagination implemented
- [ ] Response compression enabled
- [ ] Load balancing configured
- [ ] Horizontal scaling possible (stateless)
- [ ] CDN configured for static assets
- [ ] Monitoring and metrics setup
- [ ] Performance budgets defined
- [ ] Load testing completed
- [ ] Auto-scaling configured

---

This workflow ensures production-grade performance with scalability and reliability.
