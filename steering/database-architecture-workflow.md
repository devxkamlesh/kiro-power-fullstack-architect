# Database Architecture Workflow

## When to Use This Workflow

Activate when user:
- Designs database schemas
- Optimizes database queries
- Plans data models
- Implements database migrations
- Designs indexes
- Plans caching strategies

---

## Production-Grade Database Architecture

### Phase 1: Schema Design

**Entity Relationship Design:**

```sql
-- Users Table
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  name VARCHAR(255) NOT NULL,
  role VARCHAR(50) DEFAULT 'user',
  email_verified BOOLEAN DEFAULT FALSE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  deleted_at TIMESTAMP NULL
);

-- Products Table
CREATE TABLE products (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  description TEXT,
  price DECIMAL(10, 2) NOT NULL,
  stock_quantity INTEGER DEFAULT 0,
  category_id UUID REFERENCES categories(id),
  created_by UUID REFERENCES users(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Orders Table
CREATE TABLE orders (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id),
  total_amount DECIMAL(10, 2) NOT NULL,
  status VARCHAR(50) DEFAULT 'pending',
  payment_status VARCHAR(50) DEFAULT 'unpaid',
  shipping_address JSONB,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  updated_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Order Items Table (Many-to-Many)
CREATE TABLE order_items (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  order_id UUID NOT NULL REFERENCES orders(id) ON DELETE CASCADE,
  product_id UUID NOT NULL REFERENCES products(id),
  quantity INTEGER NOT NULL,
  price_at_purchase DECIMAL(10, 2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

-- Categories Table
CREATE TABLE categories (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  name VARCHAR(255) NOT NULL,
  slug VARCHAR(255) UNIQUE NOT NULL,
  parent_id UUID REFERENCES categories(id),
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

**Normalization Guidelines:**

**1NF (First Normal Form):**
- Atomic values (no arrays in columns)
- Each column has unique name
- Order doesn't matter

**2NF (Second Normal Form):**
- Must be in 1NF
- No partial dependencies
- All non-key attributes depend on entire primary key

**3NF (Third Normal Form):**
- Must be in 2NF
- No transitive dependencies
- Non-key attributes depend only on primary key

**When to Denormalize:**
- Read-heavy workloads
- Complex joins affecting performance
- Reporting/analytics tables
- Caching layer

---

### Phase 2: Index Optimization

**Index Strategy:**

```sql
-- Primary Key Indexes (automatic)
-- Already created with PRIMARY KEY constraint

-- Foreign Key Indexes (important for joins)
CREATE INDEX idx_products_category_id ON products(category_id);
CREATE INDEX idx_orders_user_id ON orders(user_id);
CREATE INDEX idx_order_items_order_id ON order_items(order_id);
CREATE INDEX idx_order_items_product_id ON order_items(product_id);

-- Unique Indexes (for unique constraints)
CREATE UNIQUE INDEX idx_users_email ON users(email);
CREATE UNIQUE INDEX idx_categories_slug ON categories(slug);

-- Composite Indexes (for multi-column queries)
CREATE INDEX idx_orders_user_status ON orders(user_id, status);
CREATE INDEX idx_products_category_price ON products(category_id, price);

-- Partial Indexes (for filtered queries)
CREATE INDEX idx_orders_pending ON orders(created_at) 
WHERE status = 'pending';

CREATE INDEX idx_users_active ON users(email) 
WHERE deleted_at IS NULL;

-- Full-Text Search Indexes
CREATE INDEX idx_products_search ON products 
USING GIN(to_tsvector('english', name || ' ' || description));

-- JSONB Indexes
CREATE INDEX idx_orders_shipping_address ON orders 
USING GIN(shipping_address);
```

**Index Decision Matrix:**

| Query Pattern | Index Type | Example |
|---------------|------------|---------|
| Equality (=) | B-tree | WHERE user_id = '123' |
| Range (<, >, BETWEEN) | B-tree | WHERE price > 100 |
| Multiple columns | Composite | WHERE category_id = 1 AND price > 50 |
| Text search | GIN | WHERE name LIKE '%search%' |
| JSONB queries | GIN | WHERE data @> '{"key": "value"}' |
| Partial data | Partial | WHERE status = 'active' |

**Index Monitoring:**

```sql
-- Find unused indexes
SELECT 
  schemaname,
  tablename,
  indexname,
  idx_scan,
  idx_tup_read,
  idx_tup_fetch
