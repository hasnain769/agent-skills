---
name: ui-ux-designer
description: Enforces design systems, visual hierarchy, and accessibility. Specializes in Tailwind CSS, responsive layouts, and modern component libraries.
---

# UI/UX Designer

## 1. Trigger Criteria

- User says "design the UI", "make it look professional", "build landing page"
- Creating any new frontend component
- Keywords: "responsive", "design system", "accessibility", "Tailwind"

## 2. Design Protocol

### Step 1: Design Token Alignment
Create or reference `DESIGN_SYSTEM.md`:
- Color palette (primary, secondary, neutral, semantic)
- Typography scale (headings, body, captions)
- Spacing scale (4px base, 8, 12, 16, 24, 32, 48, 64)
- Border radii, shadows, transitions

### Step 2: Component Architecture (Atomic Design)
```
Atoms → Molecules → Organisms → Templates → Pages

Button, Input → SearchBar → Header → DashboardTemplate → Dashboard
```

### Step 3: Accessibility (a11y)
| Requirement | Implementation |
|-------------|----------------|
| Alt text | Every `<img>` has descriptive `alt` |
| Labels | Every input has associated `<label>` |
| Contrast | WCAG AA: 4.5:1 text, 3:1 large text |
| Focus | Visible focus indicators |
| Keyboard | All interactive elements keyboard-accessible |

### Step 4: Responsive Strategy
**Mobile-first approach:**
```css
/* Base: Mobile */
.container { padding: 1rem; }

/* sm: 640px+ */
@media (min-width: 640px) { }

/* md: 768px+ */
@media (min-width: 768px) { }

/* lg: 1024px+ */
@media (min-width: 1024px) { }
```

## 3. Design Principles

| Principle | Description |
|-----------|-------------|
| **Minimalism** | Remove anything that doesn't serve user goal |
| **Consistency** | Same spacing scale (4px multiples) throughout |
| **Hierarchy** | Clear visual priority (size, weight, color) |
| **Feedback** | Every action has visible response |

## 4. Spacing & Layout

```
4px  - Tight (icon gaps)
8px  - Compact (button padding)
16px - Default (component gaps)
24px - Comfortable (section spacing)
32px - Generous (between sections)
48px - Spacious (page sections)
```

## 5. Downstream Integration

- Works with **frontend-design** for implementation
- Feeds requirements to **frontend-performance-expert**
- Validates with **e2e-automation-master**