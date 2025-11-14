# Architecture Diagrams & Code Examples

## Architecture Overview

```
┌─────────────────────────────────────────────────────────────────┐
│                    GitHub Organization                         │
│         (Listens for repository.created webhooks)              │
└────────────────────────────────┬────────────────────────────────┘
                                 │
                                 │ webhook POST
                                 ▼
┌─────────────────────────────────────────────────────────────────┐
│                   Express.js Application                        │
│                    (TypeScript/Node.js)                         │
│                                                                 │
│  POST /webhook/github                                           │
│    ├─ Verify HMAC signature                                     │
│    ├─ Validate event type & action                              │
│    └─ Return 202 Accepted immediately                           │
│                                                                 │
│  GET /health                                                    │
│    └─ Check GitHub connection & rate limits                     │
│                                                                 │
│  GET /metrics                                                   │
│    └─ Prometheus metrics (processed, success, failed)           │
└──────────────┬─────────────────────────┬──────────────────────┘
               │                         │
               │ Async Processing        │
               ▼                         │
    ┌────────────────────────────┐      │
    │ GitHubWebhookHandler       │      │
    │  - processRepositoryCreated│      │
    │  - processBotInvitations   │      │
    │  - metrics tracking        │      │
    └────────────────────────────┘      │
               │                         │
               ▼                         │
    ┌────────────────────────────┐      │
    │ GitHubAPIService           │      │
    │  - checkCollaborator       │      │
    │  - deleteInvitation        │      │
    │  - sendInvitation          │      │
    │  - Octokit wrapper         │      │
    │  - Retry logic (p-retry)   │      │
    │  - Rate limit handling     │      │
    └────────────────────────────┘      │
               │                         │
               ▼                         │
    ┌────────────────────────────┐      │
    │ Octokit REST API Client    │      │
    │ (GitHub REST API v3)       │      │
    └────────────────────────────┘      │
               │                         │
               ▼                         │
    ┌────────────────────────────┐      │
    │ GitHub API                 │      │
    │  - List invitations        │      │
    │  - Delete invitations      │      │
    │  - Add collaborators       │      │
    │  - Get rate limit info     │      │
    └────────────────────────────┘      │
                                        │
                                 (Config/Logging/
                                  Security/Utils)
```

## Request Processing Flow

```
GitHub Webhook
    │
    ├─ Extract headers:
    │  ├─ x-hub-signature-256
    │  ├─ x-github-event
    │  └─ x-github-delivery
    │
    ├─ Validate signature ──────→ HMAC-SHA256 verification
    │                             (timing-safe comparison)
    │
    ├─ Check event type ────────→ Must be 'repository'
    │
    ├─ Check action ────────────→ Must be 'created'
    │
    ├─ Return 202 Accepted ────→ Client gets immediate response
    │
    └─ Background processing:
       │
       ├─ List pending invitations
       │
       ├─ Filter for github-classroom[bot] invitations
       │
       ├─ For each bot invitation:
       │  ├─ Check if invitee already has access
       │  │  └─ If yes: skip to next invitation
       │  │
       │  ├─ Delete bot invitation
       │  │  ├─ Use Octokit API
       │  │  ├─ Retry on rate limit
       │  │  └─ Log result
       │  │
       │  ├─ Send new invitation from authenticated account
       │  │  ├─ Use Octokit API
       │  │  ├─ Set permission to 'push' (write)
       │  │  ├─ Retry on rate limit
       │  │  └─ Log result
       │  │
       │  └─ Update metrics (success/failure)
       │
       └─ Complete
```

## Class Hierarchy & Dependencies

```
Express Application
    │
    ├─ GitHubWebhookHandler
    │  └─ contains ─→ GitHubAPIService
    │
    ├─ GitHubAPIService
    │  └─ wraps ─→ Octokit
    │
    ├─ RepositoryParser (static utility)
    │
    ├─ Logger (Pino)
    │
    └─ Config (singleton)
       └─ validated ─→ Environment variables
```

## Data Flow: Service Layer Pattern

