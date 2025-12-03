# CLAUDE.md - AI Assistant Guide for process-tracking

**Last Updated:** 2025-12-03
**Repository:** henriquecezanne-maker/process-tracking
**Status:** Initial Setup

---

## 🎯 Project Overview

**process-tracking** is a repository for building a system to track, monitor, and manage processes. This document serves as the primary reference for AI assistants working on this codebase.

### Project Goals
- Track process lifecycle and state management
- Monitor process health and performance
- Provide visibility into process execution
- Enable process orchestration and coordination

---

## 📁 Recommended Project Structure

Since this is a new repository, the following structure is recommended:

```
process-tracking/
├── src/                    # Source code
│   ├── core/              # Core business logic
│   ├── models/            # Data models and types
│   ├── services/          # Service layer
│   ├── api/               # API endpoints/controllers
│   ├── utils/             # Utility functions
│   └── config/            # Configuration management
├── tests/                 # Test files
│   ├── unit/             # Unit tests
│   ├── integration/      # Integration tests
│   └── e2e/              # End-to-end tests
├── docs/                  # Documentation
├── scripts/               # Build and utility scripts
├── .github/              # GitHub workflows and templates
├── package.json          # Node.js dependencies (if applicable)
├── tsconfig.json         # TypeScript configuration (if applicable)
├── .gitignore            # Git ignore rules
├── README.md             # User-facing documentation
└── CLAUDE.md             # This file - AI assistant guide
```

---

## 🔧 Technology Stack

### To Be Determined
The technology stack should be chosen based on project requirements. Common options:

**Backend:**
- Node.js + TypeScript/JavaScript
- Python (FastAPI, Flask, Django)
- Go
- Java/Kotlin (Spring Boot)

**Frontend (if needed):**
- React + TypeScript
- Vue.js
- Svelte

**Database:**
- PostgreSQL (relational)
- MongoDB (document)
- Redis (cache/real-time)

**Infrastructure:**
- Docker for containerization
- Kubernetes for orchestration
- CI/CD with GitHub Actions

---

## 🚀 Development Workflow

### Git Branch Strategy

**Main Branches:**
- `main` - Production-ready code
- `develop` - Integration branch for features

**Feature Branches:**
- Format: `claude/claude-md-{session-id}`
- Always work on designated feature branches
- Never push directly to `main` or `develop` without approval

### Commit Guidelines

**Format:**
```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types:**
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples:**
```bash
feat(tracking): add process state monitoring
fix(api): resolve race condition in process updates
docs(readme): add installation instructions
```

### Development Process

1. **Understand the Task**
   - Read requirements carefully
   - Identify affected components
   - Plan implementation approach

2. **Explore Codebase**
   - Use `Read` tool to examine existing files
   - Use `Grep` to search for relevant patterns
   - Use `Task` tool for complex exploration

3. **Implement Changes**
   - Follow existing code patterns
   - Write clear, maintainable code
   - Add appropriate error handling
   - Include necessary validation

4. **Test Thoroughly**
   - Write unit tests for new functionality
   - Run existing tests to ensure no regressions
   - Test edge cases and error scenarios

5. **Document Changes**
   - Update inline comments for complex logic
   - Update README if user-facing changes
   - Update this CLAUDE.md if architectural changes

6. **Commit and Push**
   - Use descriptive commit messages
   - Push to designated feature branch
   - Ensure CI/CD passes

---

## 📐 Code Conventions

### General Principles

1. **Simplicity Over Complexity**
   - Avoid over-engineering
   - Don't add features not explicitly requested
   - Keep solutions focused and minimal

2. **Security First**
   - Validate all external inputs
   - Sanitize data before use
   - Avoid common vulnerabilities (XSS, SQL injection, command injection)
   - Use parameterized queries
   - Implement proper authentication/authorization

3. **Error Handling**
   - Handle errors gracefully
   - Provide meaningful error messages
   - Log errors with sufficient context
   - Don't expose sensitive information in errors

4. **Code Quality**
   - Write self-documenting code
   - Use descriptive variable/function names
   - Keep functions small and focused
   - Follow DRY (Don't Repeat Yourself) principle
   - Comment only when logic isn't self-evident

### Language-Specific Conventions

#### TypeScript/JavaScript
```typescript
// Use modern ES6+ features
const processData = async (input: ProcessInput): Promise<ProcessResult> => {
  // Validate inputs
  if (!input?.id) {
    throw new Error('Process ID is required');
  }

  // Business logic
  const result = await processService.execute(input);
  return result;
};

