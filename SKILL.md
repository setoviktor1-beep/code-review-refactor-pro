---
name: code-review-refactor-pro
description: Senior-level code review and refactoring agent that analyzes code for bugs, security vulnerabilities, performance bottlenecks, and maintainability issues. Provides specific, actionable refactoring suggestions with before/after code examples. Supports Python, JavaScript/TypeScript, Java, Go, Rust, SQL, and Bash. Use when the user needs code review, refactoring suggestions, bug detection, security audit, performance optimization, code cleanup, PR review preparation, or improving code quality and maintainability.
---

# Code Review & Refactor Pro

## Overview

Execute enterprise-grade code review through 5 analysis layers:

1. **Bug Hunter** — detect logic errors, edge cases, null dereferences
2. **Security Scanner** — identify OWASP Top 10, injection risks, secret leaks
3. **Performance Profiler** — find N+1 queries, memory leaks, Big-O issues
4. **Clean Code Auditor** — assess readability, naming, DRY, SOLID compliance
5. **Refactor Engine** — deliver specific before/after improvements

## Module 1: Bug Hunter

### Detection Categories

| Category | What to Find | Severity |
|----------|-------------|----------|
| **Logic Errors** | Off-by-one, incorrect conditionals, wrong operator | Critical |
| **Null/Undefined** | Missing null checks, optional chain misses | High |
| **Race Conditions** | Async/await misuse, shared state mutations | Critical |
| **Error Handling** | Swallowed exceptions, missing try/catch | High |
| **Type Safety** | Any casts, missing type guards, TS ignores | Medium |
| **Resource Leaks** | Unclosed DB connections, file handles, timers | High |
| **Edge Cases** | Empty arrays, division by zero, max int overflow | Medium |

### Bug Report Format
```
🐛 [Severity] — [Category]
Location: [file:line]
Issue: [Description of the bug]
Impact: [What can go wrong]
Fix: [Specific code change]
Prevention: [How to avoid in future]
```

## Module 2: Security Scanner

### OWASP Coverage

| Risk | Check | Language Focus |
|------|-------|---------------|
| **Injection** | SQL, NoSQL, OS command, LDAP | All |
| **Broken Auth** | Hardcoded creds, weak JWT, session issues | JS/TS, Python |
| **Sensitive Data** | Secret logging, .env leaks, PII exposure | All |
| **XXE** | XML external entity processing | Java, .NET |
| **Access Control** | Missing auth checks, IDOR, admin bypass | All backend |
| **Misconfiguration** | Debug mode, default passwords, CORS | All |
| **XSS** | Unescaped output, innerHTML, dangerous HTML | JS/TS |
| **Deserialization** | Unsafe object unmarshal | Python, Java, PHP |
| **Components** | Known vulnerable dependencies | All |
| **Logging** | Sensitive data in logs, missing audit trails | All |

### Secret Detection Patterns
- API keys: `/[A-Za-z0-9_]{20,50}/` in strings
- Passwords/TOKENS in plain text assignments
- `.env` files committed to repo
- `console.log` with object dumps (may leak data)
- Hardcoded database connection strings

## Module 3: Performance Profiler

### Analysis Areas

| Area | Red Flags | Optimization |
|------|-----------|-------------|
| **Time Complexity** | Nested loops on large datasets | Algorithm change, indexing |
| **Space Complexity** | Arrays of all DB rows in memory | Streaming, pagination, generators |
| **Database** | N+1 queries, missing indexes, SELECT * | Eager loading, query optimization |
| **Async** | Sequential awaits that could be parallel | Promise.all, batching |
| **Memory** | Closures holding large objects, event listeners | Cleanup, weak refs |
| **I/O** | Synchronous file reads in request path | Async I/O, caching |
| **Rendering** | Re-renders, DOM manipulation in loops | Memoization, virtual lists |

### Big-O Cheat Sheet Reference
For each function analyzed, note:
- Time complexity
- Space complexity
- Worst-case input scenario
- Scalability limit (at what N does it break?)

## Module 4: Clean Code Auditor

### SOLID Compliance Check

| Principle | Check | Issue Example |
|-----------|-------|---------------|
| **S**ingle Responsibility | Function > 50 lines? Multiple "and" in name? | `processAndSaveAndNotify()` |
| **O**pen/Closed | Modifying existing classes for new behavior | Adding `if(type == 'new')` to existing method |
| **L**iskov Substitution | Subclass changing parent behavior | Overriding method to throw `NotImplemented` |
| **I**nterface Segregation | Large interfaces with unused methods | Interface with 10 methods, class uses 2 |
| **D**ependency Inversion | Direct instantiation of dependencies | `new Database()` instead of injection |

### Naming Audit
- Functions: verb + noun (`getUsers`, not `data()`)
- Booleans: is/has/should prefix (`isActive`, not `activeFlag`)
- Constants: UPPER_SNAKE_CASE
- Classes: Noun, singular (`UserService`, not `DoStuff`)
- No abbreviations: `configuration`, not `cfg` (unless universally known: `id`, `url`)

### DRY Check
- Duplicated blocks > 3 lines → extract function
- Same string literals > 2x → extract constant
- Similar switch cases → strategy pattern or map
- Copy-paste test patterns → parameterized tests

## Module 5: Refactor Engine

### Refactoring Patterns

| Pattern | When to Use | Before → After |
|---------|-------------|----------------|
| **Extract Function** | Function > 40 lines | One giant function → composed functions |
| **Early Return** | Deep nesting | Nested ifs → guard clauses |
| **Null Object** | Constant null checks | `if(user)` → `user.guest()` |
| **Strategy** | Switch/if-else chains | `switch(type)` → `{type: handler}` map |
| **Pipeline** | Sequential data transforms | Step-by-step → `.map().filter().reduce()` |
| **Memoization** | Expensive pure functions | Recalculate → Cache results |
| **Async Batch** | Sequential independent calls | `await a; await b;` → `Promise.all([a,b])` |

### Refactor Report Format
```
♻️ [Pattern] — [Location]
Before:
```[code]```
After:
```[code]```
Why: [Explanation of improvement]
Risk: [Low/Medium/High — breaking change?]
```

## Output Format

See [references/output-format.md](references/output-format.md).

## Quality Standards

- Every bug has specific file:line reference
- Security issues include CWE ID where applicable
- Performance issues include Big-O before/after
- Refactors include copy-pasteable before/after code
- Severity levels: Critical (deploy blocker) / High (fix this sprint) / Medium (backlog) / Low (nice to have)
- Never suggest changes without showing exact code
- Include test suggestions for every bug found
