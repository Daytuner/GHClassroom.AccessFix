# Task Comment CRUD API Implementation Guide

Based on the existing GitHub Classroom Access Fixer codebase patterns, this guide explains how to implement task comment CRUD operations.

## Quick Reference: How This Codebase Handles Operations

This project follows a **service-oriented architecture** with clear separation between:
- **HTTP handlers** (Express routes)
- **Business logic** (Service classes)
- **External API calls** (Octokit wrapper with retry logic)
- **Data validation** (Type interfaces + Joi schemas)
- **Error handling** (Consistent error responses)

## Pattern 1: Service Layer (Core Business Logic)

### Current Example: GitHubAPIService

```typescript
export class GitHubAPIService {
  // Always return consistent OperationResult
  async addCollaborator(...): Promise<OperationResult> {
    // 1. Validate inputs
    // 2. Check dry-run mode
    // 3. Call external API with retry logic
    // 4. Handle errors gracefully
    // 5. Return OperationResult
  }
}
```

### For Task Comments: TaskCommentService

```typescript
export class TaskCommentService {
  // CREATE
  async createComment(
    taskId: string,
    authorId: string,
    content: string,
  ): Promise<OperationResult<Comment>> {
    // Validation
    if (!content || content.trim().length === 0) {
      return {
        success: false,
        message: 'Comment content cannot be empty',
      };
    }

    try {
      // Database call with retry
      const comment = await pRetry(
        async () => {
          return await database.comments.create({
            taskId,
            authorId,
            content: content.trim(),
            createdAt: new Date(),
            updatedAt: new Date(),
          });
        },
        { retries: 3, minTimeout: 1000 },
      );

      logger.info(
        { taskId, commentId: comment.id, authorId },
        'Comment created successfully',
      );

      return {
        success: true,
        message: 'Comment created',
        details: { commentId: comment.id, comment },
      };
    } catch (error) {
      logger.error({ error, taskId, authorId }, 'Failed to create comment');
      return {
        success: false,
        message: `Failed to create comment: ${(error as Error).message}`,
        error: error as Error,
      };
    }
  }

  // READ
  async getComment(
    taskId: string,
    commentId: string,
  ): Promise<OperationResult<Comment>> {
    try {
      const comment = await database.comments.findOne({
        id: commentId,
        taskId,
      });

      if (!comment) {
        return {
          success: false,
          message: 'Comment not found',
          details: { taskId, commentId },
        };
      }

      return {
        success: true,
        message: 'Comment retrieved',
        details: { comment },
      };
    } catch (error) {
      logger.error({ error, commentId }, 'Failed to get comment');
      throw error;
    }
  }

  // UPDATE
  async updateComment(
    taskId: string,
    commentId: string,
    content: string,
    userId: string,
  ): Promise<OperationResult<Comment>> {
    // Authorization check
    const comment = await database.comments.findOne({ id: commentId, taskId });

    if (!comment) {
      return {
        success: false,
        message: 'Comment not found',
      };
    }

    if (comment.authorId !== userId) {
      return {
        success: false,
        message: 'Unauthorized: cannot edit other users comments',
      };
    }

    try {
      const updated = await pRetry(
        async () => {
          return await database.comments.update(commentId, {
            content: content.trim(),
            updatedAt: new Date(),
          });
        },
        { retries: 3, minTimeout: 1000 },
      );

      logger.info(
        { taskId, commentId, authorId: userId },
        'Comment updated successfully',
      );

      return {
        success: true,
        message: 'Comment updated',
        details: { comment: updated },
      };
    } catch (error) {
      logger.error({ error, commentId }, 'Failed to update comment');
      return {
        success: false,
        message: `Failed to update comment: ${(error as Error).message}`,
      };
    }
  }

  // DELETE
  async deleteComment(
    taskId: string,
    commentId: string,
    userId: string,
  ): Promise<OperationResult> {
    const comment = await database.comments.findOne({ id: commentId, taskId });

    if (!comment) {
      return {
        success: false,
        message: 'Comment not found',
      };
    }

    // Authorization
    if (comment.authorId !== userId && !await isAdmin(userId)) {
      return {
        success: false,
        message: 'Unauthorized to delete this comment',
      };
    }

    try {
      await database.comments.delete(commentId);

      logger.info(
        { taskId, commentId, deletedBy: userId },
        'Comment deleted successfully',
      );

      return {
        success: true,
        message: 'Comment deleted',
      };
    } catch (error) {
      logger.error({ error, commentId }, 'Failed to delete comment');
      return {
        success: false,
        message: `Failed to delete comment: ${(error as Error).message}`,
      };
    }
  }

  // LIST (bonus)
  async listComments(taskId: string, limit = 50, offset = 0): Promise<Comment[]> {
    return database.comments.find(
      { taskId },
      { limit, offset, orderBy: 'createdAt DESC' },
    );
  }
}
```

