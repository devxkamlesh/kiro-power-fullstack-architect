# Testing Strategy Workflow

## When to Use This Workflow

Activate when user:
- Implements unit tests
- Creates integration tests
- Designs E2E tests
- Plans testing strategy
- Implements test automation
- Debugs failing tests

---

## Production-Grade Testing Strategy

### Phase 1: Testing Pyramid

```
        /\
       /  \      E2E Tests (10%)
      /____\     - Full user flows
     /      \    - Critical paths
    /        \   
   /__________\  Integration Tests (30%)
  /            \ - API endpoints
 /              \- Database operations
/________________\ Unit Tests (60%)
                  - Business logic
                  - Utilities
                  - Pure functions
```

---

### Phase 2: Unit Testing

**Jest Configuration:**

```typescript
// jest.config.js
module.exports = {
  preset: 'ts-jest',
  testEnvironment: 'node',
  roots: ['<rootDir>/src'],
  testMatch: ['**/__tests__/**/*.ts', '**/?(*.)+(spec|test).ts'],
  collectCoverageFrom: [
    'src/**/*.ts',
    '!src/**/*.d.ts',
    '!src/**/*.interface.ts',
    '!src/**/index.ts',
  ],
  coverageThreshold: {
    global: {
      branches: 80,
      functions: 80,
      lines: 80,
      statements: 80,
    },
  },
  setupFilesAfterEnv: ['<rootDir>/src/test/setup.ts'],
};
```

**Unit Test Examples:**

```typescript
// services/user.service.spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { UserService } from './user.service';
import { PrismaService } from '../prisma/prisma.service';
import { NotFoundException, ConflictException } from '@nestjs/common';

describe('UserService', () => {
  let service: UserService;
  let prisma: PrismaService;

  beforeEach(async () => {
    const module: TestingModule = await Test.createTestingModule({
      providers: [
        UserService,
        {
          provide: PrismaService,
          useValue: {
            user: {
              findUnique: jest.fn(),
              findMany: jest.fn(),
              create: jest.fn(),
              update: jest.fn(),
              delete: jest.fn(),
            },
          },
        },
      ],
    }).compile();

    service = module.get<UserService>(UserService);
    prisma = module.get<PrismaService>(PrismaService);
  });

  afterEach(() => {
    jest.clearAllMocks();
  });

  describe('findOne', () => {
    it('should return a user when found', async () => {
      const mockUser = {
        id: '1',
        email: 'test@example.com',
        name: 'Test User',
      };

      jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(mockUser);

      const result = await service.findOne('1');

      expect(result).toEqual(mockUser);
      expect(prisma.user.findUnique).toHaveBeenCalledWith({
        where: { id: '1' },
      });
    });

    it('should throw NotFoundException when user not found', async () => {
      jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(null);

      await expect(service.findOne('999')).rejects.toThrow(NotFoundException);
    });
  });

  describe('create', () => {
    it('should create a new user', async () => {
      const createDto = {
        email: 'new@example.com',
        name: 'New User',
        password: 'password123',
      };

      const mockUser = {
        id: '1',
        ...createDto,
      };

      jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(null);
      jest.spyOn(prisma.user, 'create').mockResolvedValue(mockUser);

      const result = await service.create(createDto);

      expect(result).toEqual(mockUser);
      expect(prisma.user.create).toHaveBeenCalled();
    });

    it('should throw ConflictException when email exists', async () => {
      const createDto = {
        email: 'existing@example.com',
        name: 'User',
        password: 'password123',
      };

      jest.spyOn(prisma.user, 'findUnique').mockResolvedValue({
        id: '1',
        email: createDto.email,
      } as any);

      await expect(service.create(createDto)).rejects.toThrow(ConflictException);
    });
  });

  describe('update', () => {
    it('should update user successfully', async () => {
      const updateDto = { name: 'Updated Name' };
      const existingUser = {
        id: '1',
        email: 'test@example.com',
        name: 'Old Name',
      };
      const updatedUser = { ...existingUser, ...updateDto };

      jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(existingUser);
      jest.spyOn(prisma.user, 'update').mockResolvedValue(updatedUser);

      const result = await service.update('1', updateDto);

      expect(result).toEqual(updatedUser);
      expect(prisma.user.update).toHaveBeenCalledWith({
        where: { id: '1' },
        data: updateDto,
      });
    });
  });
});
```

**Testing Utilities:**

