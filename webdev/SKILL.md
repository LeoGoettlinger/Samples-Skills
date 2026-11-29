---
name: webdev
description: Moderne Webentwicklung - React, Vue, Svelte, TypeScript, Next.js, Astro, Performance, Testing, Deployment, Architecture
---

# Web Development Skill

Umfassender Skill für professionelle moderne Webentwicklung.

## Tech Stack Overview (2024/2025)

### Frontend Frameworks
| Framework | Stärken | Best For |
|-----------|---------|----------|
| **React 18+** | Ökosystem, Jobs, Concurrent Features, RSC | Large Apps, Teams, Enterprise |
| **Next.js 14+** | Full-Stack, App Router, Server Components, ISR | Production Apps, SEO, E-Commerce |
| **Vue 3 + Nuxt 3** | DX, Composition API, TypeScript, Performance | Progressive Enhancement, Teams |
| **Svelte 5 + SvelteKit** | Compiler, Less Boilerplate, Runes, Performance | DX-focused, Small Bundles |
| **Astro 4+** | Islands, Multi-Framework, Content-Focused | Blogs, Docs, Marketing, Hybrid |
| **SolidJS** | Fine-grained Reactivity, No VDOM, Tiny | High Performance, Embedded |
| **Qwik** | Resumability, Zero Hydration, Streaming | Extreme Performance, Mobile |

### Language & Tooling
- **TypeScript 5+** – Strict Mode, Satisfies, Const Type Parameters
- **Vite 5+** – Dev Server, Build, Plugin Ecosystem
- **Bun** – Fast Runtime, Bundler, Test Runner, Package Manager
- **pnpm** – Disk-efficient, Strict, Workspaces
- **Turborepo / Nx** – Monorepo Build System

### Styling
| Approach | Tools | When |
|----------|-------|------|
| **CSS-First** | CSS Modules, PostCSS, Lightning CSS | Native, No Runtime |
| **Utility-First** | Tailwind CSS 3+, UnoCSS | Rapid UI, Consistency |
| **CSS-in-JS** | Panda CSS, Vanilla Extract, Stitches | Type-safe, Theming |
| **Component Libs** | shadcn/ui, Radix UI, Headless UI, Ark UI | Accessible Primitives |

### State Management
| Type | Tools | Use Case |
|------|-------|----------|
| **Server State** | TanStack Query v5, SWR, Apollo Client | API Caching, Sync |
| **Client State** | Zustand, Jotai, Valtio, Signals | UI State, Simple |
| **Complex State** | Redux Toolkit, XState, Effect | Business Logic, Machines |
| **Forms** | React Hook Form + Zod, FormKit, Conform | Validation, DX |

### Backend / Full-Stack
| Runtime | Framework | Database | ORM |
|---------|-----------|----------|-----|
| **Node 20+** | Hono, Fastify, Express | PostgreSQL | Drizzle, Prisma |
| **Bun** | Elysia, Hono | SQLite (Turso), MySQL | Drizzle, Kysely |
| **Deno** | Fresh, Oak | Edge DBs | Various |
| **Cloudflare Workers** | Hono, itty-router | D1, KV, R2 | Drizzle |

## Projektstruktur (Monorepo Best Practice)