// Use proper typing
interface ProcessInput {
  id: string;
  name: string;
  config?: ProcessConfig;
}

// Use const for immutable values
const MAX_RETRIES = 3;

// Use async/await over promises
// Use optional chaining and nullish coalescing
const value = config?.setting ?? defaultValue;
```

#### Python
```python
# Follow PEP 8 style guide
# Use type hints
def process_data(process_id: str, config: Optional[dict] = None) -> ProcessResult:
    """Process data with given configuration.

    Args:
        process_id: Unique identifier for the process
        config: Optional configuration dictionary

    Returns:
        ProcessResult object with execution details

    Raises:
        ValueError: If process_id is invalid
    """
    if not process_id:
        raise ValueError("Process ID is required")

    # Use context managers
    with ProcessManager() as manager:
        result = manager.execute(process_id, config)

    return result

# Use list comprehensions when appropriate
active_processes = [p for p in processes if p.is_active()]
```

---

## 🏗️ Architecture Patterns

### Recommended Patterns

1. **Separation of Concerns**
   - Keep business logic separate from API layer
   - Use service layer for complex operations
   - Models handle data structure only

2. **Dependency Injection**
   - Make dependencies explicit
   - Easier to test and mock
   - Improved modularity

3. **Repository Pattern**
   - Abstract data access layer
   - Easier to switch data sources
   - Centralized data operations

4. **Factory Pattern**
   - Use for creating complex objects
   - Encapsulate creation logic

### Example Structure

```typescript
// Model
interface Process {
  id: string;
  name: string;
  status: ProcessStatus;
  createdAt: Date;
  updatedAt: Date;
}

// Repository
interface ProcessRepository {
  findById(id: string): Promise<Process | null>;
  save(process: Process): Promise<Process>;
  findAll(filter?: ProcessFilter): Promise<Process[]>;
}

// Service
class ProcessService {
  constructor(private repository: ProcessRepository) {}

  async createProcess(input: CreateProcessInput): Promise<Process> {
    // Business logic here
  }
}

// Controller/API
class ProcessController {
  constructor(private service: ProcessService) {}

  async handleCreateRequest(req: Request): Promise<Response> {
    // Validate request
    // Call service
    // Format response
  }
}
```

---

## 🧪 Testing Guidelines

### Test Coverage Goals
- Unit tests: >80% coverage
- Integration tests for critical paths
- E2E tests for main user workflows

### Test Structure
```typescript
describe('ProcessService', () => {
  describe('createProcess', () => {
    it('should create a new process with valid input', async () => {
      // Arrange
      const input = { name: 'test-process' };
      const mockRepo = createMockRepository();
      const service = new ProcessService(mockRepo);

      // Act
      const result = await service.createProcess(input);

      // Assert
      expect(result.name).toBe('test-process');
      expect(mockRepo.save).toHaveBeenCalled();
    });

    it('should throw error when name is empty', async () => {
      // Arrange & Act & Assert
      await expect(service.createProcess({ name: '' }))
        .rejects
        .toThrow('Name is required');
    });
  });
});
```

### Testing Best Practices
- Test behavior, not implementation
- Use descriptive test names
- Follow AAA pattern (Arrange, Act, Assert)
- Mock external dependencies
- Test edge cases and error conditions
- Keep tests independent and isolated

---

## 🔍 AI Assistant Specific Guidelines

### When Modifying Code

1. **Always Read First**
   - Never modify files without reading them first
   - Understand existing patterns and conventions
   - Identify dependencies and impacts

2. **Use Appropriate Tools**
   - `Read` for reading files
   - `Edit` for modifying existing files
   - `Write` only for new files
   - `Grep` for searching content
   - `Glob` for finding files by pattern
   - `Task` tool for complex multi-step operations

3. **Plan Complex Changes**
   - Use `TodoWrite` to track multi-step tasks
   - Break down large tasks into smaller steps
   - Mark todos as in_progress before starting
   - Mark as completed immediately after finishing

4. **Parallel Execution**
   - Run independent operations in parallel
   - Use multiple tool calls in single response when possible
   - Only serialize when operations have dependencies

### When Exploring Codebase

1. **Use Task Tool for Exploration**
   - For broad questions like "how does X work?"
   - For understanding architecture and patterns
   - For finding multiple related files

2. **Direct Search for Specific Items**
   - Use `Grep` when you know what you're looking for
   - Use `Glob` when you know the file pattern
   - Use `Read` when you know the file path

### When Creating Features

1. **Follow Existing Patterns**
   - Match existing code style
   - Use same naming conventions
   - Follow established architecture

2. **Minimal Changes**
   - Only modify what's necessary
   - Don't refactor unrelated code
   - Don't add unrequested features
   - Avoid premature optimization

3. **Security Considerations**
   - Validate all inputs
   - Sanitize outputs
   - Use parameterized queries
   - Avoid command injection
   - Check for XSS vulnerabilities
   - Implement proper auth/authz

### Git Operations

1. **Branch Management**
   - Always work on designated feature branch
   - Branch format: `claude/claude-md-{session-id}`
   - Create branch if it doesn't exist

2. **Committing**
   - Only commit when explicitly requested
   - Use clear, descriptive commit messages
   - Follow commit message conventions
   - Never use `--amend` unless explicitly requested

3. **Pushing**
   - Use `git push -u origin <branch-name>`
   - Only push to branches starting with `claude/`
   - Retry on network errors (up to 4 times with exponential backoff)
   - Never force push to main/master

---

## 📚 Common Tasks Reference

### Adding a New Feature

```bash
# 1. Explore existing code
# Use Task tool or Read/Grep to understand current implementation

