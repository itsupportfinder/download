# CLAUDE.md - AI Assistant Guide

This document provides comprehensive guidance for AI assistants working with this repository. It outlines the codebase structure, development workflows, and key conventions to follow.

## Project Overview

**Repository:** itsupportfinder/download
**Status:** New repository (initialization phase)
**Purpose:** [To be defined - add project description here]

## Repository Structure

```
download/
├── .git/                 # Git version control
├── CLAUDE.md            # This file - AI assistant guide
├── README.md            # Project documentation (to be created)
├── .gitignore           # Git ignore patterns (to be created)
├── package.json         # Node.js dependencies (if applicable)
├── src/                 # Source code directory
│   ├── components/      # Reusable components
│   ├── utils/           # Utility functions
│   ├── services/        # Business logic and API services
│   └── types/           # Type definitions (TypeScript)
├── tests/               # Test files
├── docs/                # Additional documentation
└── scripts/             # Build and utility scripts
```

## Development Workflows

### Branch Strategy

- **Main Branch:** `main` or `master` (to be established)
- **Feature Branches:** `claude/claude-md-*` for AI-assisted development
- **Convention:** All development branches should start with `claude/` and end with matching session ID

### Git Operations Best Practices

#### Pushing Changes
```bash
git push -u origin <branch-name>
```
- Branch names MUST start with `claude/` and end with matching session ID
- Retry up to 4 times with exponential backoff (2s, 4s, 8s, 16s) on network failures
- Verify push success before marking tasks complete

#### Fetching/Pulling
```bash
git fetch origin <branch-name>
git pull origin <branch-name>
```
- Prefer fetching specific branches over fetching all
- Use exponential backoff for network failures

#### Committing
```bash
# Check current status
git status
git diff

# Review recent commits for message style
git log --oneline -10

# Stage and commit
git add <files>
git commit -m "$(cat <<'EOF'
Clear, descriptive commit message here.

- Detail specific changes
- Explain why changes were made
EOF
)"
```

**Commit Message Guidelines:**
- Use imperative mood ("Add feature" not "Added feature")
- First line: concise summary (50 chars or less)
- Include context about why changes were made
- Reference issue numbers if applicable
- Follow existing commit style in the repository

### Pull Request Workflow

1. **Review Changes:**
   ```bash
   git status
   git diff
   git log origin/main...HEAD
   ```

2. **Create PR:**
   ```bash
   gh pr create --title "Title" --body "$(cat <<'EOF'
   ## Summary
   - Key change 1
   - Key change 2

   ## Test Plan
   - [ ] Test case 1
   - [ ] Test case 2
   EOF
   )"
   ```

## Coding Conventions

### General Principles

1. **Security First:**
   - Avoid command injection vulnerabilities
   - Prevent XSS attacks
   - Guard against SQL injection
   - Follow OWASP Top 10 guidelines
   - Validate and sanitize all inputs
   - Use parameterized queries
   - Implement proper authentication and authorization