```
my-web-app/
├── apps/
│   ├── web/                 # Next.js / Astro / SvelteKit App
│   │   ├── src/
│   │   │   ├── app/         # App Router (Next) / Routes (SvelteKit)
│   │   │   ├── components/  # Shared UI Components
│   │   │   ├── lib/         # Utilities, Config, Clients
│   │   │   ├── hooks/       # Custom Hooks
│   │   │   ├── styles/      # Global Styles, Tailwind Config
│   │   │   └── types/       # TypeScript Types
│   │   ├── public/
│   │   ├── package.json
│   │   └── tsconfig.json
│   ├── api/                 # Backend API (Hono/Fastify/Next API)
│   │   ├── src/
│   │   │   ├── routes/      # API Routes
│   │   │   ├── middleware/  # Auth, Logging, Validation
│   │   │   ├── services/    # Business Logic
│   │   │   ├── db/          # Database Client, Schema
│   │   │   └── utils/
│   │   └── package.json
│   └── docs/                # Astro/Nextra Documentation
├── packages/
│   ├── ui/                  # Shared Component Library
│   │   ├── src/
│   │   │   ├── components/
│   │   │   ├── hooks/
│   │   │   ├── utils/
│   │   │   └── styles/
│   │   └── package.json
│   ├── config/              # Shared Config (ESLint, TS, Tailwind)
│   │   ├── eslint/
│   │   ├── typescript/
│   │   └── tailwind/
│   ├── database/            # Shared DB Schema, Types
│   │   ├── schema/
│   │   ├── migrations/
│   │   └── package.json
│   └── validators/          # Shared Zod/Valibot Schemas
├── tooling/
│   ├── eslint-config/
│   ├── prettier-config/
│   └── typescript-config/
├── turbo.json               # Turborepo Config
├── package.json             # Root Workspace
├── pnpm-workspace.yaml
├── tsconfig.base.json
└── README.md
```

## TypeScript Config (Strict Modern)

```json
// tsconfig.base.json
{
  "compilerOptions": {
    "target": "ES2022",
    "lib": ["ES2022", "DOM", "DOM.Iterable"],
    "module": "ESNext",
    "moduleResolution": "Bundler",
    "jsx": "react-jsx",
    "strict": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,
    "noPropertyAccessFromIndexSignature": true,
    "exactOptionalPropertyTypes": true,
    "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true,
    "resolveJsonModule": true,
    "isolatedModules": true,
    "allowSyntheticDefaultImports": true,
    "esModuleInterop": true,
    "declaration": true,
    "declarationMap": true,
    "sourceMap": true,
    "baseUrl": ".",
    "paths": {
      "@/*": ["apps/web/src/*"],
      "@ui/*": ["packages/ui/src/*"],
      "@db/*": ["packages/database/src/*"]
    }
  },
  "exclude": ["node_modules", "dist", "build", ".turbo"]
}
```

## React 18+ Patterns (Next.js App Router)

### Server Components (Default)
```tsx
// apps/web/src/app/products/[id]/page.tsx
import { Metadata } from 'next';
import { notFound } from 'next/navigation';
import { getProduct } from '@/lib/db/products';
import { ProductCard } from '@/components/product-card';
import { Reviews } from '@/components/reviews';

interface PageProps {
  params: Promise<{ id: string }>;
}

export async function generateMetadata({ params }: PageProps): Promise<Metadata> {
  const { id } = await params;
  const product = await getProduct(id);
  return { title: product?.name, description: product?.description };
}

export default async function ProductPage({ params }: PageProps) {
  const { id } = await params;
  const product = await getProduct(id);
  
  if (!product) notFound();
  
  return (
    <article>
      <ProductCard product={product} />
      <Reviews productId={id} /> {/* Client Component */}
    </article>
  );
}
```

### Client Components (Interactive)
```tsx
// apps/web/src/components/reviews.tsx
'use client';

import { useState, useTransition } from 'react';
import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { z } from 'zod';
import { Button, Textarea } from '@ui/components';

const reviewSchema = z.object({
  rating: z.number().min(1).max(5),
  comment: z.string().min(10).max(1000),
});

export function Reviews({ productId }: { productId: string }) {
  const queryClient = useQueryClient();
  const [isPending, startTransition] = useTransition();
  
  const { data: reviews } = useQuery({
    queryKey: ['reviews', productId],
    queryFn: () => fetch(`/api/products/${productId}/reviews`).then(r => r.json()),
  });
  
  const mutation = useMutation({
    mutationFn: (data: z.infer<typeof reviewSchema>) => 
      fetch(`/api/products/${productId}/reviews`, {
        method: 'POST',
        body: JSON.stringify(data),
      }).then(r => r.json()),
    onSuccess: () => {
      queryClient.invalidateQueries({ queryKey: ['reviews', productId] });
    },
  });
  
  return (
    <section>
      <h2>Reviews ({reviews?.length ?? 0})</h2>
      <ReviewList reviews={reviews} />
      <ReviewForm onSubmit={mutation.mutate} pending={isPending} />
    </section>
  );
}
```

