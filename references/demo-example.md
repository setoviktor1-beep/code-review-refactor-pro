# Demo: Code Review & Refactor Pro

**User Request:** "Review this Python endpoint for security and performance issues:
```python
@app.route('/user')
def get_user():
    id = request.args.get('id')
    user = db.engine.execute("SELECT * FROM users WHERE id = " + id).fetchone()
    return jsonify(user)
```"

---

```
============================================================
CODE REVIEW REPORT
Target File: app.py
Quality Score: 2/10
============================================================

### 🔒 SECURITY AUDIT
- **CWE-89 — SQL Injection:** User input is directly concatenated into the SQL execution string.
  - **Location:** Line 4
  - **Fix:** Use parameterized queries:
    `db.engine.execute("SELECT * FROM users WHERE id = :id", {"id": id}).fetchone()`

### 🐛 BUGS & EDGE CASES
- **Null Reference:** If no ID parameter is passed, the query will fail or result in database error.
  - **Location:** Line 3
  - **Fix:** Add validation check:
    `if not id: return jsonify({"error": "Missing ID"}), 400`
```
