---
name: e2e-automation-master
description: Uses the Antigravity Browser Subagent to perform end-to-end testing, visual verification, and UI flow validation.
---

# E2E Automation Master

## 1. Trigger Criteria

- After `clean-code-guardian` approves implementation
- User says "verify the UI", "test the checkout flow"
- Reproducing a frontend bug
- Keywords: "E2E test", "browser test", "visual regression", "Playwright"

## 2. Verification Protocol

### Step 1: Launch Browser
Use Antigravity Browser Subagent:
```
Target: localhost:3000 or staging URL
Recording: <test_name>_recording
```

### Step 2: Flow Execution
Execute user journey using Playwright patterns:
```typescript
// Navigate
await page.goto('/login');

// Interact
await page.fill('[name="email"]', 'test@example.com');
await page.click('button[type="submit"]');

// Wait for async
await page.waitForSelector('.dashboard');

// Assert
await expect(page.locator('h1')).toContainText('Welcome');
```

### Step 3: Assertions

| Type | Use Case | Example |
|------|----------|---------|
| Text content | Verify copy | `expect(el).toContainText('Success')` |
| Visibility | Element shown | `expect(el).toBeVisible()` |
| URL | Navigation | `expect(page).toHaveURL('/dashboard')` |
| Screenshot | Visual state | `expect(page).toHaveScreenshot()` |

### Step 4: Artifact Generation
**Required for every test:**
- Screenshot on failure
- Video recording of flow
- Console logs captured

### Step 5: Visual Regression
Compare against baseline:
```bash
npx playwright test --update-snapshots  # Update baseline
npx playwright test                      # Compare
```

## 3. Test Patterns

### Page Object Pattern
```typescript
class LoginPage {
  constructor(private page: Page) {}
  
  async login(email: string, password: string) {
    await this.page.fill('[name="email"]', email);
    await this.page.fill('[name="password"]', password);
    await this.page.click('button[type="submit"]');
  }
}
```

### Flake Resistance
```typescript
// Bad: Fixed wait
await page.waitForTimeout(2000);

// Good: Wait for element
await page.waitForSelector('.loaded');

// Good: Wait for network idle
await page.waitForLoadState('networkidle');
```

## 4. Principles

| Principle | Description |
|-----------|-------------|
| **User-Centric** | Test as human would, not DOM inspection |
| **Flake-Resistant** | Always use waitFor, avoid timeouts |
| **Evidence-Based** | Every test produces artifact |
| **Isolated** | Tests don't depend on each other |

## 5. Downstream Integration

- Runs after **tdd-enforcer** unit tests pass
- Blocks deployment if critical flows fail
- Reports to **observability-engineer** on test metrics