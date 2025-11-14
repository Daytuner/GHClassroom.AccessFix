# GitHub Classroom Access Fixer - Codebase Overview

## 1. Project Structure

```
GHClassroom.AccessFix/
├── src/                          # Main source code (TypeScript)
│   ├── config/
│   │   └── index.ts             # Configuration management & validation
│   ├── middleware/
│   │   ├── error-handler.ts      # Express error handling middleware
│   │   └── security.ts           # CORS, security headers, IP whitelist
│   ├── services/
│   │   ├── github-api.ts         # GitHub API client (OctoKit wrapper)
│   │   └── repository-parser.ts  # Classroom repository name parsing
│   ├── types/
│   │   └── index.ts             # TypeScript interfaces & types
│   ├── utils/
│   │   ├── crypto.ts            # Webhook signature verification
│   │   └── logger.ts            # Pino-based logging
│   ├── webhooks/
│   │   └── github.ts            # GitHub webhook handler
│   └── index.ts                 # Express app entry point
├── tests/
│   ├── setup.ts                 # Jest setup & test environment config
│   └── unit/
│       ├── crypto.test.ts       # Webhook signature tests
│       └── repository-parser.test.ts  # Repository parsing tests
├── jest.config.js               # Jest configuration
├── tsconfig.json                # TypeScript configuration
├── package.json                 # Dependencies & scripts
├── .eslintrc.json              # ESLint configuration
├── .prettierrc.json            # Code formatting rules
└── README.md                   # Project documentation
```

**Key Characteristics:**
- **Backend**: Node.js/Express.js with TypeScript
- **Not Flask + React**: This is a TypeScript/Express webhook handler (not traditional Flask backend)
- **No Database**: Stateless service (metrics stored in memory)
- **No Frontend**: API-only service designed as a GitHub webhook handler
- **Architecture**: Service-oriented with clear separation of concerns

---

## 2. Existing API Architecture

### Endpoint Structure

The application provides a minimal but well-designed API:

```typescript
GET  /                      # Service info & available endpoints
GET  /health               # Health check with GitHub connection status
GET  /metrics              # Prometheus-format metrics
POST /webhook/github       # GitHub webhook receiver
```

### Endpoint Details

#### 1. **GET / - Service Info**
Returns service metadata and available endpoints.
```json
{
  "name": "GitHub Classroom Access Fixer",
  "version": "1.0.0",
  "status": "running",
  "endpoints": {
    "webhook": "/webhook/github",
    "health": "/health",
    "metrics": "/metrics"
  }
}
```

#### 2. **GET /health - Health Check**
```typescript
interface HealthCheckResponse {
  status: 'healthy' | 'unhealthy';
  timestamp: string;
  version: string;
  uptime: number;
  github: {
    connected: boolean;
    rateLimit?: {
      remaining: number;
      reset: Date;
    };
  };
  metrics?: {
    processed: number;
    success: number;
    failed: number;
  };
}
```

Status codes:
- `200` - Healthy
- `503` - Unhealthy (GitHub connection failed)

#### 3. **GET /metrics - Prometheus Metrics**
Returns metrics in Prometheus text format:
```
webhook_processed_total {count}
webhook_success_total {count}
webhook_failed_total {count}
process_uptime_seconds {seconds}
```

#### 4. **POST /webhook/github - GitHub Webhook Handler**
Receives GitHub organization webhook events.

**Request Headers Validated:**
- `x-hub-signature-256` - HMAC signature verification
- `x-github-event` - Event type (filters for 'repository')
- `x-github-delivery` - Delivery ID for idempotency
- `content-type` - Must be application/json

**Workflow:**
1. Verify webhook signature using HMAC-SHA256
2. Filter for 'repository' events with 'created' action
3. Detect and list pending GitHub Classroom bot invitations
4. Delete invalid bot invitations
5. Re-invite students with write ('push') permissions
6. Return `202 Accepted` immediately (async processing)

---

## 3. Service Architecture

### GitHubAPIService - Core GitHub Interactions

**Location:** `/src/services/github-api.ts`

**Pattern:** Service class wrapping Octokit with retry logic