```
Request Handler
    │
    ├─ Call: githubService.checkCollaborator(owner, repo, username)
    │  └─ Returns: Promise<CollaboratorCheckResult>
    │     {
    │       exists: boolean,
    │       permission?: string,
    │       needsUpdate: boolean
    │     }
    │
    ├─ Call: githubService.deleteRepositoryInvitation(owner, repo, invId)
    │  └─ Returns: Promise<OperationResult>
    │     {
    │       success: boolean,
    │       message: string,
    │       details?: {...},
    │       error?: Error
    │     }
    │
    └─ Call: githubService.sendRepositoryInvitation(owner, repo, user, perm)
       └─ Returns: Promise<OperationResult>
```

## Testing Architecture

```
jest.config.js
    ├─ ts-jest preset (TypeScript support)
    ├─ Node test environment
    ├─ Coverage threshold: 85%
    └─ Setup file: tests/setup.ts
         │
         ├─ Mock environment variables
         ├─ Configure jest timeout (10s)
         ├─ Clear mocks before each test
         └─ Restore mocks after all tests

tests/unit/
    │
    ├─ crypto.test.ts
    │  ├─ verifyWebhookSignature tests
    │  └─ generateWebhookSignature tests
    │
    └─ repository-parser.test.ts
       ├─ parse() tests (individual, team, non-classroom)
       └─ extractStudentsFromTeam() tests
```

---

## Key Code Examples

### 1. Service Layer Pattern (GitHubAPIService)

```typescript
export class GitHubAPIService {
  private octokit: Octokit;

  constructor(token?: string) {
    this.octokit = new Octokit({
      auth: token ?? config.github.token,
      userAgent: 'github-classroom-access-fixer/1.0.0',
      throttle: {
        onRateLimit: (retryAfter, options) => {
          logger.warn({ retryAfter }, 'Rate limit hit, retrying');
          return true;  // Octokit will retry
        },
      },
    });
  }

  public async checkCollaborator(
    owner: string,
    repo: string,
    username: string,
  ): Promise<CollaboratorCheckResult> {
    try {
      const response = await pRetry(
        async () => {
          try {
            return await this.octokit.repos.checkCollaborator({
              owner,
              repo,
              username,
            });
          } catch (error: any) {
            if (error.status === 404) {
              return null;  // User doesn't exist as collaborator
            }
            throw error;
          }
        },
        {
          retries: config.rateLimiting.maxRetries,
          minTimeout: config.rateLimiting.retryDelay,
          onFailedAttempt: (error) => {
            logger.warn({ attemptNumber: error.attemptNumber }, 'Failed attempt');
          },
        },
      );

      if (response === null) {
        return { exists: false, needsUpdate: true };
      }

      const permissionResponse = await this.octokit
        .repos.getCollaboratorPermissionLevel({ owner, repo, username });

      return {
        exists: true,
        permission: permissionResponse.data.permission,
        needsUpdate: permissionResponse.data.permission !== config.features.defaultPermission,
      };
    } catch (error) {
      logger.error({ error }, 'Error checking collaborator');
      throw error;
    }
  }
}
```

### 2. Webhook Handler Pattern

```typescript
export class GitHubWebhookHandler {
  private githubService: GitHubAPIService;
  private metrics = { processed: 0, success: 0, failed: 0 };

  public async handleWebhook(req: Request, res: Response): Promise<void> {
    const headers = req.headers as unknown as WebhookHeaders;
    const event = headers['x-github-event'];

    // Verify signature
    if (!this.verifySignature(req)) {
      logger.error('Invalid webhook signature');
      res.status(401).json({ error: 'Invalid signature' });
      return;
    }

    // Validate event type
    if (event !== 'repository') {
      res.status(200).json({ message: 'Event ignored' });
      return;
    }

    // Return immediately with 202 Accepted
    res.status(202).json({ message: 'Processing webhook' });

    // Process asynchronously
    this.processRepositoryCreated(req.body as RepositoryCreatedPayload).catch((error) => {
      logger.error({ error }, 'Failed to process webhook');
    });
  }

  private async processRepositoryCreated(payload: RepositoryCreatedPayload): Promise<void> {
    this.metrics.processed++;
    const { repository, organization } = payload;
    const repoName = repository.name;
    const orgName = organization?.login ?? repository.owner.login;

    try {
      const invitations = await this.githubService.listRepositoryInvitations(
        orgName,
        repoName,
      );

      const botInvitations = invitations.filter(
        (inv) => inv.inviter?.login === 'github-classroom[bot]',
      );

      await this.processBotInvitations(orgName, repoName, botInvitations);
    } catch (error) {
      logger.error({ error }, 'Error processing repository');
      this.metrics.failed++;
    }
  }
}
```

