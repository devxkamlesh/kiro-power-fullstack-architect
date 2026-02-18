# Security Architecture Workflow

## When to Use This Workflow

Activate when user:
- Implements authentication/authorization
- Secures API endpoints
- Prevents common vulnerabilities
- Designs security architecture
- Implements data protection
- Plans compliance requirements

---

## Production-Grade Security Implementation

### Phase 1: Authentication

**JWT Authentication (Secure Implementation):**

```typescript
// services/auth.service.ts
import { Injectable, UnauthorizedException } from '@nestjs/common';
import { JwtService } from '@nestjs/jwt';
import * as bcrypt from 'bcrypt';
import * as crypto from 'crypto';

@Injectable()
export class AuthService {
  private readonly SALT_ROUNDS = 12;
  private readonly ACCESS_TOKEN_EXPIRY = '15m';
  private readonly REFRESH_TOKEN_EXPIRY = '7d';

  constructor(
    private jwtService: JwtService,
    private usersService: UsersService,
  ) {}

  async register(email: string, password: string, name: string) {
    // Validate password strength
    this.validatePasswordStrength(password);

    // Hash password
    const hashedPassword = await bcrypt.hash(password, this.SALT_ROUNDS);

    // Create user
    const user = await this.usersService.create({
      email,
      password: hashedPassword,
      name,
    });

    // Generate tokens
    const tokens = await this.generateTokens(user);

    return {
      user: this.sanitizeUser(user),
      ...tokens,
    };
  }

  async login(email: string, password: string, ipAddress: string) {
    // Rate limiting check (implement with Redis)
    await this.checkRateLimit(email, ipAddress);

    // Find user
    const user = await this.usersService.findByEmail(email);
    if (!user) {
      // Use constant-time comparison to prevent timing attacks
      await bcrypt.hash(password, this.SALT_ROUNDS);
      throw new UnauthorizedException('Invalid credentials');
    }

    // Verify password
    const isValid = await bcrypt.compare(password, user.password);
    if (!isValid) {
      await this.recordFailedLogin(user.id, ipAddress);
      throw new UnauthorizedException('Invalid credentials');
    }

    // Check if account is locked
    if (user.lockedUntil && user.lockedUntil > new Date()) {
      throw new UnauthorizedException('Account is locked');
    }

    // Reset failed login attempts
    await this.resetFailedLogins(user.id);

    // Generate tokens
    const tokens = await this.generateTokens(user);

    // Store refresh token hash
    await this.storeRefreshToken(user.id, tokens.refreshToken);

    return {
      user: this.sanitizeUser(user),
      ...tokens,
    };
  }

  async refreshToken(refreshToken: string) {
    try {
      // Verify refresh token
      const payload = await this.jwtService.verifyAsync(refreshToken, {
        secret: process.env.JWT_REFRESH_SECRET,
      });

      // Check if token is revoked
      const isValid = await this.validateRefreshToken(payload.sub, refreshToken);
      if (!isValid) {
        throw new UnauthorizedException('Invalid refresh token');
      }

      // Get user
      const user = await this.usersService.findOne(payload.sub);
      if (!user) {
        throw new UnauthorizedException('User not found');
      }

      // Generate new tokens
      const tokens = await this.generateTokens(user);

      // Revoke old refresh token and store new one
      await this.revokeRefreshToken(payload.sub, refreshToken);
      await this.storeRefreshToken(user.id, tokens.refreshToken);

      return tokens;
    } catch (error) {
      throw new UnauthorizedException('Invalid refresh token');
    }
  }

  async logout(userId: string, refreshToken: string) {
    await this.revokeRefreshToken(userId, refreshToken);
  }

  private async generateTokens(user: any) {
    const payload = {
      sub: user.id,
      email: user.email,
      role: user.role,
      // Add jti (JWT ID) for token revocation
      jti: crypto.randomBytes(16).toString('hex'),
    };

    const [accessToken, refreshToken] = await Promise.all([
      this.jwtService.signAsync(payload, {
        secret: process.env.JWT_SECRET,
        expiresIn: this.ACCESS_TOKEN_EXPIRY,
      }),
      this.jwtService.signAsync(payload, {
        secret: process.env.JWT_REFRESH_SECRET,
        expiresIn: this.REFRESH_TOKEN_EXPIRY,
      }),
    ]);

    return {
      accessToken,
      refreshToken,
      expiresIn: 900, // 15 minutes in seconds
    };
  }

  private validatePasswordStrength(password: string) {
    const minLength = 8;
    const hasUpperCase = /[A-Z]/.test(password);
    const hasLowerCase = /[a-z]/.test(password);
    const hasNumbers = /\d/.test(password);
    const hasSpecialChar = /[!@#$%^&*(),.?":{}|<>]/.test(password);

    if (password.length < minLength) {
      throw new BadRequestException('Password must be at least 8 characters');
    }

    if (!hasUpperCase || !hasLowerCase || !hasNumbers || !hasSpecialChar) {
      throw new BadRequestException(
        'Password must contain uppercase, lowercase, number, and special character'
      );
    }
  }

  private sanitizeUser(user: any) {
    const { password, ...sanitized } = user;
    return sanitized;
  }

  private async checkRateLimit(email: string, ipAddress: string) {
    // Implement with Redis
    const key = `login:${email}:${ipAddress}`;
    const attempts = await redis.incr(key);
    
    if (attempts === 1) {
      await redis.expire(key, 900); // 15 minutes
    }

    if (attempts > 5) {
      throw new UnauthorizedException('Too many login attempts. Try again later.');
    }
  }

  private async recordFailedLogin(userId: string, ipAddress: string) {
    // Increment failed attempts
    await db.user.update({
      where: { id: userId },
      data: {
        failedLoginAttempts: { increment: 1 },
      },
    });

    // Lock account after 5 failed attempts
    const user = await db.user.findUnique({ where: { id: userId } });
    if (user.failedLoginAttempts >= 5) {
      await db.user.update({
        where: { id: userId },
        data: {
          lockedUntil: new Date(Date.now() + 30 * 60 * 1000), // 30 minutes
        },
      });
    }
  }

  private async resetFailedLogins(userId: string) {
    await db.user.update({
      where: { id: userId },
      data: {
        failedLoginAttempts: 0,
        lockedUntil: null,
      },
    });
  }

  private async storeRefreshToken(userId: string, token: string) {
    const hash = crypto.createHash('sha256').update(token).digest('hex');
    await redis.setex(`refresh:${userId}:${hash}`, 604800, '1'); // 7 days
  }

  private async validateRefreshToken(userId: string, token: string): Promise<boolean> {
    const hash = crypto.createHash('sha256').update(token).digest('hex');
    const exists = await redis.exists(`refresh:${userId}:${hash}`);
    return exists === 1;
  }

  private async revokeRefreshToken(userId: string, token: string) {
    const hash = crypto.createHash('sha256').update(token).digest('hex');
    await redis.del(`refresh:${userId}:${hash}`);
  }
}
```

