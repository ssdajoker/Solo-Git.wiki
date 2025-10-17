# Workpad Lifecycle Guide

**Understanding Ephemeral Workspaces in Solo Git**

---

## What are Workpads?

**Workpads** are Solo Git's replacement for traditional Git branches. They are:

- 🔧 **Ephemeral** - Disposable, temporary workspaces
- 🎯 **Auto-named** - No mental overhead for naming
- 🧪 **Test-gated** - Can only merge when tests pass
- ⚡ **Fast-forward only** - Linear history, no merge commits
- 🗑️ **Auto-cleanup** - Deleted after configurable TTL (default 7 days)

**Mental Model:** Workpads are scratch paper. Use them freely, they disappear when done.

---

## Workpad vs Branch

### Traditional Git Branch

```bash
# Create branch
git checkout -b feature/add-login-system

# Do work...
git add .
git commit -m "Add login"

# Switch back to main
git checkout main

# Merge (creates merge commit)
git merge feature/add-login-system

# Clean up
git branch -d feature/add-login-system
```

**Problems:**
- Branch naming mental overhead
- Manual switching
- Merge commits clutter history
- Need to remember to clean up

### Solo Git Workpad

```bash
# Create workpad (auto-named)
evogitctl pad create "add-login"

# Work happens in workpad...
# Run tests
evogitctl test run --pad <pad_id>

# Tests pass → auto-merge! 🎉
evogitctl pad promote <pad_id>

# Workpad auto-deleted after 7 days
```

**Benefits:**
- ✅ No naming decisions
- ✅ No manual switching
- ✅ Clean linear history
- ✅ Automatic cleanup

---

## Workpad Lifecycle

### State Diagram

```
┌─────────┐
│ CREATED │ (Initial state)
└────┬────┘
     │
     ▼
┌─────────┐
│ ACTIVE  │ (Working, applying patches)
└────┬────┘
     │
     ├─────> (Tests run)
     │
     ▼
┌─────────┐       ┌──────────┐
│ TESTING │ ───> │  FAILED  │ (Red tests, iterate)
└────┬────┘       └──────────┘
     │
     ▼
┌─────────┐
│  READY  │ (Green tests, ready to promote)
└────┬────┘
     │
     ▼
┌─────────┐
│ MERGED  │ (Promoted to trunk, archived)
└─────────┘
```

### Phase 1: Creation

**Create a workpad:**

```bash
# Basic creation
evogitctl pad create "feature-name"

# With specific repository
evogitctl pad create --repo <repo_id> "feature-name"

# Output:
# ✅ Workpad created!
#    Pad ID: pad_abc123
#    Branch: pads/feature-name-20251017-143022
#    Base commit: e4f5g6h
```

**What happens under the hood:**
1. Copies current trunk (main) to new branch
2. Creates `pads/<title>-<timestamp>` branch
3. Initializes workpad state in `.sologit/state.json`
4. Records base commit SHA for fast-forward checking

### Phase 2: Development

**Apply changes to workpad:**

```bash
# Manually edit files in repository
# Files are in: ~/.sologit/data/repos/<repo_id>/

# Or use AI to generate code
evogitctl ai generate --pad <pad_id> "add user authentication"

# View changes
evogitctl pad diff <pad_id>

# View workpad status
evogitctl pad info <pad_id>
```

**Workpad State:**
- Status: `ACTIVE`
- Tracks all patches applied
- Records AI interactions
- Maintains changelog

### Phase 3: Testing

**Run tests in workpad:**

```bash
# Run fast tests
evogitctl test run --pad <pad_id>

# Run full test suite
evogitctl test run --pad <pad_id> --target full

# Auto-merge if tests pass
evogitctl pad auto-merge <pad_id>
```

**Test Results:**
- ✅ **Green** → Workpad status becomes `READY`
- ❌ **Red** → Workpad status becomes `FAILED`, iterate

### Phase 4: Promotion

**Promote to trunk:**