```typescript
// utils/validation.util.spec.ts
import { validateEmail, validatePassword } from './validation.util';

describe('Validation Utils', () => {
  describe('validateEmail', () => {
    it.each([
      ['test@example.com', true],
      ['user.name@example.co.uk', true],
      ['invalid.email', false],
      ['@example.com', false],
      ['test@', false],
    ])('should validate %s as %s', (email, expected) => {
      expect(validateEmail(email)).toBe(expected);
    });
  });

  describe('validatePassword', () => {
    it('should accept strong password', () => {
      expect(validatePassword('StrongP@ss123')).toBe(true);
    });

    it('should reject weak passwords', () => {
      expect(validatePassword('weak')).toBe(false);
      expect(validatePassword('nouppercaseornumber')).toBe(false);
      expect(validatePassword('NoNumber')).toBe(false);
    });
  });
});
```

---

### Phase 3: Integration Testing

**API Integration Tests:**

```typescript
// test/integration/users.e2e-spec.ts
import { Test, TestingModule } from '@nestjs/testing';
import { INestApplication, ValidationPipe } from '@nestjs/common';
import * as request from 'supertest';
import { AppModule } from '../src/app.module';
import { PrismaService } from '../src/prisma/prisma.service';

describe('Users API (e2e)', () => {
  let app: INestApplication;
  let prisma: PrismaService;
  let authToken: string;

  beforeAll(async () => {
    const moduleFixture: TestingModule = await Test.createTestingModule({
      imports: [AppModule],
    }).compile();

    app = moduleFixture.createNestApplication();
    app.useGlobalPipes(new ValidationPipe());
    
    await app.init();

    prisma = app.get<PrismaService>(PrismaService);
  });

  afterAll(async () => {
    await prisma.$disconnect();
    await app.close();
  });

  beforeEach(async () => {
    // Clean database before each test
    await prisma.user.deleteMany();

    // Create test user and get auth token
    const response = await request(app.getHttpServer())
      .post('/auth/register')
      .send({
        email: 'test@example.com',
        password: 'Test@123',
        name: 'Test User',
      });

    authToken = response.body.accessToken;
  });

  describe('GET /users', () => {
    it('should return empty array when no users', async () => {
      await prisma.user.deleteMany();

      return request(app.getHttpServer())
        .get('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200)
        .expect([]);
    });

    it('should return list of users', async () => {
      // Create test users
      await prisma.user.createMany({
        data: [
          { email: 'user1@example.com', name: 'User 1', password: 'hash1' },
          { email: 'user2@example.com', name: 'User 2', password: 'hash2' },
        ],
      });

      const response = await request(app.getHttpServer())
        .get('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .expect(200);

      expect(response.body).toHaveLength(3); // 2 created + 1 test user
      expect(response.body[0]).toHaveProperty('id');
      expect(response.body[0]).toHaveProperty('email');
      expect(response.body[0]).not.toHaveProperty('password');
    });

    it('should return 401 without auth token', async () => {
      return request(app.getHttpServer())
        .get('/users')
        .expect(401);
    });
  });

  describe('POST /users', () => {
    it('should create a new user', async () => {
      const createDto = {
        email: 'newuser@example.com',
        password: 'NewUser@123',
        name: 'New User',
      };

      const response = await request(app.getHttpServer())
        .post('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(createDto)
        .expect(201);

      expect(response.body).toHaveProperty('id');
      expect(response.body.email).toBe(createDto.email);
      expect(response.body).not.toHaveProperty('password');

      // Verify in database
      const user = await prisma.user.findUnique({
        where: { email: createDto.email },
      });
      expect(user).toBeDefined();
    });

    it('should return 400 for invalid email', async () => {
      return request(app.getHttpServer())
        .post('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send({
          email: 'invalid-email',
          password: 'Test@123',
          name: 'Test',
        })
        .expect(400);
    });

    it('should return 409 for duplicate email', async () => {
      const createDto = {
        email: 'duplicate@example.com',
        password: 'Test@123',
        name: 'Test',
      };

      // Create first user
      await request(app.getHttpServer())
        .post('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(createDto)
        .expect(201);

      // Try to create duplicate
      return request(app.getHttpServer())
        .post('/users')
        .set('Authorization', `Bearer ${authToken}`)
        .send(createDto)
        .expect(409);
    });
  });

  describe('PUT /users/:id', () => {
    it('should update user', async () => {
      const user = await prisma.user.create({
        data: {
          email: 'update@example.com',
          name: 'Old Name',
          password: 'hash',
        },
      });

      const updateDto = { name: 'New Name' };

      const response = await request(app.getHttpServer())
        .put(`/users/${user.id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .send(updateDto)
        .expect(200);

      expect(response.body.name).toBe(updateDto.name);

      // Verify in database
      const updated = await prisma.user.findUnique({
        where: { id: user.id },
      });
      expect(updated.name).toBe(updateDto.name);
    });

    it('should return 404 for non-existent user', async () => {
      return request(app.getHttpServer())
        .put('/users/non-existent-id')
        .set('Authorization', `Bearer ${authToken}`)
        .send({ name: 'New Name' })
        .expect(404);
    });
  });

  describe('DELETE /users/:id', () => {
    it('should delete user', async () => {
      const user = await prisma.user.create({
        data: {
          email: 'delete@example.com',
          name: 'Delete Me',
          password: 'hash',
        },
      });

      await request(app.getHttpServer())
        .delete(`/users/${user.id}`)
        .set('Authorization', `Bearer ${authToken}`)
        .expect(204);

      // Verify deleted from database
      const deleted = await prisma.user.findUnique({
        where: { id: user.id },
      });
      expect(deleted).toBeNull();
    });
  });
});
```

---

### Phase 4: E2E Testing (Frontend)

**Playwright Configuration:**

```typescript
// playwright.config.ts
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:3000',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },

  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],

  webServer: {
    command: 'npm run dev',
    url: 'http://localhost:3000',
    reuseExistingServer: !process.env.CI,
  },
});
```

**E2E Test Examples:**

```typescript
// e2e/auth.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Authentication', () => {
  test.beforeEach(async ({ page }) => {
    await page.goto('/');
  });

  test('should register new user', async ({ page }) => {
    await page.click('text=Sign Up');
    
    await page.fill('input[name="email"]', 'newuser@example.com');
    await page.fill('input[name="password"]', 'Test@123');
    await page.fill('input[name="name"]', 'New User');
    
    await page.click('button[type="submit"]');

    // Should redirect to dashboard
    await expect(page).toHaveURL('/dashboard');
    await expect(page.locator('text=Welcome, New User')).toBeVisible();
  });

  test('should login existing user', async ({ page }) => {
    await page.click('text=Sign In');
    
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'Test@123');
    
    await page.click('button[type="submit"]');

    await expect(page).toHaveURL('/dashboard');
  });

  test('should show error for invalid credentials', async ({ page }) => {
    await page.click('text=Sign In');
    
    await page.fill('input[name="email"]', 'wrong@example.com');
    await page.fill('input[name="password"]', 'wrongpassword');
    
    await page.click('button[type="submit"]');

    await expect(page.locator('text=Invalid credentials')).toBeVisible();
  });

  test('should logout user', async ({ page }) => {
    // Login first
    await page.click('text=Sign In');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'Test@123');
    await page.click('button[type="submit"]');

    // Logout
    await page.click('button[aria-label="User menu"]');
    await page.click('text=Logout');

    await expect(page).toHaveURL('/');
    await expect(page.locator('text=Sign In')).toBeVisible();
  });
});

