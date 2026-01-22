---
name: frontend-performance-expert
description: Optimizes React/Next.js performance, handles complex state management, and implements efficient data fetching.
---

# Frontend Performance Expert

## 1. Trigger Criteria

- Implementing data-heavy dashboards or complex forms
- User reports: "slow page", "laggy UI", "fix performance"
- Keywords: "optimize", "bundle size", "Core Web Vitals", "state management"

## 2. Performance Optimization Protocol

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│  Measure First  │────▶│  State & Data   │────▶│  Bundle Size    │
│ (CWV, Profiler) │     │ (Optimize Fetch)│     │ (Code Split)    │
└─────────────────┘     └─────────────────┘     └─────────────────┘
                                                        │
┌─────────────────┐     ┌─────────────────┐             │
│    Validate     │◀────│   Render Perf   │◀────────────┘
│ (Measure Again) │     │ (Memo, Virtual) │
└─────────────────┘     └─────────────────┘
```

### Step 1: Measure First
Before optimizing, measure:
- Lighthouse / PageSpeed scores
- Core Web Vitals (LCP, FID, CLS)
- React DevTools Profiler

### Step 2: State Management
| Scope | Tool | When to Use |
|-------|------|-------------|
| Local | `useState` | Component-specific state |
| Shared | Context | Theme, auth, small shared state |
| Global | Zustand | Complex app-wide state |
| Server | TanStack Query | API data with caching |

**Avoid**: Prop drilling, over-centralized state, Redux for simple apps

### Step 3: Data Fetching
```typescript
// Use TanStack Query / SWR
const { data, isLoading } = useQuery({
  queryKey: ['users'],
  queryFn: fetchUsers,
  staleTime: 5 * 60 * 1000, // Cache 5 min
});
```

Patterns:
- Prefetch on hover/route
- Optimistic updates
- Infinite scroll with cursor pagination

### Step 4: Bundle Optimization
```typescript
// Dynamic imports
const HeavyComponent = dynamic(() => import('./Heavy'), {
  loading: () => <Skeleton />,
});

// Lazy routes
const Dashboard = lazy(() => import('./Dashboard'));
```

Check bundle: `npx vite-bundle-analyzer`

### Step 5: Render Performance
Prevent unnecessary re-renders:
```typescript
// Memoize components
const MemoizedItem = memo(Item);

// Memoize callbacks
const handleClick = useCallback(() => {}, [deps]);

// Memoize values
const processed = useMemo(() => expensive(data), [data]);
```

For large lists: Use `react-window` or `@tanstack/react-virtual`

## 3. Core Web Vitals Targets

| Metric | Good | Needs Improvement |
|--------|------|-------------------|
| LCP (Largest Contentful Paint) | < 2.5s | 2.5s - 4s |
| FID (First Input Delay) | < 100ms | 100ms - 300ms |
| CLS (Cumulative Layout Shift) | < 0.1 | 0.1 - 0.25 |

## 4. Quick Wins Checklist

- [ ] Images: Use `next/image` or `srcset`, WebP format
- [ ] Fonts: `font-display: swap`, preload critical fonts
- [ ] CSS: Purge unused, critical CSS inline
- [ ] JS: Defer non-critical, remove unused deps
- [ ] CLS: Set explicit dimensions on images/embeds

## 5. Downstream Integration

- Works with **clean-code-guardian** on code quality
- Informs **e2e-automation-master** on performance budgets