```bash
# Check if workpad can be promoted
evogitctl pad evaluate <pad_id>

# Promote (fast-forward merge)
evogitctl pad promote <pad_id>

# Or use auto-merge (tests + promote in one step)
evogitctl pad auto-merge <pad_id>
```

**Promotion checks:**
1. ✅ All tests passed
2. ✅ No merge conflicts with trunk
3. ✅ Trunk hasn't moved (or workpad is rebased)
4. ✅ All promotion gate rules satisfied

**What happens:**
1. Fast-forward merge to `main`
2. Workpad status becomes `MERGED`
3. Workpad branch kept for TTL period (default 7 days)
4. State updated with merge commit SHA

### Phase 5: Cleanup

**Workpad retention:**

```yaml
# In config.yaml
workflow:
  workpad_ttl_days: 7  # Keep workpads for 7 days after merge
```

**Manual cleanup:**

```bash
# Delete a workpad immediately
evogitctl pad delete <pad_id>

# List archived workpads
evogitctl pad list --status merged

# Clean up all old workpads
evogitctl pad cleanup --older-than 7d
```

---

## Workpad Operations

### Creating Workpads

**Basic creation:**
```bash
evogitctl pad create "add-caching"
```

**With description:**
```bash
evogitctl pad create "refactor-auth" --description "Extract auth logic to separate module"
```

**From specific commit:**
```bash
evogitctl pad create "hotfix" --base-commit abc123
```

### Listing Workpads

**List all workpads:**
```bash
evogitctl pad list --repo <repo_id>
```

**Filter by status:**
```bash
# Active workpads only
evogitctl pad list --status active

# Ready to merge
evogitctl pad list --status ready

# Failed tests
evogitctl pad list --status failed
```

### Inspecting Workpads

**View workpad details:**
```bash
evogitctl pad info <pad_id>
```

**View diff:**
```bash
# Diff against trunk
evogitctl pad diff <pad_id>

# Unified diff format
evogitctl pad diff <pad_id> --format unified
```

**View commit log:**
```bash
evogitctl pad log <pad_id>
```

### Managing Workpads

**Update workpad:**
```bash
# Apply a patch
evogitctl pad apply-patch <pad_id> --patch-file changes.patch

# Rebase on trunk
evogitctl pad rebase <pad_id>

# Cherry-pick from another workpad
evogitctl pad cherry-pick <pad_id> --from <other_pad_id>
```

**Rollback changes:**
```bash
# Revert to base commit
evogitctl pad reset <pad_id>

# Revert last patch
evogitctl pad revert <pad_id> --last
```

---

## Best Practices

### 1. One Task Per Workpad

**Good:**
```bash
evogitctl pad create "add-user-login"
evogitctl pad create "fix-cache-invalidation"
evogitctl pad create "update-docs"
```

**Bad:**
```bash
evogitctl pad create "various-changes"
# → Then adding login, cache fix, docs all in one
```

**Why:** Small, focused changes are easier to test and review.

### 2. Descriptive Titles

**Good:**
```bash
evogitctl pad create "add-redis-caching"
evogitctl pad create "fix-null-pointer-in-search"
evogitctl pad create "refactor-auth-middleware"
```

**Bad:**
```bash
evogitctl pad create "stuff"
evogitctl pad create "changes"
evogitctl pad create "wip"
```

**Why:** Clear titles make history readable and debugging easier.

### 3. Test Early and Often

**Workflow:**
```bash
# Create workpad
evogitctl pad create "add-feature"

# Make a small change
# ...

# Test immediately
evogitctl test run --pad <pad_id>

# Make another change
# ...

# Test again
evogitctl test run --pad <pad_id>

# Tests green → promote!
evogitctl pad promote <pad_id>
```

**Why:** Catch issues early, faster debugging.

### 4. Use Auto-Merge

**Instead of:**
```bash
evogitctl test run --pad <pad_id>
# Wait for tests...
evogitctl pad promote <pad_id>
```

**Do:**
```bash
evogitctl pad auto-merge <pad_id>
# Tests pass → auto-promote! 🎉
```

