
## Feature Flag Architecture in Next.js

This project implements a **centralized feature flag system** in a **Next.js (App Router)** application.
It focuses on controlling feature access at runtime using **user-aware** and **percentage-based rollout logic**, while keeping UI components free from scattered conditional checks.

---

## Project overview

The application demonstrates how feature access can be controlled safely and consistently by:

* Evaluating all feature flags in a single, centralized module
* Supporting gradual feature rollouts using deterministic hashing
* Gating UI rendering through a reusable feature wrapper component
* Maintaining clear separation between feature logic, user context, and UI

---

## Tech stack

* Next.js (App Router)
* React
* TypeScript
* Tailwind CSS

---

## Project structure 

```
src/
  app/
    layout.tsx
    page.tsx
    globals.css
  components/
    FeatureEnabled.tsx
    ui/
  db/
    products.ts
  lib/
    featureFlags.ts
    getUser.ts
    murmurhash.ts
    sql.ts
    utils.ts
```

---

## Feature flag implementation

### Centralized evaluation

Feature flags are defined and evaluated in:

```
src/lib/featureFlags.ts
```

Each feature flag supports:

* an enabled/disabled state
* an optional rollout percentage
* deterministic evaluation using user identity

This ensures the same user consistently receives the same feature state.

---

### Deterministic rollout logic

User-based rollout decisions are calculated by hashing:

```
(featureName + userId)
```

using a MurmurHash implementation.
This approach allows gradual feature exposure without randomness or session-based inconsistency.

---

### UI feature gating

UI components are conditionally rendered using a reusable wrapper:

```
src/components/FeatureEnabled.tsx
```

Example usage:

```tsx
<FeatureEnabled featureFlag="example-feature">
  {/* gated UI */}
</FeatureEnabled>
```

This keeps feature flag logic out of presentation components and avoids conditional sprawl.

---

## Data and user context

* `db/products.ts` provides a lightweight data source used by the UI
* `lib/getUser.ts` supplies a simple user context used for feature evaluation

These are intentionally minimal to keep the focus on feature flag architecture.

---

## Running the project

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Open:

```
http://localhost:3000
```

---

## Design considerations

* Feature flags are centralized to improve maintainability
* UI gating is handled declaratively through a reusable component
* Rollout logic is deterministic to ensure consistent user experience
* Application layers are kept separate for clarity and extensibility

---

## License

MIT

---