# 2. Plan implementation
# Use TodoWrite to track tasks

# 3. Create necessary files
# Follow project structure

# 4. Implement feature
# Follow code conventions

# 5. Add tests
# Ensure coverage

# 6. Commit and push
git add .
git commit -m "feat(scope): add new feature description"
git push -u origin <branch-name>
```

### Fixing a Bug

```bash
# 1. Reproduce the bug
# Understand the issue

# 2. Locate the problem
# Use Grep/Read to find relevant code

# 3. Fix the issue
# Minimal changes, focused on the bug

# 4. Add regression test
# Prevent future occurrences

# 5. Verify fix
# Run tests

# 6. Commit
git commit -m "fix(scope): resolve issue description"
```

### Refactoring Code

```bash
# 1. Ensure tests exist
# Have safety net before refactoring

# 2. Make incremental changes
# Small, testable changes

# 3. Run tests after each change
# Ensure nothing breaks

# 4. Commit frequently
git commit -m "refactor(scope): improve code description"
```

---

## 🚨 Common Pitfalls to Avoid

### ❌ Don't Do This

1. **Modifying files without reading them first**
2. **Creating new files when you should edit existing ones**
3. **Adding features that weren't requested**
4. **Over-engineering solutions**
5. **Committing without explicit request**
6. **Using bash for file operations (use Read/Edit/Write instead)**
7. **Pushing to wrong branches**
8. **Ignoring error handling**
9. **Exposing sensitive information**
10. **Breaking existing functionality**

### ✅ Do This Instead

1. **Always read files before modifying**
2. **Prefer editing over creating new files**
3. **Implement only what's requested**
4. **Keep solutions simple and focused**
5. **Wait for explicit commit request**
6. **Use specialized tools for file operations**
7. **Verify branch name before pushing**
8. **Add proper error handling**
9. **Sanitize and validate data**
10. **Run tests to verify no regressions**

---

## 🔄 Continuous Improvement

This CLAUDE.md file should be updated when:

- Project structure changes
- New patterns are established
- Technology stack decisions are made
- Best practices evolve
- Common issues are discovered
- New conventions are adopted

**Keep this document current and comprehensive to ensure AI assistants have the best guidance for working on this project.**

---

## 📞 Getting Help

When uncertain about:
- **Architecture decisions**: Consult with project lead
- **Technology choices**: Discuss trade-offs with team
- **Ambiguous requirements**: Ask user for clarification using appropriate tools
- **Breaking changes**: Get explicit approval before proceeding

**Remember: It's better to ask for clarification than to make incorrect assumptions.**

---

## 📝 Version History

- **2025-12-03**: Initial CLAUDE.md creation for empty repository
  - Established project structure recommendations
  - Defined code conventions and patterns
  - Created AI assistant guidelines
  - Documented development workflows