### Server Actions (Mutations)
```tsx
// apps/web/src/app/products/[id]/actions.ts
'use server';

import { revalidatePath } from 'next/cache';
import { z } from 'zod';
import { db } from '@/lib/db';
import { auth } from '@/lib/auth';

const schema = z.object({
  rating: z.number().min(1).max(5),
  comment: z.string().min(10).max(1000),
});

export async function createReview(productId: string, formData: FormData) {
  const session = await auth();
  if (!session?.user) throw new Error('Unauthorized');
  
  const data = schema.parse({
    rating: Number(formData.get('rating')),
    comment: formData.get('comment'),
  });
  
  await db.review.create({
    data: { ...data, productId, userId: session.user.id },
  });
  
  revalidatePath(`/products/${productId}`);
}
```

## Data Fetching & Caching (TanStack Query v5)

```tsx
// apps/web/src/lib/query-client.ts
import { QueryClient } from '@tanstack/react-query';

export function createQueryClient() {
  return new QueryClient({
    defaultOptions: {
      queries: {
        staleTime: 1000 * 60 * 5, // 5 min
        gcTime: 1000 * 60 * 30,   // 30 min
        retry: (failureCount, error) => {
          if (error instanceof Response && error.status >= 400 && error.status < 500) return false;
          return failureCount < 3;
        },
        refetchOnWindowFocus: false,
      },
    },
  });
}

// apps/web/src/hooks/useProducts.ts
import { useQuery, useInfiniteQuery } from '@tanstack/react-query';

export function useProducts(filters: ProductFilters) {
  return useQuery({
    queryKey: ['products', filters],
    queryFn: () => fetchProducts(filters),
    placeholderData: (prev) => prev, // Keep previous data while fetching
  });
}

export function useInfiniteProducts(filters: Omit<ProductFilters, 'page'>) {
  return useInfiniteQuery({
    queryKey: ['products', 'infinite', filters],
    queryFn: ({ pageParam }) => fetchProducts({ ...filters, page: pageParam }),
    initialPageParam: 1,
    getNextPageParam: (lastPage) => lastPage.nextPage,
  });
}
```

## Forms & Validation (React Hook Form + Zod)

```tsx
// apps/web/src/components/forms/login-form.tsx
'use client';

import { useForm } from 'react-hook-form';
import { zodResolver } from '@hookform/resolvers/zod';
import { z } from 'zod';
import { Button, Input, Label } from '@ui/components';
import { useAuth } from '@/hooks/use-auth';

const schema = z.object({
  email: z.string().email('Invalid email'),
  password: z.string().min(8, 'Min 8 characters'),
  remember: z.boolean().optional(),
});

type FormData = z.infer<typeof schema>;

export function LoginForm() {
  const { login } = useAuth();
  const { register, handleSubmit, formState: { errors, isSubmitting } } = useForm<FormData>({
    resolver: zodResolver(schema),
    defaultValues: { remember: false },
  });
  
  const onSubmit = async (data: FormData) => {
    await login(data.email, data.password, data.remember);
  };
  
  return (
    <form onSubmit={handleSubmit(onSubmit)} noValidate>
      <div>
        <Label htmlFor="email">Email</Label>
        <Input id="email" {...register('email')} aria-invalid={!!errors.email} />
        {errors.email && <span role="alert">{errors.email.message}</span>}
      </div>
      <div>
        <Label htmlFor="password">Password</Label>
        <Input id="password" type="password" {...register('password')} aria-invalid={!!errors.password} />
        {errors.password && <span role="alert">{errors.password.message}</span>}
      </div>
      <Button type="submit" disabled={isSubmitting}>
        {isSubmitting ? 'Signing in...' : 'Sign in'}
      </Button>
    </form>
  );
}
```