---

### Phase 2: Authorization (RBAC)

**Role-Based Access Control:**

```typescript
// guards/roles.guard.ts
import { Injectable, CanActivate, ExecutionContext } from '@nestjs/common';
import { Reflector } from '@nestjs/core';

@Injectable()
export class RolesGuard implements CanActivate {
  constructor(private reflector: Reflector) {}

  canActivate(context: ExecutionContext): boolean {
    const requiredRoles = this.reflector.getAllAndOverride<string[]>('roles', [
      context.getHandler(),
      context.getClass(),
    ]);

    if (!requiredRoles) {
      return true;
    }

    const { user } = context.switchToHttp().getRequest();
    
    if (!user) {
      return false;
    }

    return requiredRoles.some((role) => user.role === role);
  }
}

// decorators/roles.decorator.ts
import { SetMetadata } from '@nestjs/common';

export const Roles = (...roles: string[]) => SetMetadata('roles', roles);

// Usage in controller
@Controller('admin')
@UseGuards(JwtAuthGuard, RolesGuard)
export class AdminController {
  @Get('users')
  @Roles('admin', 'manager')
  async getUsers() {
    return this.usersService.findAll();
  }

  @Delete('users/:id')
  @Roles('admin')
  async deleteUser(@Param('id') id: string) {
    return this.usersService.remove(id);
  }
}
```

**Resource-Based Authorization:**

```typescript
// guards/resource-owner.guard.ts
import { Injectable, CanActivate, ExecutionContext, ForbiddenException } from '@nestjs/common';

@Injectable()
export class ResourceOwnerGuard implements CanActivate {
  async canActivate(context: ExecutionContext): Promise<boolean> {
    const request = context.switchToHttp().getRequest();
    const user = request.user;
    const resourceId = request.params.id;

    // Check if user owns the resource
    const resource = await db.resource.findUnique({
      where: { id: resourceId },
    });

    if (!resource) {
      throw new NotFoundException('Resource not found');
    }

    // Allow if user is owner or admin
    if (resource.userId !== user.id && user.role !== 'admin') {
      throw new ForbiddenException('You do not have permission to access this resource');
    }

    return true;
  }
}
```

