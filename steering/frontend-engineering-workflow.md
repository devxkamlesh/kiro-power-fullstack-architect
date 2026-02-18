# Frontend Engineering Workflow

## When to Use This Workflow

Activate when user:
- Designs React/Next.js component architecture
- Implements state management
- Optimizes frontend performance
- Debugs hydration issues
- Plans component structure
- Implements responsive design

---

## Production-Grade Frontend Architecture

### Phase 1: Component Architecture Design

**Folder Structure (Next.js 15 App Router):**

```
src/
├── app/                          # Next.js App Router
│   ├── (auth)/                   # Route group for auth pages
│   │   ├── login/
│   │   └── register/
│   ├── (dashboard)/              # Route group for dashboard
│   │   ├── layout.tsx            # Dashboard layout
│   │   ├── page.tsx              # Dashboard home
│   │   └── settings/
│   ├── api/                      # API routes
│   │   ├── auth/
│   │   └── users/
│   ├── layout.tsx                # Root layout
│   ├── page.tsx                  # Home page
│   └── globals.css               # Global styles
├── components/                   # Reusable components
│   ├── ui/                       # Base UI components
│   │   ├── button.tsx
│   │   ├── input.tsx
│   │   ├── card.tsx
│   │   └── modal.tsx
│   ├── forms/                    # Form components
│   │   ├── LoginForm.tsx
│   │   └── UserForm.tsx
│   ├── layout/                   # Layout components
│   │   ├── Header.tsx
│   │   ├── Sidebar.tsx
│   │   └── Footer.tsx
│   └── features/                 # Feature-specific components
│       ├── auth/
│       └── dashboard/
├── lib/                          # Utilities and helpers
│   ├── utils.ts                  # General utilities
│   ├── api.ts                    # API client
│   ├── validation.ts             # Form validation
│   └── constants.ts              # Constants
├── hooks/                        # Custom React hooks
│   ├── useAuth.ts
│   ├── useUser.ts
│   └── useDebounce.ts
├── store/                        # State management
│   ├── authStore.ts              # Zustand store
│   ├── userStore.ts
│   └── index.ts
├── types/                        # TypeScript types
│   ├── api.ts
│   ├── user.ts
│   └── index.ts
└── styles/                       # Additional styles
    └── components/
```

**Component Layering Strategy:**

```
Layer 1: Base UI Components (ui/)
- Atomic, reusable components
- No business logic
- Styled with Tailwind/CSS Modules
- Fully typed with TypeScript

Layer 2: Composite Components (forms/, layout/)
- Combine base components
- Handle form logic
- Layout structure

Layer 3: Feature Components (features/)
- Business logic
- API integration
- State management
- Feature-specific behavior

Layer 4: Page Components (app/)
- Route-level components
- Data fetching
- SEO metadata
- Layout composition
```

---

### Phase 2: State Management Strategy

**Decision Matrix:**

| State Type | Solution | When to Use |
|------------|----------|-------------|
| Server State | React Query / SWR | API data, caching needed |
| Global Client State | Zustand | Shared across components |
| Local Component State | useState | Component-specific |
| Form State | React Hook Form | Complex forms |
| URL State | useSearchParams | Shareable state |

**Zustand Store Pattern:**

```typescript
// store/authStore.ts
import { create } from 'zustand';
import { persist } from 'zustand/middleware';

interface AuthState {
  user: User | null;
  token: string | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
  refreshToken: () => Promise<void>;
}

export const useAuthStore = create<AuthState>()(
  persist(
    (set, get) => ({
      user: null,
      token: null,
      isAuthenticated: false,

      login: async (email, password) => {
        try {
          const response = await fetch('/api/auth/login', {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify({ email, password }),
          });

          if (!response.ok) throw new Error('Login failed');

          const { user, token } = await response.json();
          
          set({ 
            user, 
            token, 
            isAuthenticated: true 
          });
        } catch (error) {
          console.error('Login error:', error);
          throw error;
        }
      },

      logout: () => {
        set({ 
          user: null, 
          token: null, 
          isAuthenticated: false 
        });
      },

      refreshToken: async () => {
        const { token } = get();
        if (!token) return;

        try {
          const response = await fetch('/api/auth/refresh', {
            headers: { Authorization: `Bearer ${token}` },
          });

          if (!response.ok) throw new Error('Refresh failed');

          const { token: newToken } = await response.json();
          set({ token: newToken });
        } catch (error) {
          get().logout();
        }
      },
    }),
    {
      name: 'auth-storage',
      partialize: (state) => ({ 
        token: state.token,
        user: state.user 
      }),
    }
  )
);
```

**React Query Pattern:**

