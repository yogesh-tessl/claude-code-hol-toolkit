---
name: hol-bug
description: "Plant subtle cross-file logic bugs in a hands-on lab (HOL) app for a debugging exercise. Introduces wrong comparison operators, incorrect query filters, bad schema defaults, or flawed aggregation across 2-3 files so symptoms appear in tests/API responses while the root cause lives elsewhere. Use when creating a debugging challenge, hands-on lab, workshop exercise, coding bootcamp bug hunt, or practice debugging scenario for participants using Claude Code."
argument-hint: "<number-of-bugs (default: 2)>"
---

# HOL Bug Maker

Plant bugs in a HOL lab app for a debugging exercise (Act 2, ~20 min). Bugs must be subtle enough to require real diagnosis but fair enough to produce a satisfying "aha" moment.

## Input

`$ARGUMENTS` specifies the number of bugs to plant (default: 2). Typically 1-2 for a half-day lab.

## Step 1: Map Data Flows

Read ALL source files and map every data flow path: Router → Service → Model → Schema. For each flow, note where business logic decisions, data transformations, and defaults occur.

## Step 2: Select Injection Points

Each injection point must satisfy **all** of these:
- Spans 2-3 files (root cause in one, symptoms in another)
- App starts and mostly works (no syntax/import errors)
- At least one existing test fails or API returns wrong data
- Diagnosable via code tracing in ~15 min with Claude Code
- Produces a satisfying "aha" when the root cause is found
- A regression test can be written to catch it
- Does NOT break app startup, cause data corruption, or require domain expertise

**Stretch bugs** must also be safe to leave unfixed — they must not block Acts 3-4, so they should affect a different data flow than the recommended feature.

## Step 3: Bug Pattern Catalog

| Pattern | Root Cause | Example | Spans |
|---------|-----------|---------|-------|
| **Wrong tier/category logic** | Service uses wrong comparison on tier/status field | `tier == "silver"` instead of `"gold"`, or `<=` vs `<` on threshold | `services/` → `routers/` → `models.py` |
| **Query filter error** | Wrong operator or missing condition in DB query | Date filter uses `<` instead of `<=`, excluding boundary day | `services/` → `routers/` |
| **Schema default override** | Pydantic schema has wrong default silently overriding DB values | `discount: float = 0.0` instead of `Optional[float] = None` | `schemas.py` → `services/` → `routers/` |
| **Wrong aggregation/sort** | Computation uses wrong field or wrong order | Sorting by `created_at` instead of `departure_date` | `services/` → `routers/` |
| **Relationship traversal error** | Wrong join condition or missing eager load | Filtering `guest_id` on wrong table, empty nested data | `models.py` or `services/` → `routers/` |

Adapt patterns to the specific codebase.

## Step 4: Implement Bugs

For each bug:

1. Make a small, targeted edit (1-3 lines per file)
2. Verify the app still starts: `uv run uvicorn main:app --reload`
3. Verify symptoms are visible: `uv run pytest` — confirm the right tests fail with useful error messages
4. Document the answer key

## Step 5: Write Answer Keys

Create `.hol/bugs/answers.md`:

```markdown
# Bug Answer Keys — {App Name}

FACILITATOR ONLY — Do not share with participants.

---

## Bug 1: {Short Name}

**Difficulty:** Standard
**Symptom:** {Which test fails, what API returns wrong}

**Root Cause:** {1-2 sentence explanation}

**Affected Files:**
- `{file1}` line {N} — {what's wrong}
- `{file2}` line {N} — {how it manifests}

**The Fix:**
```diff
- {buggy line}
+ {fixed line}
```

**Regression Test:**
```python
def test_{bug_name}_regression():
    ...
```

**Facilitator Hints** (if participant is stuck):
- After 10 min: "Look at which test is failing and what value it expected vs got"
- After 15 min: "The issue is in the {service/schema/query} layer"
```

For a second bug, label it `## Bug 2: {Short Name} *(Stretch)*` with `**Difficulty:** Stretch`. The primary bug should always fit within the 20-min Act 2 window; mark stretch bugs clearly so facilitators can skip them.

## Step 6: Verify Final State

```bash
uv run pytest  # Some tests should fail — document which ones
uv run uvicorn main:app --reload  # App should still start
```

Report: how many bugs planted, which tests fail, and a brief spoiler-free description of each bug.