---

### Phase 3: Input Validation & Sanitization

**Comprehensive Input Validation:**

```typescript
// dto/create-user.dto.ts
import { 
  IsEmail, 
  IsString, 
  MinLength, 
  MaxLength,
  Matches,
  IsNotEmpty,
  IsOptional,
  IsEnum,
  ValidateNested,
  IsUrl,
  IsPhoneNumber
} from 'class-validator';
import { Transform, Type } from 'class-transformer';
import { sanitize } from 'class-sanitizer';

export class CreateUserDto {
  @IsEmail({}, { message: 'Invalid email format' })
  @IsNotEmpty()
  @Transform(({ value }) => value.toLowerCase().trim())
  email: string;

  @IsString()
  @MinLength(8)
  @MaxLength(100)
  @Matches(
    /^(?=.*[a-z])(?=.*[A-Z])(?=.*\d)(?=.*[@$!%*?&])[A-Za-z\d@$!%*?&]/,
    { message: 'Password too weak' }
  )
  password: string;

  @IsString()
  @MinLength(2)
  @MaxLength(100)
  @Transform(({ value }) => value.trim())
  @sanitize() // Remove HTML tags
  name: string;

  @IsOptional()
  @IsPhoneNumber()
  phone?: string;

  @IsOptional()
  @IsUrl()
  website?: string;

  @IsOptional()
  @IsEnum(['user', 'admin', 'manager'])
  role?: string = 'user';
}

// Global validation pipe
app.useGlobalPipes(
  new ValidationPipe({
    whitelist: true,        // Strip properties not in DTO
    forbidNonWhitelisted: true, // Throw error if extra properties
    transform: true,        // Transform to DTO instance
    transformOptions: {
      enableImplicitConversion: true,
    },
  })
);
```

**SQL Injection Prevention:**

```typescript
// ❌ Bad: String concatenation (SQL injection vulnerable)
async function getUser(email: string) {
  const query = `SELECT * FROM users WHERE email = '${email}'`;
  return db.query(query);
}

// ✅ Good: Parameterized queries
async function getUser(email: string) {
  return db.user.findUnique({
    where: { email },
  });
}

// ✅ Good: Raw query with parameters
async function getUser(email: string) {
  const query = 'SELECT * FROM users WHERE email = $1';
  return db.query(query, [email]);
}
```

**XSS Prevention:**

```typescript
// Sanitize HTML input
import DOMPurify from 'isomorphic-dompurify';

function sanitizeHtml(dirty: string): string {
  return DOMPurify.sanitize(dirty, {
    ALLOWED_TAGS: ['b', 'i', 'em', 'strong', 'a', 'p', 'br'],
    ALLOWED_ATTR: ['href'],
  });
}

// Usage
@Post('comments')
async createComment(@Body() dto: CreateCommentDto) {
  const sanitizedContent = sanitizeHtml(dto.content);
  
  return this.commentsService.create({
    ...dto,
    content: sanitizedContent,
  });
}
```

---

### Phase 4: Security Headers

**Helmet Configuration:**

```typescript
import helmet from 'helmet';

app.use(helmet({
  // Content Security Policy
  contentSecurityPolicy: {
    directives: {
      defaultSrc: ["'self'"],
      styleSrc: ["'self'", "'unsafe-inline'", 'https://fonts.googleapis.com'],
      fontSrc: ["'self'", 'https://fonts.gstatic.com'],
      imgSrc: ["'self'", 'data:', 'https:'],
      scriptSrc: ["'self'"],
      connectSrc: ["'self'", 'https://api.example.com'],
      frameSrc: ["'none'"],
      objectSrc: ["'none'"],
    },
  },
  
  // HTTP Strict Transport Security
  hsts: {
    maxAge: 31536000, // 1 year
    includeSubDomains: true,
    preload: true,
  },
  
  // X-Frame-Options
  frameguard: {
    action: 'deny',
  },
  
  // X-Content-Type-Options
  noSniff: true,
  
  // X-XSS-Protection
  xssFilter: true,
  
  // Referrer-Policy
  referrerPolicy: {
    policy: 'strict-origin-when-cross-origin',
  },
}));
```