```typescript
// hooks/useUsers.ts
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';

export function useUsers() {
  return useQuery({
    queryKey: ['users'],
    queryFn: async () => {
      const response = await fetch('/api/users');
      if (!response.ok) throw new Error('Failed to fetch users');
      return response.json();
    },
    staleTime: 5 * 60 * 1000, // 5 minutes
    cacheTime: 10 * 60 * 1000, // 10 minutes
  });
}

export function useCreateUser() {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (userData: CreateUserInput) => {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(userData),
      });

      if (!response.ok) throw new Error('Failed to create user');
      return response.json();
    },
    onSuccess: () => {
      // Invalidate and refetch users
      queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
}
```

---

### Phase 3: SSR vs CSR Decision Framework

**Server Components (Default in Next.js 15):**

```typescript
// app/dashboard/page.tsx
// This is a Server Component by default

import { getUsers } from '@/lib/api';

export default async function DashboardPage() {
  // Fetch data on server
  const users = await getUsers();

  return (
    <div>
      <h1>Dashboard</h1>
      <UserList users={users} />
    </div>
  );
}

// Benefits:
// - No client-side JavaScript for data fetching
// - Better SEO
// - Faster initial load
// - Direct database access possible
```

**Client Components (When Needed):**

```typescript
// components/features/InteractiveChart.tsx
'use client';

import { useState, useEffect } from 'react';
import { useAuthStore } from '@/store/authStore';

export function InteractiveChart() {
  const [data, setData] = useState([]);
  const user = useAuthStore((state) => state.user);

  useEffect(() => {
    // Client-side data fetching
    fetchChartData();
  }, []);

  return <div>{/* Interactive chart */}</div>;
}

// Use 'use client' when:
// - Need useState, useEffect, or other hooks
// - Event handlers (onClick, onChange)
// - Browser APIs (localStorage, window)
// - Third-party libraries that use hooks
```

**Decision Matrix:**

| Requirement | Use Server Component | Use Client Component |
|-------------|---------------------|---------------------|
| Static content | ✅ | ❌ |
| SEO important | ✅ | ❌ |
| Direct DB access | ✅ | ❌ |
| Interactive UI | ❌ | ✅ |
| Browser APIs | ❌ | ✅ |
| Event handlers | ❌ | ✅ |
| React hooks | ❌ | ✅ |

---

### Phase 4: Performance Optimization

**Bundle Optimization:**

```typescript
// Dynamic imports for code splitting
import dynamic from 'next/dynamic';

// Lazy load heavy components
const HeavyChart = dynamic(() => import('@/components/HeavyChart'), {
  loading: () => <ChartSkeleton />,
  ssr: false, // Disable SSR for this component
});

// Lazy load modals
const UserModal = dynamic(() => import('@/components/UserModal'));

export function Dashboard() {
  const [showModal, setShowModal] = useState(false);

  return (
    <div>
      <HeavyChart data={data} />
      {showModal && <UserModal onClose={() => setShowModal(false)} />}
    </div>
  );
}
```

**Image Optimization:**

```typescript
import Image from 'next/image';

export function ProductCard({ product }) {
  return (
    <div>
      <Image
        src={product.imageUrl}
        alt={product.name}
        width={400}
        height={300}
        placeholder="blur"
        blurDataURL={product.blurDataUrl}
        priority={false} // Only true for above-fold images
        sizes="(max-width: 768px) 100vw, (max-width: 1200px) 50vw, 33vw"
      />
    </div>
  );
}
```

**Memoization Strategy:**

```typescript
import { memo, useMemo, useCallback } from 'react';

// Memoize expensive components
export const UserList = memo(function UserList({ users }) {
  return (
    <ul>
      {users.map(user => (
        <UserItem key={user.id} user={user} />
      ))}
    </ul>
  );
});

// Memoize expensive calculations
export function Dashboard({ data }) {
  const processedData = useMemo(() => {
    return data.map(item => ({
      ...item,
      calculated: expensiveCalculation(item),
    }));
  }, [data]);

  // Memoize callbacks
  const handleClick = useCallback((id: string) => {
    console.log('Clicked:', id);
  }, []);

  return <Chart data={processedData} onClick={handleClick} />;
}
```

---

### Phase 5: Hydration Debugging

**Common Hydration Issues:**

**Issue 1: Date/Time Mismatch**

```typescript
// ❌ Wrong - causes hydration mismatch
export function ServerTime() {
  return <div>{new Date().toLocaleString()}</div>;
}

// ✅ Correct - use client-side rendering
'use client';

export function ClientTime() {
  const [time, setTime] = useState<string>('');

  useEffect(() => {
    setTime(new Date().toLocaleString());
  }, []);

  return <div>{time || 'Loading...'}</div>;
}
```