// e2e/products.spec.ts
test.describe('Products', () => {
  test.beforeEach(async ({ page }) => {
    // Login before each test
    await page.goto('/login');
    await page.fill('input[name="email"]', 'test@example.com');
    await page.fill('input[name="password"]', 'Test@123');
    await page.click('button[type="submit"]');
    await page.waitForURL('/dashboard');
  });

  test('should display products list', async ({ page }) => {
    await page.goto('/products');

    await expect(page.locator('[data-testid="product-card"]')).toHaveCount(10);
  });

  test('should search products', async ({ page }) => {
    await page.goto('/products');

    await page.fill('input[placeholder="Search products"]', 'laptop');
    await page.press('input[placeholder="Search products"]', 'Enter');

    await page.waitForLoadState('networkidle');

    const products = page.locator('[data-testid="product-card"]');
    await expect(products).toHaveCount(3);
  });

  test('should add product to cart', async ({ page }) => {
    await page.goto('/products');

    await page.click('[data-testid="product-card"]:first-child button:has-text("Add to Cart")');

    await expect(page.locator('[data-testid="cart-count"]')).toHaveText('1');
  });

  test('should complete checkout flow', async ({ page }) => {
    // Add product to cart
    await page.goto('/products');
    await page.click('[data-testid="product-card"]:first-child button:has-text("Add to Cart")');

    // Go to cart
    await page.click('[data-testid="cart-icon"]');
    await expect(page).toHaveURL('/cart');

    // Proceed to checkout
    await page.click('button:has-text("Checkout")');
    await expect(page).toHaveURL('/checkout');

    // Fill shipping info
    await page.fill('input[name="address"]', '123 Main St');
    await page.fill('input[name="city"]', 'New York');
    await page.fill('input[name="zipCode"]', '10001');

    // Fill payment info
    await page.fill('input[name="cardNumber"]', '4242424242424242');
    await page.fill('input[name="expiry"]', '12/25');
    await page.fill('input[name="cvc"]', '123');

    // Submit order
    await page.click('button:has-text("Place Order")');

    // Should show success
    await expect(page.locator('text=Order placed successfully')).toBeVisible();
    await expect(page).toHaveURL(/\/orders\/\w+/);
  });
});
```

---

### Phase 5: Test Fixtures & Factories

**Test Data Factories:**

```typescript
// test/factories/user.factory.ts
import { faker } from '@faker-js/faker';