## Styling: Tailwind CSS 3.4+ (Modern)

```css
/* apps/web/src/styles/globals.css */
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --color-primary: 220 90% 56%;
    --color-primary-foreground: 0 0% 100%;
    --color-secondary: 220 14% 96%;
    --color-secondary-foreground: 220 9% 46%;
    --radius: 0.5rem;
  }
  .dark {
    --color-primary: 220 90% 65%;
    --color-secondary: 220 14% 18%;
  }
}

@layer components {
  .btn {
    @apply inline-flex items-center justify-center rounded-lg px-4 py-2 text-sm font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none;
  }
  .btn-primary {
    @apply btn bg-primary text-primary-foreground hover:bg-primary/90 focus:ring-primary;
  }
  .input {
    @apply flex h-10 w-full rounded-lg border border-gray-300 bg-white px-3 py-2 text-sm placeholder:text-gray-400 focus:outline-none focus:ring-2 focus:ring-primary focus:border-transparent dark:border-gray-600 dark:bg-gray-900;
  }
}
```

```tsx
// apps/web/src/components/ui/button.tsx
'use client';

import { Slot, composeRenderProps } from 'radix-ui';
import { cva, type VariantProps } from 'class-variance-authority';
import { cn } from '@/lib/utils';

const buttonVariants = cva(
  'inline-flex items-center justify-center rounded-lg px-4 py-2 text-sm font-medium transition-colors focus:outline-none focus:ring-2 focus:ring-offset-2 disabled:opacity-50 disabled:pointer-events-none',
  {
    variants: {
      variant: {
        default: 'bg-primary text-primary-foreground hover:bg-primary/90',
        destructive: 'bg-destructive text-destructive-foreground hover:bg-destructive/90',
        outline: 'border border-gray-300 bg-transparent hover:bg-gray-100 dark:border-gray-600 dark:hover:bg-gray-800',
        secondary: 'bg-secondary text-secondary-foreground hover:bg-secondary/80',
        ghost: 'hover:bg-gray-100 dark:hover:bg-gray-800',
        link: 'text-primary underline-offset-4 hover:underline',
      },
      size: {
        default: 'h-10 px-4 py-2',
        sm: 'h-9 rounded-md px-3',
        lg: 'h-11 rounded-lg px-8',
        icon: 'h-10 w-10',
      },
    },
    defaultVariants: { variant: 'default', size: 'default' },
  }
);

interface ButtonProps extends React.ButtonHTMLAttributes<HTMLButtonElement>, VariantProps<typeof buttonVariants> {
  asChild?: boolean;
}

export const Button = React.forwardRef<HTMLButtonElement, ButtonProps>(
  ({ className, variant, size, asChild = false, ...props }, ref) => {
    const Comp = asChild ? Slot : 'button';
    return (
      <Comp
        className={cn(buttonVariants({ variant, size, className }))}
        ref={ref}
        {...props}
      />
    );
  }
);
Button.displayName = 'Button';
```

## API Layer (Hono + Zod + OpenAPI)