**CORS Configuration:**

```typescript
import cors from 'cors';

app.use(cors({
  origin: (origin, callback) => {
    const allowedOrigins = [
      'https://example.com',
      'https://app.example.com',
    ];
    
    // Allow requests with no origin (mobile apps, Postman)
    if (!origin) return callback(null, true);
    
    if (allowedOrigins.includes(origin)) {
      callback(null, true);
    } else {
      callback(new Error('Not allowed by CORS'));
    }
  },
  credentials: true,
  methods: ['GET', 'POST', 'PUT', 'DELETE', 'PATCH'],
  allowedHeaders: ['Content-Type', 'Authorization'],
  exposedHeaders: ['X-Total-Count'],
  maxAge: 86400, // 24 hours
}));
```

---

### Phase 5: Rate Limiting

**Advanced Rate Limiting:**

```typescript
// services/rate-limiter.service.ts
import { Injectable } from '@nestjs/common';
import { Redis } from 'ioredis';

@Injectable()
export class RateLimiterService {
  private redis: Redis;

  constructor() {
    this.redis = new Redis({
      host: process.env.REDIS_HOST,
      port: parseInt(process.env.REDIS_PORT || '6379'),
    });
  }

  // Sliding window rate limiter
  async checkRateLimit(
    identifier: string,
    limit: number,
    windowSeconds: number
  ): Promise<{ allowed: boolean; remaining: number; resetAt: number }> {
    const key = `rate:${identifier}`;
    const now = Date.now();
    const windowStart = now - windowSeconds * 1000;

    // Remove old entries
    await this.redis.zremrangebyscore(key, 0, windowStart);

    // Count requests in window
    const count = await this.redis.zcard(key);

    if (count >= limit) {
      const oldestEntry = await this.redis.zrange(key, 0, 0, 'WITHSCORES');
      const resetAt = parseInt(oldestEntry[1]) + windowSeconds * 1000;

      return {
        allowed: false,
        remaining: 0,
        resetAt,
      };
    }

    // Add current request
    await this.redis.zadd(key, now, `${now}-${Math.random()}`);
    await this.redis.expire(key, windowSeconds);

    return {
      allowed: true,
      remaining: limit - count - 1,
      resetAt: now + windowSeconds * 1000,
    };
  }

  // Token bucket rate limiter (for burst traffic)
  async checkTokenBucket(
    identifier: string,
    capacity: number,
    refillRate: number
  ): Promise<boolean> {
    const key = `bucket:${identifier}`;
    const now = Date.now();

    const bucket = await this.redis.get(key);
    let tokens: number;
    let lastRefill: number;

    if (bucket) {
      const data = JSON.parse(bucket);
      tokens = data.tokens;
      lastRefill = data.lastRefill;

      // Refill tokens
      const timePassed = (now - lastRefill) / 1000;
      const tokensToAdd = timePassed * refillRate;
      tokens = Math.min(capacity, tokens + tokensToAdd);
    } else {
      tokens = capacity;
      lastRefill = now;
    }

    if (tokens < 1) {
      return false;
    }

    // Consume token
    tokens -= 1;

    await this.redis.setex(
      key,
      3600,
      JSON.stringify({ tokens, lastRefill: now })
    );

    return true;
  }
}

// Middleware
export function rateLimitMiddleware(
  limit: number = 100,
  windowSeconds: number = 60
) {
  return async (req: Request, res: Response, next: NextFunction) => {
    const identifier = req.ip || req.headers['x-forwarded-for'];
    
    const result = await rateLimiter.checkRateLimit(
      identifier,
      limit,
      windowSeconds
    );

    res.setHeader('X-RateLimit-Limit', limit.toString());
    res.setHeader('X-RateLimit-Remaining', result.remaining.toString());
    res.setHeader('X-RateLimit-Reset', result.resetAt.toString());

    if (!result.allowed) {
      return res.status(429).json({
        error: 'Too many requests',
        retryAfter: Math.ceil((result.resetAt - Date.now()) / 1000),
      });
    }

    next();
  };
}
```

---

### Phase 6: Data Encryption

**Encryption at Rest:**