export class UserFactory {
  static create(overrides?: Partial<User>): User {
    return {
      id: faker.string.uuid(),
      email: faker.internet.email(),
      name: faker.person.fullName(),
      password: faker.internet.password(),
      role: 'user',
      createdAt: faker.date.past(),
      updatedAt: faker.date.recent(),
      ...overrides,
    };
  }

  static createMany(count: number, overrides?: Partial<User>): User[] {
    return Array.from({ length: count }, () => this.create(overrides));
  }

  static createAdmin(overrides?: Partial<User>): User {
    return this.create({ role: 'admin', ...overrides });
  }
}

// Usage in tests
describe('UserService', () => {
  it('should find user by email', async () => {
    const mockUser = UserFactory.create({ email: 'test@example.com' });
    jest.spyOn(prisma.user, 'findUnique').mockResolvedValue(mockUser);

    const result = await service.findByEmail('test@example.com');
    expect(result).toEqual(mockUser);
  });
});
```

---

### Phase 6: Test Coverage

**Coverage Configuration:**

```json
// package.json
{
  "scripts": {
    "test": "jest",
    "test:watch": "jest --watch",
    "test:cov": "jest --coverage",
    "test:debug": "node --inspect-brk -r tsconfig-paths/register -r ts-node/register node_modules/.bin/jest --runInBand"
  },
  "jest": {
    "coverageThreshold": {
      "global": {
        "branches": 80,
        "functions": 80,
        "lines": 80,
        "statements": 80
      }
    }
  }
}
```

---

### Phase 7: Continuous Testing

**GitHub Actions CI:**

```yaml
# .github/workflows/test.yml
name: Tests

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  test:
    runs-on: ubuntu-latest

    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: postgres
          POSTGRES_DB: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 5432:5432

      redis:
        image: redis:7
        options: >-
          --health-cmd "redis-cli ping"
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5
        ports:
          - 6379:6379

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Run linter
        run: npm run lint

      - name: Run type check
        run: npm run type-check

      - name: Run unit tests
        run: npm run test:cov
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          REDIS_URL: redis://localhost:6379

      - name: Run integration tests
        run: npm run test:e2e
        env:
          DATABASE_URL: postgresql://postgres:postgres@localhost:5432/test
          REDIS_URL: redis://localhost:6379

      - name: Upload coverage
        uses: codecov/codecov-action@v3
        with:
          files: ./coverage/coverage-final.json

  e2e:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '20'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright
        run: npx playwright install --with-deps

      - name: Run E2E tests
        run: npm run test:e2e:ui

      - name: Upload test results
        if: always()
        uses: actions/upload-artifact@v3
        with:
          name: playwright-report
          path: playwright-report/
```

---

## Testing Checklist

Before deploying:

- [ ] Unit tests cover business logic (>80%)
- [ ] Integration tests cover API endpoints
- [ ] E2E tests cover critical user flows
- [ ] Tests run in CI/CD pipeline
- [ ] Test database isolated from production
- [ ] Test data factories implemented
- [ ] Mocks used appropriately
- [ ] Flaky tests fixed
- [ ] Test coverage meets threshold
- [ ] Performance tests for critical paths
- [ ] Security tests for auth flows
- [ ] Error scenarios tested
- [ ] Edge cases covered
- [ ] Tests are maintainable
- [ ] Tests run fast (<5 min)

---

This workflow ensures production-grade testing with comprehensive coverage and automation.