```ts
// apps/api/src/routes/products.ts
import { Hono } from 'hono';
import { zValidator } from '@hono/zod-validator';
import { z } from 'zod';
import { db } from '@/db';
import { products } from '@/db/schema';
import { eq, ilike, and, desc } from 'drizzle-orm';

const productSchema = z.object({
  name: z.string().min(1).max(255),
  description: z.string().optional(),
  price: z.number().positive(),
  categoryId: z.string().uuid(),
  imageUrl: z.string().url().optional(),
});

const listQuery = z.object({
  page: z.coerce.number().positive().default(1),
  limit: z.coerce.number().min(1).max(100).default(20),
  category: z.string().uuid().optional(),
  search: z.string().optional(),
  sort: z.enum(['name', 'price', 'createdAt']).default('createdAt'),
  order: z.enum(['asc', 'desc']).default('desc'),
});

export const productsRouter = new Hono()
  .get('/', zValidator('query', listQuery), async (c) => {
    const { page, limit, category, search, sort, order } = c.req.valid('query');
    const where = and(
      category ? eq(products.categoryId, category) : undefined,
      search ? ilike(products.name, `%${search}%`) : undefined,
    );
    
    const [data, total] = await Promise.all([
      db.select().from(products)
        .where(where)
        .orderBy(order === 'asc' ? products[sort] : desc(products[sort]))
        .limit(limit)
        .offset((page - 1) * limit),
      db.$count(products, where),
    ]);
    
    return c.json({ data, page, limit, total, totalPages: Math.ceil(total / limit) });
  })
  .get('/:id', async (c) => {
    const product = await db.query.products.findFirst({
      where: eq(products.id, c.req.param('id')),
      with: { category: true, reviews: true },
    });
    if (!product) return c.notFound();
    return c.json(product);
  })
  .post('/', zValidator('json', productSchema), async (c) => {
    const data = c.req.valid('json');
    const [product] = await db.insert(products).values(data).returning();
    return c.json(product, 201);
  })
  .patch('/:id', zValidator('json', productSchema.partial()), async (c) => {
    const data = c.req.valid('json');
    const [product] = await db.update(products)
      .set(data).where(eq(products.id, c.req.param('id'))).returning();
    if (!product) return c.notFound();
    return c.json(product);
  })
  .delete('/:id', async (c) => {
    const result = await db.delete(products).where(eq(products.id, c.req.param('id')));
    if (result.rowsAffected === 0) return c.notFound();
    return c.body(null, 204);
  });
```

## Database (Drizzle ORM + PostgreSQL)

```ts
// packages/database/src/schema/products.ts
import { pgTable, uuid, varchar, text, numeric, timestamp, integer, boolean, index } from 'drizzle-orm/pg-core';
import { relations } from 'drizzle-orm';
import { categories } from './categories';
import { reviews } from './reviews';

export const products = pgTable('products', {
  id: uuid('id').primaryKey().defaultRandom(),
  name: varchar('name', { length: 255 }).notNull(),
  slug: varchar('slug', { length: 255 }).notNull().unique(),
  description: text('description'),
  price: numeric('price', { precision: 10, scale: 2 }).notNull(),
  compareAtPrice: numeric('compare_at_price', { precision: 10, scale: 2 }),
  sku: varchar('sku', { length: 100 }).unique(),
  inventory: integer('inventory').default(0),
  isActive: boolean('is_active').default(true),
  categoryId: uuid('category_id').references(() => categories.id).notNull(),
  imageUrl: varchar('image_url', { length: 500 }),
  createdAt: timestamp('created_at').defaultNow().notNull(),
  updatedAt: timestamp('updated_at').defaultNow().notNull(),
}, (table) => ({
  nameIdx: index('products_name_idx').on(table.name),
  categoryIdx: index('products_category_idx').on(table.categoryId),
  activeIdx: index('products_active_idx').on(table.isActive),
}));

export const productsRelations = relations(products, ({ one, many }) => ({
  category: one(categories, { fields: [products.categoryId], references: [categories.id] }),
  reviews: many(reviews),
}));

// packages/database/src/index.ts
import { drizzle } from 'drizzle-orm/node-postgres';
import { Pool } from 'pg';
import * as schema from './schema';

const pool = new Pool({ connectionString: process.env.DATABASE_URL });
export const db = drizzle(pool, { schema });
export type DB = typeof db;
```

## Authentication (NextAuth v5 / Auth.js)