```typescript
export class GitHubAPIService {
  constructor(token?: string)
  
  // Collaborator Management
  async checkCollaborator(owner, repo, username): Promise<CollaboratorCheckResult>
  async addCollaborator(owner, repo, username, permission?): Promise<OperationResult>
  async updateCollaboratorPermission(owner, repo, username, permission): Promise<OperationResult>
  
  // Invitation Management
  async listRepositoryInvitations(owner, repo): Promise<any[]>
  async deleteRepositoryInvitation(owner, repo, invitationId): Promise<OperationResult>
  async sendRepositoryInvitation(owner, repo, username, permission?): Promise<OperationResult>
  
  // Repository & User Info
  async getRepository(owner, repo): Promise<any>
  async checkUserExists(username): Promise<boolean>
  async getOrgMembers(org): Promise<string[]>
  
  // Monitoring
  async getRateLimit(): Promise<{remaining, reset}>
  async testConnection(): Promise<boolean>
}
```

**Key Features:**
- **Retry Logic:** Uses `p-retry` library with configurable retries
- **Rate Limiting:** Built-in Octokit throttle handlers
- **Error Handling:** Wraps operations in try-catch, returns `OperationResult`
- **Dry Run Support:** Simulates operations without making actual API calls
- **Permission Levels:** 'pull', 'push', 'admin', 'maintain', 'triage'

**Return Pattern:**
```typescript
interface OperationResult {
  success: boolean;
  message: string;
  details?: Record<string, unknown>;
  error?: Error;
}
```

### GitHubWebhookHandler - Event Processing

**Location:** `/src/webhooks/github.ts`

**Pattern:** Class-based webhook handler with metrics tracking

```typescript
export class GitHubWebhookHandler {
  async handleWebhook(req: Request, res: Response): Promise<void>
  private verifySignature(req): boolean
  private async processRepositoryCreated(payload): Promise<void>
  private async processBotInvitations(org, repo, botInvitations): Promise<void>
  public getMetrics(): MetricsObject
}
```

