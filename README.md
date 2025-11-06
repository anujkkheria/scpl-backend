# SCPL Backend API

Express + MongoDB backend API for Screen Content Playlist Management system with authentication, screens, and playlists management.

## Table of Contents

- [Quick Start](#quick-start)
- [Data Model Diagram](#data-model-diagram)
- [API Shapes](#api-shapes)
- [Validation & Security](#validation--security)
- [Decisions Log](#decisions-log)
- [Seed Script](#seed-script)
- [Test Plan](#test-plan)

## Quick Start

### Prerequisites

- Node.js 18+
- MongoDB (local or cloud instance)
- npm or yarn

### Installation

```bash
npm install
```

### Environment Variables

Create a `.env` file in the root directory:

```env
PORT=3000
MONGODB_URI=mongodb://localhost:27017/scpl
JWT_SECRET=your-secret-key-min-32-chars
ACCESS_TOKEN_TTL=15m

# Optional: Seed script configuration
SEED_ADMIN_EMAIL=admin@example.com
SEED_ADMIN_NAME=Admin
SEED_ADMIN_PASSWORD=Admin@12345
NODE_ENV=development
```

### Running the Server

```bash
# Development mode
npm run dev

# Production build
npm run build
npm start
```

The server will automatically:
1. Connect to MongoDB
2. Run seed scripts (creates admin user, sample screens, and playlists)
3. Start listening on the configured PORT

---

## Data Model Diagram

```mermaid
erDiagram
    User {
        ObjectId _id PK
        string name
        string email UK
        string passwordHash
        array roles
        string refreshTokenHash
        date refreshTokenExpiresAt
        date createdAt
        date updatedAt
    }
    
    Screen {
        ObjectId _id PK
        string name
        boolean isActive
        date createdAt
        date updatedAt
    }
    
    Playlist {
        ObjectId _id PK
        string name
        array items
        date createdAt
        date updatedAt
    }
    
    PlaylistItem {
        string url
    }
    
    User ||--o{ Screen : "manages (EDITOR+)"
    User ||--o{ Playlist : "creates"
    Playlist ||--o{ PlaylistItem : "contains"
```

### Schema Details

**User**
- `email`: Unique, indexed, lowercase
- `roles`: Array of `['ADMIN', 'EDITOR', 'VIEWER']`, defaults to `['VIEWER']`
- `passwordHash`: bcrypt hash (12 rounds)
- `refreshTokenHash`: Stored for token rotation (bcrypt hashed)
- `refreshTokenExpiresAt`: Expiry timestamp for refresh token

**Screen**
- `name`: Indexed for case-insensitive search
- `isActive`: Boolean toggle (default: `true`)
- Automatic timestamps (`createdAt`, `updatedAt`)

**Playlist**
- `name`: Indexed for case-insensitive search
- `items`: Array of `{ url: string }` (max 10 items)
- Automatic timestamps (`createdAt`, `updatedAt`)

---

## API Shapes

### Authentication

#### POST `/auth/login`

**Request:**
```json
{
  "email": "admin@example.com",
  "password": "Admin@12345"
}
```

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Cookies Set:**
- `refreshToken` (httpOnly, secure in production, 7 days)

**Errors:**
- `400`: Invalid input format
- `401`: Invalid credentials

---

#### POST `/auth/refresh`

**Request:**
- No body required
- Reads `refreshToken` from httpOnly cookie

**Response (200):**
```json
{
  "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

**Cookies Updated:**
- `refreshToken` (rotated, new expiry)

**Errors:**
- `400`: Malformed refresh token
- `401`: Refresh token not provided / invalid / expired

---

#### POST `/auth/logout`

**Headers:**
```
Authorization: Bearer <accessToken>
```

**Response (204):**
- No body

**Cookies Cleared:**
- `refreshToken`

**Errors:**
- `401`: Unauthorized (missing/invalid token)

---

#### POST `/auth/revoke-all`

**Headers:**
```
Authorization: Bearer <accessToken>
```

**Response (200):**
```json
{
  "message": "All tokens revoked successfully"
}
```

**Cookies Cleared:**
- `refreshToken`

**Errors:**
- `401`: Unauthorized

---

### Screens

#### GET `/screens?search=&page=1&limit=10`

**Query Parameters:**
- `search` (optional): Case-insensitive name search
- `page` (default: 1): Page number (min: 1)
- `limit` (default: 10): Items per page (min: 1, max: 100)

**Response (200):**
```json
{
  "items": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "Main Lobby",
      "isActive": true,
      "createdAt": "2024-01-01T00:00:00.000Z",
      "updatedAt": "2024-01-01T00:00:00.000Z"
    }
  ],
  "total": 3,
  "page": 1,
  "limit": 10
}
```

**Errors:**
- `400`: Invalid query parameters

---

#### PUT `/screens/:id`

**Headers:**
```
Authorization: Bearer <accessToken>
```

**Role Required:** EDITOR or ADMIN

**Response (200):**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "isActive": false
}
```

**Errors:**
- `401`: Unauthorized
- `403`: Forbidden (insufficient role)
- `404`: Screen not found

---

### Playlists

#### GET `/playlists?search=&page=1&limit=10`

**Query Parameters:**
- `search` (optional): Case-insensitive name search
- `page` (default: 1): Page number (min: 1)
- `limit` (default: 10): Items per page (min: 1, max: 100)

**Response (200):**
```json
{
  "items": [
    {
      "_id": "507f1f77bcf86cd799439011",
      "name": "Welcome Loop",
      "itemCount": 2
    }
  ],
  "total": 2,
  "page": 1,
  "limit": 10
}
```

**Errors:**
- `400`: Invalid query parameters

---

#### POST `/playlists`

**Request:**
```json
{
  "name": "My Playlist",
  "itemUrls": [
    "https://example.com/media/video.mp4",
    "https://example.com/media/image.png"
  ]
}
```

**Constraints:**
- `name`: Required, min length 1
- `itemUrls`: Optional array, max 10 URLs
- Each URL must be valid (Zod `.url()` validation)

**Response (201):**
```json
{
  "_id": "507f1f77bcf86cd799439011",
  "name": "My Playlist",
  "itemCount": 2
}
```

**Errors:**
- `400`: Invalid input (invalid URLs, too many items, etc.)

---

### Error Response Shape

All errors follow this structure:

```json
{
  "message": "Error description",
  "errors": {
    // Optional: Zod validation errors (flattened)
    "fieldErrors": {
      "email": ["Invalid email format"],
      "password": ["Password must be at least 6 characters"]
    }
  }
}
```

**Common Status Codes:**
- `400`: Bad Request (validation errors)
- `401`: Unauthorized (missing/invalid token)
- `403`: Forbidden (insufficient permissions)
- `404`: Not Found
- `500`: Internal Server Error

---

## Validation & Security

### Validation

**Approach:** Zod schema validation

**Why Zod?**
- Type-safe runtime validation
- Clear error messages
- Composable schemas
- Works well with TypeScript

**Implementation:**
- Request body validation: Zod schemas per route
- Query parameter validation: Zod with coercion (e.g., `z.coerce.number()`)
- Error responses: `parsed.error.flatten()` for structured errors

**Validation Points:**
1. **Login:** Email format, password min length
2. **Query Params:** Page/limit bounds, type coercion
3. **Playlist Creation:** URL validation (Zod `.url()`), max 10 items
4. **Refresh Token:** Format validation (split by `.`)

---

### Security

#### 1. Password Storage

**Implementation:** bcrypt with 12 rounds

**Why:**
- Industry standard for password hashing
- Adaptive cost factor (12 rounds = ~300ms hash time)
- Resistant to rainbow table attacks

#### 2. JWT Access Tokens

**Implementation:**
- Short-lived (default: 15 minutes)
- Signed with `JWT_SECRET`
- Contains `userId` and `roles`

**Why Short-Lived:**
- Limits exposure if token is compromised
- Refresh token rotation provides continuous access

#### 3. Refresh Tokens

**Implementation:**
- Opaque tokens (format: `<userId>.<randomHex>`)
- Stored as bcrypt hash in database
- httpOnly cookie (prevents XSS access)
- 7-day expiry
- Rotation on each refresh

**Security Features:**
- **httpOnly:** JavaScript cannot access (XSS protection)
- **secure:** HTTPS-only in production
- **sameSite:** `strict` (production) / `lax` (development) - CSRF protection
- **Path scoped:** `/auth` only
- **Token rotation:** New token on each refresh (prevents replay attacks)

**Why Opaque Tokens:**
- Not self-contained (unlike JWT)
- Requires database lookup (allows revocation)
- Smaller attack surface (no payload to decode)

#### 4. Authentication Middleware

**Role-Based Access Control (RBAC):**
- `VIEWER`: Default role (no special permissions)
- `EDITOR`: Can toggle screen `isActive` (PUT `/screens/:id`)
- `ADMIN`: All permissions (EDITOR + future admin-only features)

**Implementation:**
- `authenticate`: Verifies JWT, populates `req.user`
- `requireRole('EDITOR')`: Checks user has EDITOR or ADMIN role

#### 5. HTTP Security Headers

**Helmet.js:**
- Sets security headers (X-Content-Type-Options, X-Frame-Options, etc.)
- Prevents common web vulnerabilities

**Additional:**
- `x-powered-by` disabled (obscures Express version)

#### 6. Rate Limiting

**Implementation:** `express-rate-limit`
- 120 requests per minute per IP
- Prevents brute force and DoS attacks

#### 7. CORS

**Configuration:**
- `credentials: true` (required for httpOnly cookies)
- `origin: true` (allows all origins in development)

**Production Recommendation:**
- Set specific allowed origins

#### 8. Input Sanitization

**MongoDB:**
- Mongoose schema validation (trim, lowercase)
- `strictQuery: true` (prevents injection via query params)

**Express:**
- JSON body limit: 1MB
- Prevents large payload attacks

---

## Decisions Log

### What Was Implemented

✅ **Access + Refresh Token System**
- Short-lived access tokens (15m)
- Long-lived refresh tokens (7d) in httpOnly cookies
- Token rotation on refresh

✅ **Single Refresh Token per User**
- Simple model: one active refresh token
- Revocation via database update

✅ **Role-Based Access Control**
- Three roles: VIEWER, EDITOR, ADMIN
- Middleware-based enforcement

✅ **Zod Validation**
- Runtime validation with TypeScript integration
- Clear error messages

✅ **MongoDB Indexes**
- Email (unique)
- Screen name (search optimization)
- Playlist name (search optimization)

✅ **Case-Insensitive Search**
- MongoDB collation (locale: 'en', strength: 2)
- Works with regex search

✅ **Automatic Seeding**
- Runs on server startup
- Idempotent (skips if data exists)

---

### What Was Skipped / Trade-offs

#### 1. Multiple Refresh Tokens per User

**Decision:** Store single refresh token hash per user

**Why:**
- Simpler implementation
- Sufficient for single-device/session use case
- Easier revocation (one field to clear)

**Trade-off:**
- Cannot have multiple devices logged in simultaneously
- If needed later, can migrate to `RefreshToken` collection

---

#### 2. Refresh Token Blacklist

**Decision:** No blacklist; rely on database hash comparison

**Why:**
- Simpler: one database lookup per refresh
- Rotation invalidates old tokens automatically

**Trade-off:**
- If token is compromised, must wait for expiry or revoke all
- Could add blacklist for immediate revocation if needed

---

#### 3. Email Verification / Password Reset

**Decision:** Skipped (not in requirements)

**Why:**
- Out of scope for MVP
- Can be added later with email service integration

---

#### 4. Pagination Metadata

**Decision:** Return `{ items, total, page, limit }`

**Skipped:**
- `totalPages` calculation
- `hasNext` / `hasPrev` flags

**Why:**
- Client can calculate these easily
- Reduces response payload

---

#### 5. Soft Delete

**Decision:** Hard delete (MongoDB `.findByIdAndDelete()` not used, but no soft delete)

**Why:**
- Simpler queries
- No need for `deletedAt` field

**Trade-off:**
- Cannot recover deleted items
- Can add soft delete later if audit trail needed

---

#### 6. API Versioning

**Decision:** No versioning (`/api/v1/` prefix)

**Why:**
- MVP scope
- Can add versioning later if breaking changes needed

---

#### 7. Request ID / Logging

**Decision:** Basic console.error logging

**Skipped:**
- Structured logging (Winston, Pino)
- Request ID tracking
- Performance monitoring

**Why:**
- MVP scope
- Can add logging middleware later

---

#### 8. Unit Tests

**Decision:** Skipped (Postman collection provided instead)

**Why:**
- Faster iteration for MVP
- Postman tests cover integration scenarios

**Trade-off:**
- No automated CI/CD tests
- Can add Jest/Mocha tests later

---

#### 9. Database Transactions

**Decision:** No explicit transactions

**Why:**
- Single-document operations (no multi-doc consistency needed)
- Simpler code

**Trade-off:**
- If future features require multi-document updates, will need transactions

---

#### 10. Input Length Limits

**Decision:** MongoDB schema limits (no explicit max length)

**Why:**
- MongoDB default limits are sufficient
- Can add validation later if needed

**Trade-off:**
- Very long names could cause issues (unlikely in practice)

---

## Seed Script

### Automatic Execution

The seed script runs automatically on server startup via `index.ts`:

```typescript
await seedAll(); // Runs seedAdmin(), seedScreens(), seedPlaylists()
```

### Manual Execution

To run seed script manually (without starting server):

**Option 1: Create a seed script**

Add to `package.json`:
```json
{
  "scripts": {
    "seed": "ts-node -r dotenv/config seed/seedAdmin.ts"
  }
}
```

Then run:
```bash
npm run seed
```

**Option 2: Direct execution**

```bash
# Set environment variables
export MONGODB_URI="mongodb://localhost:27017/scpl"
export SEED_ADMIN_EMAIL="admin@example.com"
export SEED_ADMIN_PASSWORD="Admin@12345"

# Run with ts-node
npx ts-node -r dotenv/config seed/seedAdmin.ts
```

### Seed Functions

**`seedAdmin()`**
- Creates one admin user (if not exists)
- Email: `process.env.SEED_ADMIN_EMAIL` or `admin@example.com`
- Password: `process.env.SEED_ADMIN_PASSWORD` or `Admin@12345`
- Roles: `['ADMIN', 'EDITOR']`

**`seedScreens()`**
- Creates 3 sample screens (if collection is empty)
- Skips if any screens exist

**`seedPlaylists()`**
- Creates 2 sample playlists (if collection is empty)
- Skips if any playlists exist

**`seedAll()`**
- Runs all seed functions sequentially
- Idempotent: safe to run multiple times

### Idempotency

All seed functions are idempotent:
- **Admin:** Checks if user exists before creating
- **Screens:** Only runs if collection is empty
- **Playlists:** Only runs if collection is empty

This allows safe re-runs without duplicates.

---

## Test Plan

### Coverage

#### ✅ Covered (Postman Collection)

**Authentication:**
- ✅ Login with valid credentials
- ✅ Login returns accessToken
- ✅ Login sets refreshToken cookie
- ✅ Refresh token rotation
- ✅ Logout clears tokens
- ✅ Revoke all tokens

**Screens:**
- ✅ List screens (pagination)
- ✅ List screens with search
- ✅ Toggle screen isActive (requires auth + EDITOR role)

**Playlists:**
- ✅ List playlists (pagination)
- ✅ List playlists with search
- ✅ Create playlist (valid URLs)
- ✅ Create playlist (empty itemUrls)

**Error Handling:**
- ✅ Invalid login credentials
- ✅ Missing refresh token
- ✅ Invalid access token
- ✅ Insufficient permissions (403)

---

#### ❌ Not Covered (Manual Testing Recommended)

**Edge Cases:**
- ❌ Invalid MongoDB ObjectId format (404 handling)
- ❌ Very long search strings (performance)
- ❌ Concurrent refresh token requests (race conditions)
- ❌ Expired refresh token handling (wait 7+ days or manipulate DB)
- ❌ Malformed JWT tokens
- ❌ Invalid URL formats in playlist items
- ❌ More than 10 URLs in playlist (validation)
- ❌ Empty playlist name
- ❌ Very large pagination (page 1000+, limit 100)

**Security:**
- ❌ SQL injection attempts (MongoDB injection)
- ❌ XSS attempts in input fields
- ❌ CSRF attacks (sameSite cookie behavior)
- ❌ Brute force protection (rate limiting)
- ❌ Token expiration timing (access token expiry)

**Performance:**
- ❌ Large dataset pagination performance
- ❌ Database connection pool limits
- ❌ Memory usage under load

**Integration:**
- ❌ MongoDB connection failures
- ❌ Environment variable validation
- ❌ Server startup without MongoDB

---

### Postman Test Execution

**Import Collection:**
1. Import `docs/postman/scpl-backend.postman_collection.json`
2. Import `docs/postman/scpl-local.postman_environment.json`
3. Select "SCPL Local" environment

**Run Tests:**
1. Start server: `npm run dev`
2. Run collection: "Run" → "SCPL Backend"
3. Check test results in Postman

**Test Order:**
1. `Auth > Login` (sets accessToken)
2. `Screens > List Screens` (sets screenId)
3. `Screens > Toggle First Screen isActive`
4. `Playlists > List Playlists`
5. `Playlists > Create Playlist`
6. `Auth > Refresh` (optional)
7. `Auth > Logout` or `Auth > Revoke All Tokens`

---

### Future Test Improvements

**Recommended:**
1. **Unit Tests (Jest/Mocha):**
   - Validation schemas
   - Token generation/verification
   - Middleware functions

2. **Integration Tests (Supertest):**
   - Full request/response cycle
   - Database cleanup between tests
   - Test concurrent requests

3. **E2E Tests:**
   - Full user workflows
   - Multi-device refresh token scenarios

4. **Load Tests (Artillery/k6):**
   - Concurrent user scenarios
   - Rate limiting verification
   - Database query performance

---

## License

ISC