```ts
// apps/web/src/lib/auth.ts
import NextAuth from 'next-auth';
import { PrismaAdapter } from '@auth/prisma-adapter';
import Credentials from 'next-auth/providers/credentials';
import Google from 'next-auth/providers/google';
import GitHub from 'next-auth/providers/github';
import { db } from '@/lib/db';
import { compare } from 'bcryptjs';
import { z } from 'zod';

export const { handlers, auth, signIn, signOut } = NextAuth({
  adapter: PrismaAdapter(db),
  providers: [
    Google({ clientId: process.env.GOOGLE_ID, clientSecret: process.env.GOOGLE_SECRET }),
    GitHub({ clientId: process.env.GITHUB_ID, clientSecret: process.env.GITHUB_SECRET }),
    Credentials({
      name: 'Email/Password',
      credentials: { email: { label: 'Email', type: 'email' }, password: { label: 'Password', type: 'password' } },
      authorize: async (credentials) => {
        const { email, password } = z.object({
          email: z.string().email(),
          password: z.string().min(8),
        }).parse(credentials);
        
        const user = await db.user.findUnique({ where: { email } });
        if (!user?.passwordHash) return null;
        
        const valid = await compare(password, user.passwordHash);
        if (!valid) return null;
        
        return { id: user.id, email: user.email, name: user.name, role: user.role };
      },
    }),
  ],
  callbacks: {
    async jwt({ token, user }) {
      if (user) token.role = (user as any).role;
      return token;
    },
    async session({ session, token }) {
      session.user.role = token.role;
      return session;
    },
  },
});
```

## Testing Strategy

```ts
// apps/web/src/components/__tests__/button.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { Button } from '@/components/ui/button';
import userEvent from '@testing-library/user-event';

describe('Button', () => {
  it('renders with children', () => {
    render(<Button>Click me</Button>);
    expect(screen.getByRole('button', { name: 'Click me' })).toBeInTheDocument();
  });
  
  it('handles click', async () => {
    const handleClick = vi.fn();
    render(<Button onClick={handleClick}>Click</Button>);
    await userEvent.click(screen.getByRole('button'));
    expect(handleClick).toHaveBeenCalledOnce();
  });
  
  it('applies variant classes', () => {
    render(<Button variant="destructive">Delete</Button>);
    expect(screen.getByRole('button')).toHaveClass('bg-destructive');
  });
});

// apps/api/src/routes/__tests__/products.test.ts
import { describe, it, expect, beforeEach, vi } from 'vitest';
import { productsRouter } from '../products';
import { db } from '@/db';

vi.mock('@/db', () => ({
  db: {
    select: vi.fn().mockReturnThis(),
    from: vi.fn().mockReturnThis(),
    where: vi.fn().mockReturnThis(),
    orderBy: vi.fn().mockReturnThis(),
    limit: vi.fn().mockReturnThis(),
    offset: vi.fn().mockReturnThis(),
    $count: vi.fn().mockResolvedValue(100),
  },
}));

describe('Products API', () => {
  it('returns paginated products', async () => {
    const req = new Request('http://localhost/api/products?page=1&limit=10');
    const res = await productsRouter.fetch(req);
    expect(res.status).toBe(200);
    const json = await res.json();
    expect(json.data).toBeDefined();
    expect(json.page).toBe(1);
  });
});
```

## Performance & Core Web Vitals

```tsx
// apps/web/next.config.js
/** @type {import('next').NextConfig} */
const nextConfig = {
  reactStrictMode: true,
  experimental: {
    optimizePackageImports: ['@ui/components', 'lucide-react'],
  },
  images: {
    formats: ['image/avif', 'image/webp'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920, 2560, 3840],
    imageSizes: [16, 32, 48, 64, 96, 128, 256, 384],
  },
  compress: true,
  poweredByHeader: false,
};

module.exports = nextConfig;
```

```tsx
// apps/web/src/app/layout.tsx - Font Optimization
import { Inter, Roboto_Mono } from 'next/font/google';

const inter = Inter({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-inter',
  preload: true,
});

const robotoMono = Roboto_Mono({
  subsets: ['latin'],
  display: 'swap',
  variable: '--font-mono',
});

export default function RootLayout({ children }) {
  return (
    <html lang="en" class={`${inter.variable} ${robotoMono.variable} antialiased`}>
      <body>{children}</body>
    </html>
  );
}
```