## Pattern 2: Express Route Handlers

### Current Example: Webhook Handler Pattern

```typescript
app.post('/webhook/github', (req: Request, res: Response) => {
  webhookHandler.handleWebhook(req, res).catch((error) => {
    logger.error({ error }, 'Webhook handler error');
    res.status(500).json({ error: 'Internal server error' });
  });
});
```

### For Task Comments: RESTful Routes

```typescript
// CREATE - POST /api/tasks/:taskId/comments
app.post('/api/tasks/:taskId/comments', async (req: Request, res: Response) => {
  try {
    const { taskId } = req.params;
    const { content } = req.body;
    const userId = req.user?.id;

    // Validate required fields
    if (!taskId || !content || !userId) {
      res.status(400).json({
        error: { message: 'Missing required fields', statusCode: 400 },
      });
      return;
    }

    const result = await taskCommentService.createComment(taskId, userId, content);

    if (!result.success) {
      res.status(400).json({ error: { message: result.message, statusCode: 400 } });
      return;
    }

    res.status(201).json(result);
  } catch (error) {
    logger.error({ error }, 'Create comment failed');
    res.status(500).json({
      error: { message: 'Failed to create comment', statusCode: 500 },
    });
  }
});

// READ - GET /api/tasks/:taskId/comments/:commentId
app.get('/api/tasks/:taskId/comments/:commentId', async (req: Request, res: Response) => {
  try {
    const { taskId, commentId } = req.params;

    const result = await taskCommentService.getComment(taskId, commentId);

    if (!result.success) {
      res.status(404).json({ error: { message: result.message, statusCode: 404 } });
      return;
    }

    res.json(result);
  } catch (error) {
    logger.error({ error }, 'Get comment failed');
    res.status(500).json({
      error: { message: 'Failed to retrieve comment', statusCode: 500 },
    });
  }
});

// UPDATE - PUT /api/tasks/:taskId/comments/:commentId
app.put('/api/tasks/:taskId/comments/:commentId', async (req: Request, res: Response) => {
  try {
    const { taskId, commentId } = req.params;
    const { content } = req.body;
    const userId = req.user?.id;

    if (!userId) {
      res.status(401).json({
        error: { message: 'Authentication required', statusCode: 401 },
      });
      return;
    }

    const result = await taskCommentService.updateComment(
      taskId,
      commentId,
      content,
      userId,
    );

    if (!result.success) {
      const statusCode = result.message.includes('Unauthorized') ? 403 : 400;
      res.status(statusCode).json({ error: { message: result.message, statusCode } });
      return;
    }

    res.json(result);
  } catch (error) {
    logger.error({ error }, 'Update comment failed');
    res.status(500).json({
      error: { message: 'Failed to update comment', statusCode: 500 },
    });
  }
});

// DELETE - DELETE /api/tasks/:taskId/comments/:commentId
app.delete('/api/tasks/:taskId/comments/:commentId', async (req: Request, res: Response) => {
  try {
    const { taskId, commentId } = req.params;
    const userId = req.user?.id;

    if (!userId) {
      res.status(401).json({
        error: { message: 'Authentication required', statusCode: 401 },
      });
      return;
    }

    const result = await taskCommentService.deleteComment(taskId, commentId, userId);

    if (!result.success) {
      const statusCode = result.message.includes('Unauthorized') ? 403 : 404;
      res.status(statusCode).json({ error: { message: result.message, statusCode } });
      return;
    }

    res.json(result);
  } catch (error) {
    logger.error({ error }, 'Delete comment failed');
    res.status(500).json({
      error: { message: 'Failed to delete comment', statusCode: 500 },
    });
  }
});

// LIST - GET /api/tasks/:taskId/comments
app.get('/api/tasks/:taskId/comments', async (req: Request, res: Response) => {
  try {
    const { taskId } = req.params;
    const { limit = '50', offset = '0' } = req.query;

    const comments = await taskCommentService.listComments(
      taskId,
      parseInt(limit as string, 10),
      parseInt(offset as string, 10),
    );

    res.json({
      success: true,
      data: comments,
      count: comments.length,
    });
  } catch (error) {
    logger.error({ error }, 'List comments failed');
    res.status(500).json({
      error: { message: 'Failed to list comments', statusCode: 500 },
    });
  }
});
```

