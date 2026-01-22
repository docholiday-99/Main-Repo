# CLAUDE.md - AI Assistant Guide

> **Last Updated:** 2026-01-22
> **Repository:** docholiday-99/Main-Repo
> **Status:** Initial Setup - Repository Empty

---

## Table of Contents

1. [About This Document](#about-this-document)
2. [Repository Overview](#repository-overview)
3. [Codebase Structure](#codebase-structure)
4. [Technology Stack](#technology-stack)
5. [Development Workflow](#development-workflow)
6. [Code Conventions & Standards](#code-conventions--standards)
7. [Testing Guidelines](#testing-guidelines)
8. [Git Workflow](#git-workflow)
9. [AI Assistant Best Practices](#ai-assistant-best-practices)
10. [Common Tasks & Commands](#common-tasks--commands)
11. [Troubleshooting](#troubleshooting)

---

## About This Document

This document is specifically designed to help AI assistants (like Claude) understand and work effectively with this codebase. It contains:

- **Architectural decisions** and their rationale
- **Coding conventions** that should be followed
- **Development workflows** and processes
- **Common pitfalls** to avoid
- **Context** that might not be obvious from code alone

### When to Update This File

Update this document when:
- The project structure changes significantly
- New development tools or frameworks are added
- Coding conventions are established or modified
- New workflows or processes are introduced
- Common issues are discovered and resolved

---

## Repository Overview

### Current State

**STATUS:** 🚧 Repository is newly initialized and empty

This repository is currently in its initial state with no code committed yet. As development progresses, this section should be updated with:

- Project purpose and goals
- Key features and capabilities
- Target users or use cases
- Project status and maturity level

### Project Structure (To Be Updated)

```
Main-Repo/
├── .git/                   # Git repository metadata
└── CLAUDE.md              # This file
```

**Note:** This structure will be updated as the project evolves.

---

## Codebase Structure

### Directory Layout (To Be Defined)

As the codebase develops, document the main directories here:

```
# Example template (update when structure is established):
#
# /src or /lib          - Source code
# /tests or /test       - Test files
# /docs                 - Documentation
# /config               - Configuration files
# /scripts              - Build/utility scripts
# /public or /static    - Static assets (if web project)
```

### Key Files (To Be Documented)

Document important files and their purposes:

- **Configuration files:** (e.g., package.json, requirements.txt, Cargo.toml)
- **Build files:** (e.g., Makefile, webpack.config.js, build.gradle)
- **CI/CD files:** (e.g., .github/workflows/, .gitlab-ci.yml)

---

## Technology Stack

### Current Stack (To Be Determined)

As technologies are chosen, document them here:

- **Language(s):** (e.g., Python 3.11, JavaScript/TypeScript, Rust, Go)
- **Framework(s):** (e.g., React, Django, Express, Flask)
- **Build Tools:** (e.g., Webpack, Vite, Cargo, Maven)
- **Package Manager:** (e.g., npm, pip, cargo, go mod)
- **Database:** (e.g., PostgreSQL, MongoDB, SQLite)
- **Testing:** (e.g., Jest, pytest, JUnit, Go test)

### Version Requirements

Document minimum version requirements and compatibility:

```
# Example:
# Node.js: >= 18.0.0
# Python: >= 3.10
# Rust: >= 1.70
```

---

## Development Workflow

### Initial Setup

When code is added, document the setup steps:

```bash
# Example workflow (to be updated):
# 1. Clone the repository
git clone <repository-url>
cd Main-Repo

# 2. Install dependencies
# (add actual commands when determined)

# 3. Configure environment
# (add configuration steps)

# 4. Run initial build/setup
# (add build commands)
```

### Development Process

Document the typical development cycle:

1. **Planning:** How features/fixes are planned and tracked
2. **Implementation:** Coding standards and practices
3. **Testing:** How to write and run tests
4. **Review:** Code review process and expectations
5. **Deployment:** How changes are deployed

### Environment Setup

Document any environment variables or configuration needed:

```bash
# Example (update when applicable):
# export DATABASE_URL="..."
# export API_KEY="..."
```

---

## Code Conventions & Standards

### General Principles

When establishing conventions, document them here:

- **Code Style:** (e.g., PEP 8, Airbnb Style Guide, rustfmt)
- **Naming Conventions:** Variables, functions, classes, files
- **File Organization:** How to structure code within files
- **Comments:** When and how to comment code
- **Documentation:** Inline docs, docstrings, JSDoc, etc.

### Language-Specific Conventions

Add language-specific guidelines as the project develops:

#### Example: Python (if applicable)
```python
# - Use type hints for function signatures
# - Follow PEP 8 naming (snake_case for functions/variables)
# - Maximum line length: 100 characters
# - Use docstrings for public functions/classes
```

#### Example: JavaScript/TypeScript (if applicable)
```javascript
// - Use camelCase for variables and functions
// - Use PascalCase for classes and components
// - Prefer const over let, avoid var
// - Use async/await over raw promises
```

### Design Patterns

Document common patterns used in the codebase:

- Architectural patterns (e.g., MVC, Clean Architecture, Microservices)
- Design patterns (e.g., Factory, Observer, Strategy)
- Anti-patterns to avoid

---

## Testing Guidelines

### Testing Strategy (To Be Defined)

Document the testing approach:

- **Unit Tests:** Coverage expectations and practices
- **Integration Tests:** How components are tested together
- **End-to-End Tests:** Full system testing approach
- **Test Coverage:** Minimum coverage requirements

### Running Tests

```bash
# Add actual test commands when established:
# npm test
# pytest
# cargo test
# go test ./...
```

### Writing Tests

Document how to write tests:

- Test file naming conventions
- Test structure and organization
- Mocking and fixtures
- Assertion libraries

---

## Git Workflow

### Branch Strategy

**Current Development Branch:** `claude/claude-md-mkp40whq1vcefxet-TsLdS`

Document branching strategy:

- **Main/Master:** Production-ready code
- **Develop:** Integration branch (if using)
- **Feature branches:** Naming convention (e.g., `feature/description`)
- **Bug fix branches:** Naming convention (e.g., `fix/description`)
- **Claude branches:** AI assistant work (e.g., `claude/session-id`)

### Commit Conventions

Establish commit message format:

```
# Recommended format:
# <type>: <subject>
#
# <optional body>
#
# Types: feat, fix, docs, style, refactor, test, chore
#
# Example:
# feat: add user authentication
#
# Implement JWT-based authentication with refresh tokens
```

### Pull Request Process

Document PR workflow:

1. Create feature branch from appropriate base
2. Implement changes with tests
3. Ensure all tests pass
4. Create PR with descriptive title and description
5. Address review comments
6. Merge when approved

---

## AI Assistant Best Practices

### General Guidelines

**DO:**
- ✅ Read existing code before making changes
- ✅ Follow established patterns and conventions
- ✅ Write tests for new functionality
- ✅ Keep changes focused and atomic
- ✅ Ask for clarification when requirements are ambiguous
- ✅ Update documentation when making significant changes
- ✅ Use the TodoWrite tool for complex multi-step tasks
- ✅ Check for security vulnerabilities (XSS, SQL injection, etc.)

**DON'T:**
- ❌ Make assumptions about undefined behavior
- ❌ Over-engineer solutions
- ❌ Add features beyond the scope of the request
- ❌ Skip tests or remove existing tests
- ❌ Commit commented-out code or debug statements
- ❌ Push directly to main/master branches
- ❌ Add unnecessary dependencies

### Security Considerations

Always check for:
- Input validation and sanitization
- SQL injection vulnerabilities
- Cross-site scripting (XSS)
- Authentication and authorization flaws
- Sensitive data exposure
- Insecure dependencies

### Code Review Checklist

Before completing work:

- [ ] Code follows project conventions
- [ ] All tests pass
- [ ] New tests added for new functionality
- [ ] No security vulnerabilities introduced
- [ ] Documentation updated if needed
- [ ] No debug code or commented code left behind
- [ ] Error handling is appropriate
- [ ] Code is readable and maintainable

---

## Common Tasks & Commands

### Development Commands (To Be Updated)

```bash
# Build
# (add build command)

# Run locally
# (add run command)

# Run tests
# (add test command)

# Lint
# (add lint command)

# Format code
# (add format command)
```

### Git Commands

```bash
# Check current branch
git branch --show-current

# Create and switch to new branch
git checkout -b <branch-name>

# Stage and commit changes
git add .
git commit -m "commit message"

# Push to remote
git push -u origin <branch-name>

# Fetch latest changes
git fetch origin

# Pull changes
git pull origin <branch-name>
```

### Common Issues & Solutions

Document common problems and fixes as they arise:

```
Issue: [Description]
Solution: [Step-by-step resolution]
```

---

## Troubleshooting

### Setup Issues

Document common setup problems and solutions:

```
Problem: [Issue description]
Cause: [Why it happens]
Solution: [How to fix it]
```

### Build Issues

Document build-related problems:

```
Problem: [Issue description]
Cause: [Why it happens]
Solution: [How to fix it]
```

### Runtime Issues

Document runtime problems:

```
Problem: [Issue description]
Cause: [Why it happens]
Solution: [How to fix it]
```

---

## Maintenance Notes

### Regular Updates Needed

This document should be updated when:

1. **Project initialization:** Once code structure is established
2. **Technology additions:** When new frameworks/tools are added
3. **Convention changes:** When coding standards evolve
4. **Workflow changes:** When development process updates
5. **Common issues discovered:** Add to troubleshooting section

### Document History

- **2026-01-22:** Initial CLAUDE.md created for empty repository

---

## Additional Resources

### Links (To Be Added)

- **Documentation:** [Link to main docs]
- **Issue Tracker:** [Link to issues]
- **CI/CD:** [Link to build system]
- **Deployment:** [Link to deployment docs]

### Contact & Support

- **Repository Owner:** docholiday-99
- **Questions:** [How to get help]

---

## Appendix

### Template Sections for Future Use

As the project grows, consider adding:

- **API Documentation:** Endpoint descriptions and examples
- **Database Schema:** Table structures and relationships
- **Architecture Diagrams:** Visual representations of system design
- **Performance Guidelines:** Optimization practices
- **Accessibility Standards:** WCAG compliance requirements
- **Internationalization:** i18n/l10n practices
- **Dependency Management:** How to add/update dependencies

---

**Remember:** This is a living document. Keep it updated as the project evolves to ensure AI assistants have accurate context for working with the codebase.