```typescript
// services/encryption.service.ts
import * as crypto from 'crypto';

@Injectable()
export class EncryptionService {
  private readonly algorithm = 'aes-256-gcm';
  private readonly key: Buffer;

  constructor() {
    // Key should be 32 bytes for AES-256
    this.key = Buffer.from(process.env.ENCRYPTION_KEY, 'hex');
  }

  encrypt(text: string): string {
    const iv = crypto.randomBytes(16);
    const cipher = crypto.createCipheriv(this.algorithm, this.key, iv);

    let encrypted = cipher.update(text, 'utf8', 'hex');
    encrypted += cipher.final('hex');

    const authTag = cipher.getAuthTag();

    // Return iv:authTag:encrypted
    return `${iv.toString('hex')}:${authTag.toString('hex')}:${encrypted}`;
  }

  decrypt(encryptedData: string): string {
    const [ivHex, authTagHex, encrypted] = encryptedData.split(':');

    const iv = Buffer.from(ivHex, 'hex');
    const authTag = Buffer.from(authTagHex, 'hex');

    const decipher = crypto.createDecipheriv(this.algorithm, this.key, iv);
    decipher.setAuthTag(authTag);

    let decrypted = decipher.update(encrypted, 'hex', 'utf8');
    decrypted += decipher.final('utf8');

    return decrypted;
  }

  // Hash sensitive data (one-way)
  hash(data: string): string {
    return crypto.createHash('sha256').update(data).digest('hex');
  }
}

// Usage: Encrypt sensitive fields
@Entity()
export class User {
  @Column()
  email: string;

  @Column()
  password: string; // Hashed with bcrypt

  @Column({ type: 'text', transformer: {
    to: (value: string) => encryptionService.encrypt(value),
    from: (value: string) => encryptionService.decrypt(value),
  }})
  ssn: string; // Encrypted sensitive data
}
```

---

### Phase 7: Audit Logging

**Security Audit Trail:**

```typescript
// services/audit-log.service.ts
@Injectable()
export class AuditLogService {
  async log(event: {
    userId?: string;
    action: string;
    resource: string;
    resourceId?: string;
    ipAddress: string;
    userAgent: string;
    status: 'success' | 'failure';
    metadata?: any;
  }) {
    await db.auditLog.create({
      data: {
        ...event,
        timestamp: new Date(),
      },
    });
  }

  async logSecurityEvent(event: {
    type: 'login' | 'logout' | 'password_change' | 'permission_change' | 'data_access';
    userId: string;
    ipAddress: string;
    details: any;
  }) {
    await db.securityLog.create({
      data: {
        ...event,
        timestamp: new Date(),
      },
    });

    // Alert on suspicious activity
    if (this.isSuspicious(event)) {
      await this.alertSecurityTeam(event);
    }
  }

  private isSuspicious(event: any): boolean {
    // Implement suspicious activity detection
    // - Multiple failed logins
    // - Login from unusual location
    // - Access to sensitive data
    // - Permission escalation attempts
    return false;
  }
}

// Interceptor to log all requests
@Injectable()
export class AuditInterceptor implements NestInterceptor {
  constructor(private auditLog: AuditLogService) {}

  intercept(context: ExecutionContext, next: CallHandler): Observable<any> {
    const request = context.switchToHttp().getRequest();
    const { user, method, url, ip, headers } = request;

    return next.handle().pipe(
      tap({
        next: () => {
          this.auditLog.log({
            userId: user?.id,
            action: method,
            resource: url,
            ipAddress: ip,
            userAgent: headers['user-agent'],
            status: 'success',
          });
        },
        error: (error) => {
          this.auditLog.log({
            userId: user?.id,
            action: method,
            resource: url,
            ipAddress: ip,
            userAgent: headers['user-agent'],
            status: 'failure',
            metadata: { error: error.message },
          });
        },
      })
    );
  }
}
```

---

## Security Checklist

Before deploying to production:

- [ ] Authentication implemented (JWT with refresh tokens)
- [ ] Authorization checks on all protected routes
- [ ] Password hashing with bcrypt (12+ rounds)
- [ ] Input validation on all endpoints
- [ ] SQL injection prevention (parameterized queries)
- [ ] XSS prevention (input sanitization)
- [ ] CSRF protection enabled
- [ ] Security headers configured (Helmet)
- [ ] CORS properly configured
- [ ] Rate limiting implemented
- [ ] HTTPS enforced
- [ ] Secrets stored securely (not in code)
- [ ] Sensitive data encrypted at rest
- [ ] Audit logging enabled
- [ ] Error messages don't leak sensitive info
- [ ] Dependencies regularly updated
- [ ] Security testing completed
- [ ] Compliance requirements met (GDPR, etc.)

---

This workflow ensures production-grade security with defense in depth.