## Pattern 3: Type Definitions

### Current Example: Config & Event Types

```typescript
// From src/types/index.ts
export interface OperationResult<T = any> {
  success: boolean;
  message: string;
  details?: Record<string, unknown>;
  error?: Error;
}
```

### For Task Comments: Domain Types

```typescript
// src/types/task-comments.ts
export interface Comment {
  id: string;
  taskId: string;
  authorId: string;
  content: string;
  createdAt: Date;
  updatedAt: Date;
  deletedAt?: Date;
}

export interface CreateCommentRequest {
  content: string;
}

export interface UpdateCommentRequest {
  content: string;
}

export interface CommentListResponse {
  success: true;
  data: Comment[];
  count: number;
}

export interface CommentOperationResponse {
  success: boolean;
  message: string;
  details?: {
    commentId?: string;
    comment?: Comment;
  };
}
```

## Pattern 4: Testing

### Test Structure Example

```typescript
// tests/unit/task-comment.test.ts
describe('TaskCommentService', () => {
  let taskCommentService: TaskCommentService;
  let mockDatabase: jest.Mocked<Database>;

  beforeEach(() => {
    mockDatabase = {
      comments: {
        create: jest.fn(),
        findOne: jest.fn(),
        update: jest.fn(),
        delete: jest.fn(),
        find: jest.fn(),
      },
    } as any;

    taskCommentService = new TaskCommentService(mockDatabase);
  });

  describe('createComment', () => {
    it('should create a comment successfully', async () => {
      // Arrange
      const taskId = 'task-123';
      const authorId = 'user-456';
      const content = 'This is a comment';
      const expectedComment = {
        id: 'comment-789',
        taskId,
        authorId,
        content,
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      mockDatabase.comments.create.mockResolvedValue(expectedComment);

      // Act
      const result = await taskCommentService.createComment(taskId, authorId, content);

      // Assert
      expect(result.success).toBe(true);
      expect(result.details.comment).toEqual(expectedComment);
      expect(mockDatabase.comments.create).toHaveBeenCalledWith({
        taskId,
        authorId,
        content,
        createdAt: expect.any(Date),
        updatedAt: expect.any(Date),
      });
    });

    it('should reject empty content', async () => {
      // Arrange
      const taskId = 'task-123';
      const authorId = 'user-456';

      // Act
      const result = await taskCommentService.createComment(taskId, authorId, '');

      // Assert
      expect(result.success).toBe(false);
      expect(result.message).toContain('cannot be empty');
      expect(mockDatabase.comments.create).not.toHaveBeenCalled();
    });

    it('should handle database errors gracefully', async () => {
      // Arrange
      mockDatabase.comments.create.mockRejectedValue(
        new Error('Database connection failed'),
      );

      // Act
      const result = await taskCommentService.createComment(
        'task-123',
        'user-456',
        'comment',
      );

      // Assert
      expect(result.success).toBe(false);
      expect(result.message).toContain('Failed to create comment');
      expect(result.error).toBeDefined();
    });
  });

  describe('updateComment', () => {
    it('should prevent users from editing others comments', async () => {
      // Arrange
      const existingComment = {
        id: 'comment-789',
        taskId: 'task-123',
        authorId: 'user-actual',
        content: 'Original content',
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      mockDatabase.comments.findOne.mockResolvedValue(existingComment);

      // Act
      const result = await taskCommentService.updateComment(
        'task-123',
        'comment-789',
        'New content',
        'user-different',
      );

      // Assert
      expect(result.success).toBe(false);
      expect(result.message).toContain('Unauthorized');
      expect(mockDatabase.comments.update).not.toHaveBeenCalled();
    });
  });

  describe('deleteComment', () => {
    it('should delete a comment', async () => {
      // Arrange
      const comment = {
        id: 'comment-789',
        taskId: 'task-123',
        authorId: 'user-456',
        content: 'To delete',
        createdAt: new Date(),
        updatedAt: new Date(),
      };

      mockDatabase.comments.findOne.mockResolvedValue(comment);
      mockDatabase.comments.delete.mockResolvedValue(undefined);

      // Act
      const result = await taskCommentService.deleteComment(
        'task-123',
        'comment-789',
        'user-456',
      );

      // Assert
      expect(result.success).toBe(true);
      expect(mockDatabase.comments.delete).toHaveBeenCalledWith('comment-789');
    });
  });
});
```

