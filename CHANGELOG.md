# CHANGELOG — Deviations from Specification

## Version 1.0.0 — Initial Sprint

### Intentional Deviations

#### 1. Swagger UI serves from `specs/openapi.yaml` (not embedded)
**Spec implied**: Swagger UI generated from code annotations.
**Implemented**: `swagger-ui-express` reads `specs/openapi.yaml` directly from the filesystem.
**Reason**: Avoids duplication — the openapi.yaml is already written for Assignment 1 and is the single source of truth. Code annotations would drift from the spec document.

#### 2. `Redlock` v4.x used instead of v5
**Spec referenced**: Redis Redlock (no version specified).
**Implemented**: `redlock@4.2.0` (stable). v5 is still in beta (`5.0.0-beta.2`) and has breaking API changes and known issues with the acquire/release pattern.
**API difference**: v4 uses `redlock.lock(key, ttl)` / `lock.unlock()` vs v5's `redlock.acquire([key], ttl)` / `lock.release()`.

#### 3. Reports served from `app.js` inline handlers
**Spec implied**: Separate controller file for reports.
**Implemented**: Reports (`/reports/dead-stock`, `/reports/inventory-summary`) defined inline in `app.js` using `asyncHandler`.
**Reason**: Reports aggregate data from multiple existing services without new business logic. A separate controller file would be a premature abstraction with no testability benefit at this stage.

#### 4. No `jest.config.js` separate file
**Spec implied**: Separate config file.
**Implemented**: Jest config embedded in `package.json` under the `"jest"` key.
**Reason**: Reduces file count; `package.json` jest config is a standard Node.js convention fully supported by Jest.

#### 5. SuperAdmin creation via API endpoint restricted
**Spec**: "Constraints: SUPER_ADMIN role cannot be registered via the API."
**Implemented**: `RegisterInput` Zod schema rejects `SUPER_ADMIN` role with 422.
**Reason**: Security requirement — SuperAdmin accounts must be created via direct database access or a seed script, not through the public API.

### Known Limitations (Sprint 1)

- Location creation endpoint not yet implemented (locations must be created directly via Prisma Studio or seed scripts for testing)
- DeadStockRule management endpoint not yet implemented (rules created directly in DB)
- Export functionality (CSV) not yet implemented — planned for Sprint 2
- Webhook/notification system for dead stock alerts not yet implemented
- `FAILED` transfer status can only be set manually (no automatic failure detection yet)