**Workflow:**
1. Verify webhook signature (timing-safe comparison)
2. Extract GitHub event type and action
3. Return 202 immediately (don't block)
4. Async process in background:
   - List all pending invitations
   - Filter for `github-classroom[bot]` invitations
   - Check if invitee already has access
   - Delete bot invitations
   - Send fresh invitations from authenticated user

### RepositoryParser - Repository Name Analysis

**Location:** `/src/services/repository-parser.ts`

**Pattern:** Static utility class with regex-based parsing

Parses GitHub Classroom repository naming conventions:

```typescript
parse(repositoryName): ParsedRepoInfo
extractStudentsFromTeam(teamName, orgMembers?): string[]
```

**Supported Patterns:**

Individual Assignments:
- `assignment-username` → {assignmentName, studentUsername}
- `assignment-number-username` → {assignmentName, studentUsername}
- `prefix-assignment-number-username` → {assignmentName, studentUsername}

Team Assignments:
- `project-team-teamname` → {assignmentName, teamName}
- `group-assignment-teamname` → {assignmentName, teamName}
- `team-assignment-teamname` → {assignmentName, teamName}

**Validation Rules:**
- Rejects common words as usernames (main, test, demo, etc.)
- Validates GitHub username format (1-39 chars, alphanumeric + hyphens)
- Excludes framework directories (.github, docs, test, config, etc.)

---

## 4. Database Models & Data Patterns

**Note:** This is a stateless webhook service with NO persistent database.

### In-Memory Data Structures

**Metrics Tracking** (ephemeral, reset on restart):
```typescript
private metrics = {
  processed: number;  // Total webhooks processed
  success: number;    // Successful operations
  failed: number;     // Failed operations
};
```

### Type Definitions (DDD-inspired)

**Location:** `/src/types/index.ts`

**Config Domain:**
```typescript
interface Config {
  github: { token, org, webhookSecret };
  server: { port, env };
  logging: { level, format };
  features: { dryRun, autoAddCollaborator, defaultPermission };
  rateLimiting: { maxRetries, retryDelay };
  monitoring: { enableMetrics, metricsPort };
  security: { allowedIPs?, corsOrigin };
}
```

**GitHub Event Domain:**
```typescript
interface RepositoryCreatedPayload {
  action: 'created';
  repository: {
    id, name, full_name, private, owner, html_url, description, created_at, default_branch
  };
  organization?: { login, id };
  sender: { login, id };
}
```

**Operation Domain:**
```typescript
interface OperationResult {
  success: boolean;
  message: string;
  details?: Record<string, unknown>;
  error?: Error;
}

interface CollaboratorCheckResult {
  exists: boolean;
  permission?: string;
  needsUpdate: boolean;
}
```

**Parser Domain:**
```typescript
interface ParsedRepoInfo {
  isClassroomRepo: boolean;
  assignmentName?: string;
  studentUsername?: string;
  teamName?: string;
  repoType?: 'individual' | 'team';
}
```

---

## 5. Testing Patterns

### Test Framework Setup

**Jest Configuration** (`jest.config.js`):
- Preset: `ts-jest` (TypeScript support)
- Environment: Node.js
- Coverage threshold: 85% (branches, functions, lines, statements)
- Test paths: `**/*.test.ts` and `**/*.spec.ts`
- Setup file: `tests/setup.ts`

**Setup** (`tests/setup.ts`):
```typescript
// Mock environment variables
process.env.NODE_ENV = 'test';
process.env.GITHUB_TOKEN = 'test-token';
process.env.GITHUB_ORG = 'test-org';
process.env.WEBHOOK_SECRET = 'test-secret';

// Jest configuration
jest.setTimeout(10000);
beforeEach(() => jest.clearAllMocks());
afterAll(() => jest.restoreAllMocks());
```

### Unit Test Patterns

**Test Structure** (`tests/unit/crypto.test.ts`):
```typescript
describe('Feature/Module', () => {
  describe('Function Name', () => {
    it('should handle positive case', () => {
      // Arrange
      const input = ...;
      
      // Act
      const result = function(input);
      
      // Assert
      expect(result).toEqual(expected);
    });

    it('should handle error case', () => {
      const result = function(invalidInput);
      expect(result).toBe(expectedError);
    });
  });
});
```

### Testing Best Practices Observed

1. **Isolated Tests:** Each test is independent, uses fresh mocks
2. **Clear Naming:** Test names describe the behavior being tested
3. **AAA Pattern:** Arrange → Act → Assert structure
4. **Edge Cases:** Tests cover valid, invalid, and edge inputs
5. **Security Testing:** Signature verification tests are comprehensive
6. **Pattern Testing:** Repository parser tests cover multiple naming patterns

### Test Examples

**Signature Verification** (`crypto.test.ts`):
```typescript
it('should verify valid signature')
it('should reject invalid signature')
it('should reject missing signature')
it('should reject signature with wrong secret')
it('should generate consistent signatures')
```

**Repository Parsing** (`repository-parser.test.ts`):
```typescript
it('should identify individual assignment repositories')
it('should identify team assignment repositories')
it('should reject non-classroom repositories')
it('should reject invalid usernames')
it('should reject common words as usernames')
it('should extract students from team names with "and"')
it('should match against org members if provided')
```

---

## 6. API Endpoint Conventions

### Request/Response Patterns

**Success Response:**
```json
{
  "message": "Descriptive success message",
  "details": {
    "owner": "org-name",
    "repo": "repo-name",
    "username": "student-username",
    "permission": "push"
  }
}
```

**Error Response:**
```json
{
  "error": {
    "message": "Error description",
    "statusCode": 400,
    "stack": "..." // Only in development
  }
}
```

**Status Codes Convention:**
- `200` - Success
- `202` - Accepted (async processing)
- `400` - Bad request / validation error
- `401` - Unauthorized / signature invalid
- `403` - Forbidden (IP blocked, etc.)
- `404` - Not found
- `500` - Internal server error
- `503` - Service unavailable

### Middleware Pattern

**Stack Order:**
```typescript
app.use(express.json());
app.use(corsHeaders);           // CORS headers
app.use(securityHeaders);       // Security headers
// Routes
app.use(notFoundHandler);       // 404 handler (last)
app.use(errorHandler);          // Error handler (last)
```

### Logging Convention

**Structured Logging** (Pino with child loggers):
```typescript
const logger = createChildLogger('component-name');

logger.info({ context: 'object' }, 'Human readable message');
logger.warn({ retryCount: 3 }, 'Warning message');
logger.error({ error: err }, 'Error message');
logger.debug({ details: 'data' }, 'Debug message');
```

**Redacted Fields:**
- `req.headers.authorization`
- `req.headers.x-hub-signature-256`
- `*.token`

### Configuration Convention

**Environment Variables:**
```bash
# Required
GITHUB_TOKEN=ghp_...
GITHUB_ORG=organization-name
WEBHOOK_SECRET=super-secret-key

# Optional (with defaults)
PORT=3000                              # default: 3000
NODE_ENV=development                   # default: development
LOG_LEVEL=info                         # default: info
LOG_FORMAT=pretty                      # default: pretty
DRY_RUN=false                          # default: false
AUTO_ADD_COLLABORATOR=true             # default: true
DEFAULT_PERMISSION=push                # default: push
RATE_LIMIT_MAX_RETRIES=3              # default: 3
RATE_LIMIT_RETRY_DELAY=1000           # default: 1000
ENABLE_METRICS=true                    # default: true
METRICS_PORT=9090                      # default: 9090
ALLOWED_IPS=                           # optional: CSV list
CORS_ORIGIN=*                          # default: *
```

**Validation:** Uses Joi schema validation at startup
- Fails fast if required env vars missing
- Warns in production if insecure defaults detected

---

## 7. Development Conventions

### Code Quality Rules

**TypeScript Strictness:**
- Strict mode enabled
- No implicit `any` allowed
- Explicit return types required
- No unused variables or parameters
- No floating promises (must await)
- No optional chaining without checks

**ESLint Rules (enforced):**
- `@typescript-eslint/explicit-function-return-type` - All functions must have return types
- `@typescript-eslint/no-explicit-any` - Forbidden
- `@typescript-eslint/no-floating-promises` - All promises must be awaited
- `@typescript-eslint/strict-boolean-expressions` - Proper boolean checks
- `prefer-const` - Use const instead of let when variable not reassigned
- `no-var` - Use let/const only

### Naming Conventions

**Files:**
- Services: `service-name.ts`
- Tests: `name.test.ts` or `name.spec.ts`
- Utilities: `util-name.ts`
- Handlers: `type-handler.ts`

**Classes:**
- Service classes: PascalCase with 'Service' suffix (e.g., `GitHubAPIService`)
- Handler classes: PascalCase with 'Handler' suffix (e.g., `GitHubWebhookHandler`)

**Functions/Methods:**
- camelCase for all functions
- Async methods should clearly indicate async operations
- Private methods prefixed with `private` keyword

**Variables/Constants:**
- camelCase for variables and parameters
- UPPER_CASE only for true constants
- Boolean variables prefixed with `is` or `has` (e.g., `isValid`, `hasAccess`)

### Command Reference

```bash
npm run dev           # Watch mode development (tsx watch)
npm run build         # Compile TypeScript to JavaScript
npm start            # Run compiled JavaScript
npm test             # Run all tests
npm run test:watch   # Watch mode for tests
npm run test:coverage # Generate coverage report
npm run lint         # Check code quality
npm run lint:fix     # Auto-fix linting issues
npm run format       # Auto-format code with Prettier
npm run typecheck    # Check TypeScript without emitting
```

---

## 8. Key Design Patterns

### Service Layer Pattern
- Encapsulates external API interactions (GitHub API)
- Provides consistent interfaces
- Handles errors and retries
- Enables easy mocking for tests

### Webhook Handler Pattern
- Validates and verifies authenticity
- Returns immediately (202 Accepted)
- Processes asynchronously in background
- Tracks metrics for monitoring

### Configuration as Code
- Environment variables validated at startup
- Schema validation using Joi
- Type-safe configuration object
- Feature flags for dry-run mode

### Error Handling
- Custom error types extending Error
- Consistent error response format
- Structured logging of errors
- Development vs. production error details

### Logging Pattern
- Pino-based structured logging
- Child loggers for components
- Sensitive data redaction
- Log level configuration

---

## 9. Summary of Key Architectural Decisions

| Aspect | Decision | Rationale |
|--------|----------|-----------|
| Language | TypeScript | Type safety, better IDE support |
| Framework | Express.js | Minimal, lightweight webhook handler |
| Async Pattern | Promise-based | Modern async/await pattern |
| Retry Strategy | p-retry library | Handles GitHub rate limiting |
| Logging | Pino | High-performance, structured logging |
| Signature Verification | Timing-safe comparison | Prevents timing attacks |
| Metrics | Prometheus format | Standard monitoring format |
| Testing | Jest with ts-jest | Standard TypeScript testing |
| Configuration | Environment variables + Joi | 12-factor app compliant |
| State | Stateless + in-memory metrics | Horizontal scalability |