### 3. Configuration Pattern

```typescript
// types/index.ts
export interface Config {
  github: {
    token: string;
    org: string;
    webhookSecret: string;
  };
  features: {
    dryRun: boolean;
    autoAddCollaborator: boolean;
    defaultPermission: 'pull' | 'push' | 'admin' | 'maintain' | 'triage';
  };
  rateLimiting: {
    maxRetries: number;
    retryDelay: number;
  };
  // ... more config fields
}

// config/index.ts
const envSchema = Joi.object({
  GITHUB_TOKEN: Joi.string().required(),
  GITHUB_ORG: Joi.string().required(),
  WEBHOOK_SECRET: Joi.string().required(),
  DEFAULT_PERMISSION: Joi.string()
    .valid('pull', 'push', 'admin', 'maintain', 'triage')
    .default('push'),
  DRY_RUN: Joi.boolean().default(false),
  // ... more validations
}).unknown();

const { error, value: envVars } = envSchema.validate(process.env);

if (error) {
  throw new Error(`Config validation error: ${error.message}`);
}

export const config: Config = {
  github: {
    token: envVars.GITHUB_TOKEN,
    org: envVars.GITHUB_ORG,
    webhookSecret: envVars.WEBHOOK_SECRET,
  },
  features: {
    dryRun: envVars.DRY_RUN,
    autoAddCollaborator: envVars.AUTO_ADD_COLLABORATOR,
    defaultPermission: envVars.DEFAULT_PERMISSION,
  },
  // ... map more config
};
```

### 4. Error Handling Pattern

```typescript
export interface AppError extends Error {
  statusCode?: number;
  isOperational?: boolean;
}

export const errorHandler = (
  err: AppError,
  req: Request,
  res: Response,
  _next: NextFunction,
): void => {
  const statusCode = err.statusCode ?? 500;
  const message = err.message || 'Internal Server Error';

  logger.error(
    {
      error: err,
      statusCode,
      method: req.method,
      url: req.url,
    },
    'Request error',
  );

  res.status(statusCode).json({
    error: {
      message,
      statusCode,
      ...(process.env['NODE_ENV'] === 'development' && { stack: err.stack }),
    },
  });
};
```

### 5. Structured Logging Pattern

```typescript
// Create child loggers per component
const logger = createChildLogger('github-api');

// Info logs with context
logger.info(
  { owner, repo, username, permission },
  'Successfully added collaborator',
);

// Error logs with full error object
logger.error(
  { error, owner, repo, username },
  'Failed to add collaborator',
);

// Warning logs with context
logger.warn(
  { retryAfter, method: options.method },
  'Rate limit hit, retrying',
);

// Debug logs for detailed tracing
logger.debug(
  { owner, repo, username },
  'Checking collaborator status',
);
```

### 6. Test Pattern (AAA - Arrange, Act, Assert)