## Deployment & CI/CD

```yaml
# .github/workflows/ci.yml
name: CI
on: [push, pull_request]
jobs:
  lint-typecheck:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run lint typecheck
  
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run test --filter=web --filter=api
  
  build:
    needs: [lint-typecheck, test]
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: pnpm/action-setup@v3
      - uses: actions/setup-node@v4
        with: { node-version: 20, cache: 'pnpm' }
      - run: pnpm install --frozen-lockfile
      - run: pnpm turbo run build
      - uses: actions/upload-artifact@v4
        with: { name: build, path: apps/**/.next/ }

  deploy-preview:
    needs: build
    if: github.event_name == 'pull_request'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: build, path: apps/web/.next/ }
      - uses: amondnet/vercel-action@v25
        with: { vercel-token: ${{ secrets.VERCEL_TOKEN }}, vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}, vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}, vercel-args: '--prod=false' }

  deploy-prod:
    needs: build
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/download-artifact@v4
        with: { name: build, path: apps/web/.next/ }
      - uses: amondnet/vercel-action@v25
        with: { vercel-token: ${{ secrets.VERCEL_TOKEN }}, vercel-org-id: ${{ secrets.VERCEL_ORG_ID }}, vercel-project-id: ${{ secrets.VERCEL_PROJECT_ID }}, vercel-args: '--prod=true' }
```

## Accessibility Checklist

- [ ] Semantic HTML (header, main, nav, article, section, aside, footer)
- [ ] Heading hierarchy (h1 → h2 → h3)
- [ ] Color contrast (WCAG AA: 4.5:1, AAA: 7:1)
- [ ] Focus indicators (visible, not outline: none)
- [ ] ARIA labels on icon buttons, form inputs
- [ ] Keyboard navigation (Tab, Enter, Escape, Arrows)
- [ ] Screen reader testing (NVDA, VoiceOver)
- [ ] Reduced motion (`prefers-reduced-motion`)
- [ ] Alt text for images, empty for decorative
- [ ] Form labels associated with inputs
- [ ] Error messages announced (aria-live)
- [ ] Language attribute on html element

## Security Headers (Next.js)

```ts
// apps/web/next.config.js - async headers
async headers() {
  return [
    {
      source: '/:path*',
      headers: [
        { key: 'X-DNS-Prefetch-Control', value: 'on' },
        { key: 'X-Content-Type-Options', value: 'nosniff' },
        { key: 'X-Frame-Options', value: 'DENY' },
        { key: 'X-XSS-Protection', value: '1; mode=block' },
        { key: 'Referrer-Policy', value: 'strict-origin-when-cross-origin' },
        { key: 'Permissions-Policy', value: 'camera=(), microphone=(), geolocation=()' },
        { key: 'Content-Security-Policy', value: `
          default-src 'self';
          script-src 'self' 'unsafe-eval' 'unsafe-inline' https://vercel.live;
          style-src 'self' 'unsafe-inline' https://fonts.googleapis.com;
          font-src 'self' data: https://fonts.gstatic.com;
          img-src 'self' data: https:;
          connect-src 'self' https://api.stripe.com;
          frame-src https://js.stripe.com;
        `.replace(/\s+/g, ' ').trim() },
      ],
    },
  ];
}
```

## Referenzen
- React 18 Docs: https://react.dev/
- Next.js 14 App Router: https://nextjs.org/docs/app
- TanStack Query v5: https://tanstack.com/query/latest
- Drizzle ORM: https://orm.drizzle.team/
- Hono: https://hono.dev/
- Tailwind CSS: https://tailwindcss.com/
- shadcn/ui: https://ui.shadcn.com/
- TypeScript 5: https://www.typescriptlang.org/
- Web Vitals: https://web.dev/vitals/
- WCAG 2.1: https://www.w3.org/WAI/WCAG21/quickref/