FROM pg_stat_user_indexes
WHERE idx_scan = 0
ORDER BY schemaname, tablename;

-- Find missing indexes (slow queries)
SELECT 
  schemaname,
  tablename,
  seq_scan,
  seq_tup_read,
  idx_scan,
  seq_tup_read / seq_scan AS avg_seq_tup_read
FROM pg_stat_user_tables
WHERE seq_scan > 0
ORDER BY seq_tup_read DESC
LIMIT 20;
```

---

### Phase 3: Query Optimization

**Optimized Query Patterns:**

```typescript
// ❌ Bad: N+1 Query Problem
async function getOrdersWithUsers() {
  const orders = await db.order.findMany();
  
  for (const order of orders) {
    order.user = await db.user.findUnique({ 
      where: { id: order.userId } 
    });
  }
  
  return orders;
}

// ✅ Good: Single Query with Join
async function getOrdersWithUsers() {
  return db.order.findMany({
    include: {
      user: true,
    },
  });
}

// ❌ Bad: Loading all data
async function getProducts() {
  return db.product.findMany(); // Could be millions of rows
}

// ✅ Good: Pagination
async function getProducts(page: number, limit: number) {
  const skip = (page - 1) * limit;
  
  const [products, total] = await Promise.all([
    db.product.findMany({
      skip,
      take: limit,
      orderBy: { createdAt: 'desc' },
    }),
    db.product.count(),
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

// ❌ Bad: Multiple separate queries
async function getDashboardData(userId: string) {
  const user = await db.user.findUnique({ where: { id: userId } });
  const orders = await db.order.findMany({ where: { userId } });
  const products = await db.product.findMany({ where: { createdBy: userId } });
  
  return { user, orders, products };
}

// ✅ Good: Parallel queries
async function getDashboardData(userId: string) {
  const [user, orders, products] = await Promise.all([
    db.user.findUnique({ where: { id: userId } }),
    db.order.findMany({ where: { userId } }),
    db.product.findMany({ where: { createdBy: userId } }),
  ]);
  
  return { user, orders, products };
}
```

**Query Performance Analysis:**

```sql
-- Explain query execution plan
EXPLAIN ANALYZE
SELECT 
  o.id,
  o.total_amount,
  u.name AS user_name,
  COUNT(oi.id) AS item_count
FROM orders o
JOIN users u ON o.user_id = u.id
JOIN order_items oi ON o.id = oi.order_id
WHERE o.status = 'completed'
GROUP BY o.id, u.name
ORDER BY o.created_at DESC
LIMIT 20;

-- Look for:
-- - Seq Scan (bad) vs Index Scan (good)
-- - High cost values
-- - Large row estimates
```

---

### Phase 4: Transaction Management

**ACID Transactions:**

```typescript
// Prisma Transaction Example
async function createOrderWithItems(
  userId: string,
  items: { productId: string; quantity: number }[]
) {
  return await prisma.$transaction(async (tx) => {
    // 1. Create order
    const order = await tx.order.create({
      data: {
        userId,
        status: 'pending',
        totalAmount: 0, // Will calculate
      },
    });

    let totalAmount = 0;

    // 2. Create order items and update stock
    for (const item of items) {
      // Get product with lock
      const product = await tx.product.findUnique({
        where: { id: item.productId },
      });

      if (!product) {
        throw new Error(`Product ${item.productId} not found`);
      }

      if (product.stockQuantity < item.quantity) {
        throw new Error(`Insufficient stock for ${product.name}`);
      }

      // Create order item
      await tx.orderItem.create({
        data: {
          orderId: order.id,
          productId: item.productId,
          quantity: item.quantity,
          priceAtPurchase: product.price,
        },
      });

      // Update stock
      await tx.product.update({
        where: { id: item.productId },
        data: {
          stockQuantity: {
            decrement: item.quantity,
          },
        },
      });

      totalAmount += product.price * item.quantity;
    }

    // 3. Update order total
    const updatedOrder = await tx.order.update({
      where: { id: order.id },
      data: { totalAmount },
      include: {
        items: {
          include: {
            product: true,
          },
        },
      },
    });

    return updatedOrder;
  });
}

// Raw SQL Transaction
async function transferFunds(fromUserId: string, toUserId: string, amount: number) {
  const client = await pool.connect();
  
  try {
    await client.query('BEGIN');

    // Deduct from sender
    const deductResult = await client.query(
      'UPDATE wallets SET balance = balance - $1 WHERE user_id = $2 AND balance >= $1 RETURNING balance',
      [amount, fromUserId]
    );

    if (deductResult.rows.length === 0) {
      throw new Error('Insufficient balance');
    }

    // Add to receiver
    await client.query(
      'UPDATE wallets SET balance = balance + $1 WHERE user_id = $2',
      [amount, toUserId]
    );

    // Record transaction
    await client.query(
      'INSERT INTO transactions (from_user_id, to_user_id, amount) VALUES ($1, $2, $3)',
      [fromUserId, toUserId, amount]
    );

    await client.query('COMMIT');
  } catch (error) {
    await client.query('ROLLBACK');
    throw error;
  } finally {
    client.release();
  }
}
```

**Transaction Isolation Levels:**

| Level | Dirty Read | Non-Repeatable Read | Phantom Read |
|-------|------------|---------------------|--------------|
| Read Uncommitted | ✅ Possible | ✅ Possible | ✅ Possible |
| Read Committed | ❌ Not Possible | ✅ Possible | ✅ Possible |
| Repeatable Read | ❌ Not Possible | ❌ Not Possible | ✅ Possible |
| Serializable | ❌ Not Possible | ❌ Not Possible | ❌ Not Possible |

---

### Phase 5: Caching Strategy

**Redis Caching Patterns:**

```typescript
import { Redis } from 'ioredis';

const redis = new Redis({
  host: process.env.REDIS_HOST,
  port: parseInt(process.env.REDIS_PORT || '6379'),
});

// Cache-Aside Pattern
async function getUser(userId: string) {
  const cacheKey = `user:${userId}`;
  
  // Try cache first
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }
  
  // Cache miss - fetch from database
  const user = await db.user.findUnique({ where: { id: userId } });
  
  if (user) {
    // Store in cache for 1 hour
    await redis.setex(cacheKey, 3600, JSON.stringify(user));
  }
  
  return user;
}

// Write-Through Pattern
async function updateUser(userId: string, data: any) {
  // Update database
  const user = await db.user.update({
    where: { id: userId },
    data,
  });
  
  // Update cache
  const cacheKey = `user:${userId}`;
  await redis.setex(cacheKey, 3600, JSON.stringify(user));
  
  return user;
}

// Cache Invalidation
async function deleteUser(userId: string) {
  // Delete from database
  await db.user.delete({ where: { id: userId } });
  
  // Invalidate cache
  await redis.del(`user:${userId}`);
}

// List Caching with Pagination
async function getProducts(page: number, limit: number) {
  const cacheKey = `products:page:${page}:limit:${limit}`;
  
  const cached = await redis.get(cacheKey);
  if (cached) {
    return JSON.parse(cached);
  }
  
  const skip = (page - 1) * limit;
  const products = await db.product.findMany({
    skip,
    take: limit,
    orderBy: { createdAt: 'desc' },
  });
  
  // Cache for 5 minutes
  await redis.setex(cacheKey, 300, JSON.stringify(products));
  
  return products;
}

// Bulk Cache Invalidation
async function invalidateProductCache() {
  const keys = await redis.keys('products:*');
  if (keys.length > 0) {
    await redis.del(...keys);
  }
}
```

**Caching Decision Matrix:**

| Data Type | Cache Duration | Invalidation Strategy |
|-----------|----------------|----------------------|
| User profiles | 1 hour | On update/delete |
| Product listings | 5 minutes | On product change |
| Static content | 24 hours | Manual/deploy |
| Session data | Session lifetime | On logout |
| API responses | 1-5 minutes | Time-based |

---

### Phase 6: Database Migrations

**Prisma Migration Example:**

```typescript
// prisma/migrations/20240101000000_add_user_roles/migration.sql

-- CreateEnum
CREATE TYPE "Role" AS ENUM ('USER', 'ADMIN', 'MANAGER');

-- AlterTable
ALTER TABLE "users" ADD COLUMN "role" "Role" NOT NULL DEFAULT 'USER';

-- CreateIndex
CREATE INDEX "users_role_idx" ON "users"("role");
```

**Migration Best Practices:**

```typescript
// ✅ Good: Backward compatible
// Step 1: Add new column (nullable)
ALTER TABLE users ADD COLUMN new_email VARCHAR(255);

// Step 2: Migrate data
UPDATE users SET new_email = email;

// Step 3: Make non-nullable
ALTER TABLE users ALTER COLUMN new_email SET NOT NULL;

// Step 4: Drop old column
ALTER TABLE users DROP COLUMN email;

// ❌ Bad: Breaking change
ALTER TABLE users DROP COLUMN email; // Breaks existing code immediately
```

---

### Phase 7: Connection Pooling

```typescript
// Prisma Connection Pool
import { PrismaClient } from '@prisma/client';

const prisma = new PrismaClient({
  datasources: {
    db: {
      url: process.env.DATABASE_URL,
    },
  },
  log: ['query', 'error', 'warn'],
});

// Connection pool configuration in DATABASE_URL
// postgresql://user:password@localhost:5432/db?connection_limit=10&pool_timeout=20

// Node-postgres Pool
import { Pool } from 'pg';

const pool = new Pool({
  host: process.env.DB_HOST,
  port: parseInt(process.env.DB_PORT || '5432'),
  database: process.env.DB_NAME,
  user: process.env.DB_USER,
  password: process.env.DB_PASSWORD,
  max: 20, // Maximum pool size
  idleTimeoutMillis: 30000, // Close idle clients after 30s
  connectionTimeoutMillis: 2000, // Return error after 2s if no connection available
});

// Graceful shutdown
process.on('SIGTERM', async () => {
  await pool.end();
  await prisma.$disconnect();
});
```

---

### Phase 8: Database Monitoring

```sql
-- Active connections
SELECT 
  count(*) AS total_connections,
  state,
  usename
FROM pg_stat_activity
GROUP BY state, usename;

-- Long-running queries
SELECT 
  pid,
  now() - query_start AS duration,
  state,
  query
FROM pg_stat_activity
WHERE state != 'idle'
  AND now() - query_start > interval '5 seconds'
ORDER BY duration DESC;

-- Database size
SELECT 
  pg_database.datname,
  pg_size_pretty(pg_database_size(pg_database.datname)) AS size
FROM pg_database
ORDER BY pg_database_size(pg_database.datname) DESC;

-- Table sizes
SELECT 
  schemaname,
  tablename,
  pg_size_pretty(pg_total_relation_size(schemaname||'.'||tablename)) AS size
FROM pg_tables
WHERE schemaname NOT IN ('pg_catalog', 'information_schema')
ORDER BY pg_total_relation_size(schemaname||'.'||tablename) DESC
LIMIT 20;

-- Cache hit ratio (should be > 99%)
SELECT 
  sum(heap_blks_read) AS heap_read,
  sum(heap_blks_hit) AS heap_hit,
  sum(heap_blks_hit) / (sum(heap_blks_hit) + sum(heap_blks_read)) AS ratio
FROM pg_statio_user_tables;
```

---

## Production Checklist

Before deploying database:

- [ ] Schema normalized appropriately
- [ ] Indexes created for all foreign keys
- [ ] Composite indexes for common queries
- [ ] Unique constraints on unique fields
- [ ] Transactions used for multi-step operations
- [ ] Connection pooling configured
- [ ] Caching strategy implemented
- [ ] Migration strategy defined
- [ ] Backup strategy configured
- [ ] Monitoring and alerting setup
- [ ] Query performance tested
- [ ] N+1 queries eliminated
- [ ] Pagination implemented
- [ ] Soft deletes considered
- [ ] Database credentials secured

---

This workflow ensures production-grade database architecture with performance, reliability, and scalability.
