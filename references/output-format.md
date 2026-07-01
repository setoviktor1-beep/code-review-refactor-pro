# Code Review & Refactor Pro — Output Formats

## 1. Code Review Report
```
============================================================
CODE REVIEW REPORT
Target File: [File Path]
Quality Score: [X]/10
============================================================

### 🐛 BUGS & EDGE CASES
- **[Severity] — [Category]:** [Short description]
  - **Location:** Line [N]
  - **Impact:** [What fails]
  - **Fix:** `[Fix code]`

### 🔒 SECURITY AUDIT
- **[CWE-ID] — [Name]:** [Vulnerability details]
  - **Location:** Line [N]
  - **Fix:** `[Secure code]`

### ⚡ PERFORMANCE BOTTLENECKS
- **Big-O Change:** [e.g., O(N^2) -> O(N)]
  - **Issue:** [N+1 query, sync blocking, etc.]
  - **Refactor:** `[Optimized code]`
```