**Why:** Faster workflow, less manual intervention.

### 5. Clean Up Regularly

**Manual cleanup:**
```bash
# Review old workpads
evogitctl pad list --status merged

# Delete old ones
evogitctl pad cleanup --older-than 30d
```

**Or configure auto-cleanup:**
```yaml
workflow:
  workpad_ttl_days: 7
  auto_cleanup_enabled: true
```

---

## Advanced Topics

### Concurrent Workpads

**Solo Git supports multiple concurrent workpads:**

```bash
# Create multiple workpads
evogitctl pad create "feature-a"  # pad_1
evogitctl pad create "feature-b"  # pad_2
evogitctl pad create "bugfix-c"   # pad_3

# Work on all in parallel
# Each is isolated from others
```

**Merge order doesn't matter** - Solo Git handles rebasing automatically.

### Workpad Dependencies

**If one workpad depends on another:**

```bash
# Promote dependency first
evogitctl pad promote pad_1

# Now dependent workpad will rebase automatically
evogitctl pad auto-merge pad_2
```

### Handling Conflicts

**If trunk moved and workpad conflicts:**

```bash
# Solo Git will detect conflict
evogitctl pad promote pad_1
# ❌ Error: Cannot fast-forward, conflicts detected

# Rebase workpad on trunk
evogitctl pad rebase pad_1

# Resolve conflicts manually if needed
# (Edit files in repo directory)

# Re-test
evogitctl test run --pad pad_1

# Try promote again
evogitctl pad promote pad_1
```

### Emergency Rollback

**If a promoted workpad breaks something:**

```bash
# Rollback last commit
evogitctl rollback --last

# Rollback to specific commit
evogitctl rollback --to abc123

# Re-open the workpad for fixes
evogitctl pad reopen <pad_id>
```

---

## Configuration

### Workpad Settings

```yaml
# ~/.sologit/config.yaml

workflow:
  # Workpad retention
  workpad_ttl_days: 7
  auto_cleanup_enabled: true
  
  # Auto-merge behavior
  auto_merge_on_green: true
  require_full_tests_for_promotion: false
  
  # Promotion gates
  promotion_gates:
    - all_tests_passed
    - no_merge_conflicts
    - code_coverage_threshold: 80  # Optional
    - manual_approval: false  # Require manual OK
```

### Naming Convention

**Auto-generated branch names:**
```
pads/<title>-<timestamp>

Examples:
pads/add-login-20251017-143022
pads/fix-cache-20251017-145531
pads/refactor-auth-20251017-150012
```

**Customize pattern:**
```yaml
workpad:
  branch_prefix: "workpad/"
  name_pattern: "{title}-{date}-{time}"
```

---

## Troubleshooting

### Workpad Creation Fails

**Error:** "Repository not found"

**Solution:**
```bash
# List repositories
evogitctl repo list

# Use correct repo ID
evogitctl pad create --repo <correct_id> "feature"
```

### Cannot Promote

**Error:** "Tests not passed"

**Solution:**
```bash
# Run tests
evogitctl test run --pad <pad_id>

# Fix failures
# Re-test
evogitctl test run --pad <pad_id>

# Promote when green
evogitctl pad promote <pad_id>
```

**Error:** "Merge conflicts detected"

**Solution:**
```bash
# Rebase on trunk
evogitctl pad rebase <pad_id>

# Resolve conflicts manually
# Re-test
evogitctl pad promote <pad_id>
```

### Workpad Disappeared

**Likely merged and cleaned up after TTL**

**Solution:**
```bash
# Check git log
evogitctl history log --repo <repo_id>

# Find merged commit
# Create new workpad if needed
```

---

## See Also

- **[Auto-Merge Workflow](Auto-Merge-Workflow)** - Test-driven promotion
- **[Test Orchestration](Test-Orchestration)** - Running tests in workpads
- **[CLI Reference](CLI-Reference)** - All workpad commands
- **[Phase 1 Completion](../phases/Phase-1-Completion)** - Workpad implementation details

---

*Last Updated: October 17, 2025*