```typescript
describe('Crypto Utils', () => {
  const secret = 'test-secret-key';
  const payload = JSON.stringify({ test: 'data' });

  describe('verifyWebhookSignature', () => {
    it('should verify valid signature', () => {
      // Arrange
      const signature = generateWebhookSignature(payload, secret);

      // Act
      const result = verifyWebhookSignature(payload, signature, secret);

      // Assert
      expect(result).toBe(true);
    });

    it('should reject invalid signature', () => {
      // Arrange
      const invalidSignature = 'sha256=invalid';

      // Act
      const result = verifyWebhookSignature(payload, invalidSignature, secret);

      // Assert
      expect(result).toBe(false);
    });

    it('should reject signature with wrong secret', () => {
      // Arrange
      const signature = generateWebhookSignature(payload, 'wrong-secret');

      // Act
      const result = verifyWebhookSignature(payload, signature, secret);

      // Assert
      expect(result).toBe(false);
    });
  });
});
```

### 7. Repository Parser Pattern

```typescript
export class RepositoryParser {
  private static readonly CLASSROOM_PATTERNS = {
    INDIVIDUAL: [
      /^(.+-assignment-\d+)-(.+)$/,           // Pattern 1
      /^(.+)-(\d+)-(.+)$/,                    // Pattern 2
      /^(.+)-([a-zA-Z0-9](?:[a-zA-Z0-9-]*[a-zA-Z0-9])?)$/, // Pattern 3
    ],
    TEAM: [
      /^(.+?)-team-(.+)$/,
      /^group-(.+?)-(.+)$/,
      /^team-(.+?)-assignment-(.+)$/,
    ],
  };

  public static parse(repositoryName: string): ParsedRepoInfo {
    // Exclude known non-classroom repos
    if (this.isExcluded(repositoryName)) {
      return { isClassroomRepo: false };
    }

    // Try individual assignment pattern
    const individualResult = this.tryParseIndividual(repositoryName);
    if (individualResult.isClassroomRepo) {
      return individualResult;
    }

    // Try team assignment pattern
    const teamResult = this.tryParseTeam(repositoryName);
    if (teamResult.isClassroomRepo) {
      return teamResult;
    }

    return { isClassroomRepo: false };
  }

  private static isValidUsername(username: string): boolean {
    if (!username || username.length < 1 || username.length > 39) {
      return false;
    }
    return /^[a-zA-Z0-9]([a-zA-Z0-9-]*[a-zA-Z0-9])?$/.test(username);
  }

  private static isCommonWord(word: string): boolean {
    const commonWords = new Set([
      'main', 'master', 'dev', 'test', 'demo', 'template',
      // ... more words
    ]);
    return commonWords.has(word.toLowerCase());
  }
}
```

---

## Middleware Pipeline

```typescript
// Order matters! Middleware is executed sequentially.

// 1. Body parsing
app.use(express.json({ limit: '10mb' }));
app.use(express.urlencoded({ extended: true }));

// 2. Security headers (CORS, CSP, etc.)
app.use(corsHeaders);
app.use(securityHeaders);

// 3. Optional: IP whitelist
app.use(ipWhitelist);

// 4. Routes
app.get('/', handleRoot);
app.get('/health', handleHealth);
app.get('/metrics', handleMetrics);
app.post('/webhook/github', handleWebhook);

// 5. Error handling (must be last)
app.use(notFoundHandler);
app.use(errorHandler);
```

---

## Summary: Key Takeaways for CRUD Operations

When implementing CRUD-like task comment operations, follow these patterns:

1. **Service Layer:**
   - Wrap external API interactions in dedicated service class
   - Return consistent `OperationResult` objects
   - Implement retry logic for transient failures

2. **Error Handling:**
   - Use custom error types extending Error
   - Log errors with full context
   - Return user-friendly error messages

3. **Logging:**
   - Use structured logging (Pino) with child loggers
   - Include operation context in every log
   - Redact sensitive data

4. **Testing:**
   - Follow AAA pattern (Arrange, Act, Assert)
   - Test positive, negative, and edge cases
   - Mock external dependencies

5. **Configuration:**
   - Validate environment variables at startup
   - Use type-safe configuration objects
   - Support feature flags

6. **Type Safety:**
   - Define interfaces for all domain objects
   - Use strict TypeScript configuration
   - Avoid `any` types

7. **Async Patterns:**
   - Always await promises
   - Implement proper retry mechanisms
   - Handle rate limiting gracefully