**Issue 2: Browser-Only APIs**

```typescript
// ❌ Wrong - window not available on server
export function Component() {
  const width = window.innerWidth; // Error!
  return <div>{width}</div>;
}

// ✅ Correct - check if window exists
'use client';

export function Component() {
  const [width, setWidth] = useState(0);

  useEffect(() => {
    setWidth(window.innerWidth);
  }, []);

  return <div>{width}</div>;
}
```

**Issue 3: Random Values**

```typescript
// ❌ Wrong - different on server and client
export function Component() {
  const id = Math.random(); // Different each render!
  return <div id={id}>Content</div>;
}

// ✅ Correct - use useId or generate on client
'use client';

import { useId } from 'react';

export function Component() {
  const id = useId();
  return <div id={id}>Content</div>;
}
```

---

### Phase 6: Form Handling

**React Hook Form Pattern:**

```typescript
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';

const userSchema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Password must be at least 8 characters'),
  name: z.string().min(2, 'Name must be at least 2 characters'),
});

type UserFormData = z.infer<typeof userSchema>;

export function UserForm() {
  const {
    register,
    handleSubmit,
    formState: { errors, isSubmitting },
    reset,
  } = useForm<UserFormData>({
    resolver: zodResolver(userSchema),
  });

  const onSubmit = async (data: UserFormData) => {
    try {
      const response = await fetch('/api/users', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(data),
      });

      if (!response.ok) throw new Error('Failed to create user');

      reset();
      // Show success message
    } catch (error) {
      console.error('Form submission error:', error);
      // Show error message
    }
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)} className="space-y-4">
      <div>
        <label htmlFor="email">Email</label>
        <input
          {...register('email')}
          type="email"
          id="email"
          className="input"
        />
        {errors.email && (
          <p className="text-red-500">{errors.email.message}</p>
        )}
      </div>

      <div>
        <label htmlFor="password">Password</label>
        <input
          {...register('password')}
          type="password"
          id="password"
          className="input"
        />
        {errors.password && (
          <p className="text-red-500">{errors.password.message}</p>
        )}
      </div>

      <div>
        <label htmlFor="name">Name</label>
        <input
          {...register('name')}
          type="text"
          id="name"
          className="input"
        />
        {errors.name && (
          <p className="text-red-500">{errors.name.message}</p>
        )}
      </div>

      <button
        type="submit"
        disabled={isSubmitting}
        className="btn btn-primary"
      >
        {isSubmitting ? 'Creating...' : 'Create User'}
      </button>
    </form>
  );
}
```

---

### Phase 7: Error Handling

**Error Boundary:**

```typescript
// components/ErrorBoundary.tsx
'use client';

import { Component, ReactNode } from 'react';

interface Props {
  children: ReactNode;
  fallback?: ReactNode;
}

interface State {
  hasError: boolean;
  error?: Error;
}

export class ErrorBoundary extends Component<Props, State> {
  constructor(props: Props) {
    super(props);
    this.state = { hasError: false };
  }

  static getDerivedStateFromError(error: Error): State {
    return { hasError: true, error };
  }

  componentDidCatch(error: Error, errorInfo: any) {
    console.error('Error caught by boundary:', error, errorInfo);
    // Send to error tracking service
  }

  render() {
    if (this.state.hasError) {
      return this.props.fallback || (
        <div className="error-container">
          <h2>Something went wrong</h2>
          <button onClick={() => this.setState({ hasError: false })}>
            Try again
          </button>
        </div>
      );
    }

    return this.props.children;
  }
}
```

**Next.js Error Handling:**

```typescript
// app/error.tsx
'use client';

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string };
  reset: () => void;
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  );
}

// app/not-found.tsx
export default function NotFound() {
  return (
    <div>
      <h2>404 - Page Not Found</h2>
      <p>Could not find requested resource</p>
    </div>
  );
}
```

---

## Production Checklist

Before deploying frontend:

- [ ] All components properly typed with TypeScript
- [ ] Error boundaries implemented
- [ ] Loading states for all async operations
- [ ] Form validation with proper error messages
- [ ] Images optimized with Next.js Image
- [ ] Code splitting for large components
- [ ] SEO metadata configured
- [ ] Accessibility tested (WCAG 2.1 AA)
- [ ] Performance tested (Lighthouse score >90)
- [ ] Mobile responsive
- [ ] Browser compatibility tested
- [ ] Error tracking configured (Sentry)
- [ ] Analytics configured

---

This workflow ensures production-grade frontend architecture with performance, security, and maintainability.