## Pattern 5: Configuration Integration

### Add to Environment Variables

```bash
# .env
COMMENTS_DB_CONNECTION=mongodb://localhost:27017
COMMENTS_MAX_LENGTH=5000
COMMENTS_RETENTION_DAYS=90
COMMENTS_ENABLE_NOTIFICATIONS=true
```

### Add to Config Schema

```typescript
// src/config/index.ts
const envSchema = Joi.object({
  // ... existing schemas ...
  COMMENTS_DB_CONNECTION: Joi.string().required(),
  COMMENTS_MAX_LENGTH: Joi.number().default(5000),
  COMMENTS_RETENTION_DAYS: Joi.number().default(90),
  COMMENTS_ENABLE_NOTIFICATIONS: Joi.boolean().default(true),
}).unknown();

export const config: Config = {
  // ... existing config ...
  comments: {
    dbConnection: envVars.COMMENTS_DB_CONNECTION,
    maxLength: envVars.COMMENTS_MAX_LENGTH,
    retentionDays: envVars.COMMENTS_RETENTION_DAYS,
    enableNotifications: envVars.COMMENTS_ENABLE_NOTIFICATIONS,
  },
};
```

## Key Principles From This Codebase

1. **Always return consistent result objects** - `OperationResult<T>`
2. **Implement retry logic** for transient failures - use `p-retry`
3. **Log with structured context** - use `logger.info/error/warn/debug`
4. **Type everything** - strict TypeScript configuration enforces this
5. **Validate early** - check inputs before processing
6. **Handle errors gracefully** - never let unhandled rejections escape
7. **Support dry-run mode** for sensitive operations
8. **Write tests with AAA pattern** - Arrange, Act, Assert
9. **Use feature flags** - control behavior through configuration
10. **Redact sensitive data** from logs

## Directory Structure for Task Comments

```
src/
├── services/
│   └── task-comment.ts         # NEW: Business logic
├── types/
│   └── task-comments.ts        # NEW: Type definitions
├── routes/                      # NEW: (optional)
│   └── task-comments.ts        # NEW: Express handlers
└── index.ts                    # Register routes

tests/
└── unit/
    └── task-comment.test.ts    # NEW: Unit tests
```

## Summary

This codebase provides excellent patterns for CRUD operations:
- Service layer wrapping database calls
- Retry logic for resilience
- Structured logging throughout
- Type-safe operations
- Comprehensive testing
- Clear error handling

Follow these patterns when implementing task comment APIs, and you'll maintain consistency with the existing codebase architecture.