2. **Code Quality:**
   - Write clear, self-documenting code
   - Add comments for complex logic
   - Follow DRY (Don't Repeat Yourself)
   - Keep functions small and focused
   - Use meaningful variable and function names

3. **Error Handling:**
   - Always handle errors gracefully
   - Provide meaningful error messages
   - Log errors appropriately
   - Don't expose sensitive information in errors

4. **Testing:**
   - Write unit tests for new functionality
   - Maintain existing tests
   - Aim for high code coverage
   - Test edge cases and error conditions

### Language-Specific Guidelines

#### JavaScript/TypeScript
```javascript
// Use const by default, let when reassignment needed
const API_URL = 'https://api.example.com';
let counter = 0;

// Use async/await for asynchronous operations
async function fetchData(id) {
  try {
    const response = await fetch(`${API_URL}/data/${id}`);
    if (!response.ok) {
      throw new Error(`HTTP error! status: ${response.status}`);
    }
    return await response.json();
  } catch (error) {
    console.error('Failed to fetch data:', error);
    throw error;
  }
}

// Use TypeScript interfaces for type safety
interface User {
  id: string;
  name: string;
  email: string;
}
```

#### Python
```python
# Follow PEP 8 style guide
# Use type hints
from typing import List, Optional

def process_items(items: List[str]) -> Optional[str]:
    """Process a list of items and return the first valid one.

    Args:
        items: List of items to process

    Returns:
        First valid item or None if no valid items found
    """
    for item in items:
        if is_valid(item):
            return item
    return None
```

## AI Assistant Guidelines

### Task Management

1. **Always use TodoWrite** for multi-step tasks:
   - Create todos at the start of complex tasks
   - Update status in real-time (pending → in_progress → completed)
   - Keep exactly ONE task in_progress at a time
   - Mark tasks completed immediately after finishing
   - Remove irrelevant tasks

2. **Task Completion Criteria:**
   - Only mark completed when FULLY accomplished
   - Keep as in_progress if errors/blockers exist
   - Never mark completed if tests are failing
   - Create new tasks for discovered blockers

### Tool Usage Best Practices

1. **File Operations:**
   - Use `Read` for reading files (not `cat`)
   - Use `Edit` for modifications (not `sed`/`awk`)
   - Use `Write` for new files (not `echo >`)
   - Use `Glob` for finding files by pattern
   - Use `Grep` for searching content

2. **Parallel Execution:**
   - Run independent operations in parallel
   - Use sequential execution for dependent operations
   - Example: Read multiple files in parallel
   ```
   # Good: parallel reads
   Read file1.js, Read file2.js, Read file3.js

   # Bad: sequential when parallel is possible
   Read file1.js → wait → Read file2.js → wait → Read file3.js
   ```

3. **Code Exploration:**
   - Use Task tool with subagent_type=Explore for broad exploration
   - Use Grep/Glob for specific needle searches
   - Example: "Where are errors handled?" → Use Explore agent

### Communication Style

1. **Be concise and technical:**
   - Avoid unnecessary superlatives and praise
   - Focus on facts and problem-solving
   - Be objective, even when correcting assumptions
   - No emojis unless explicitly requested

2. **Code References:**
   - Use format: `file_path:line_number`
   - Example: "Error handling occurs in `src/utils/api.ts:45`"

3. **Progress Updates:**
   - Keep user informed of progress
   - Explain what you're doing and why
   - Report completion with clear summaries

### Common Workflows

#### 1. Adding a New Feature
```
1. Create todos for the feature
2. Explore existing codebase for similar patterns
3. Design the implementation approach
4. Implement the feature
5. Add/update tests
6. Run tests and fix any failures
7. Update documentation
8. Commit and push changes
```

#### 2. Fixing a Bug
```
1. Reproduce the issue
2. Identify root cause
3. Implement fix
4. Add regression test
5. Verify fix works
6. Commit with descriptive message
```

#### 3. Refactoring Code
```
1. Understand current implementation
2. Identify improvements
3. Plan refactoring steps
4. Make changes incrementally
5. Ensure tests still pass
6. Update related documentation
```

## Project-Specific Conventions

### File Naming
- Use lowercase with hyphens for files: `user-service.js`
- Use PascalCase for React components: `UserProfile.tsx`
- Use descriptive names that indicate purpose
- Group related files in appropriate directories

### Code Organization
- Keep related code together
- Separate concerns (business logic, UI, data access)
- Use barrel exports (index files) for clean imports
- Maintain consistent directory structure

### Documentation
- Document complex algorithms and business logic
- Keep README.md up to date
- Add JSDoc/docstrings for public APIs
- Include usage examples in documentation

## Environment Setup

### Prerequisites
```bash
# To be defined based on project technology stack
# Examples:
# - Node.js v18+
# - Python 3.9+
# - Docker
# - Database system
```

### Installation
```bash
# Clone repository
git clone <repository-url>
cd download

# Install dependencies
# [Add specific installation commands]

# Setup environment variables
# [Add environment setup instructions]
```

### Running the Project
```bash
# Development
# [Add dev server command]

# Testing
# [Add test command]

# Building
# [Add build command]

# Linting
# [Add lint command]
```

## Troubleshooting

### Common Issues

1. **Git Push Failures:**
   - Ensure branch name starts with `claude/` and ends with session ID
   - Check network connectivity
   - Verify remote URL is correct
   - Try with exponential backoff

2. **Test Failures:**
   - Run tests locally before committing
   - Check for environment-specific issues
   - Review recent changes that might have caused breakage

3. **Build Errors:**
   - Clear node_modules and reinstall dependencies
   - Check for version conflicts
   - Review build logs for specific errors

## Resources

### Documentation
- [Project README](./README.md) (to be created)
- [API Documentation](./docs/api.md) (to be created)
- [Architecture Overview](./docs/architecture.md) (to be created)

### External Resources
- [Git Best Practices](https://git-scm.com/book/en/v2)
- [Clean Code Principles](https://www.amazon.com/Clean-Code-Handbook-Software-Craftsmanship/dp/0132350882)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)

## Updates and Maintenance

This document should be updated whenever:
- Project structure changes significantly
- New conventions are adopted
- Development workflow evolves
- New tools or technologies are introduced

**Last Updated:** 2025-11-18
**Version:** 1.0.0
**Maintained By:** AI Assistant / Development Team

---

## Quick Reference for AI Assistants

### Before Starting Any Task:
- [ ] Read this CLAUDE.md file
- [ ] Understand the project structure
- [ ] Check existing code patterns
- [ ] Create todos for multi-step tasks

### During Development:
- [ ] Follow security best practices
- [ ] Write clean, documented code
- [ ] Add/update tests
- [ ] Use proper error handling
- [ ] Update todos as you progress

### Before Committing:
- [ ] Run tests and ensure they pass
- [ ] Review your changes
- [ ] Write clear commit message
- [ ] Check for security vulnerabilities
- [ ] Verify no sensitive data is committed

### When Creating PRs:
- [ ] Review all changes in the branch
- [ ] Write comprehensive PR description
- [ ] Include test plan
- [ ] Ensure CI/CD checks pass
- [ ] Request review if needed
