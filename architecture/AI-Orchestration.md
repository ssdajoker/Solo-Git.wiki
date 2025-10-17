# AI Orchestration Architecture

**Multi-Model Intelligence with Abacus.ai RouteLLM**

---

## Overview

Solo Git's AI orchestration layer provides intelligent, cost-effective AI operations through a three-tier model selection system powered entirely by Abacus.ai RouteLLM API.

**Key Features:**
- 🎯 **Smart Model Selection** - Automatic routing based on task complexity
- 💰 **Cost Optimization** - Budget tracking and enforcement
- 🚀 **Multi-Model Support** - 9+ world-class models via single API
- 🔄 **Automatic Fallback** - Resilient model switching on failures
- 📊 **Usage Analytics** - Per-model cost and performance tracking

---

## Three-Tier Model System

### Architecture Overview

```
┌─────────────────────────────────────────────────────┐
│               Task Classification                    │
│  (Complexity Analysis, Security Check, Context)     │
└──────────────┬──────────────────────────────────────┘
               │
        ┌──────┴──────┬──────────┐
        │             │          │
        ▼             ▼          ▼
┌──────────┐   ┌──────────┐   ┌──────────┐
│ Planning │   │  Coding  │   │   Fast   │
│  Models  │   │  Models  │   │  Models  │
├──────────┤   ├──────────┤   ├──────────┤
│ GPT-4    │   │ DeepSeek │   │ Llama 3  │
│ Claude   │   │ CodeLlama│   │ Gemma 2  │
└──────────┘   └──────────┘   └──────────┘
     │              │               │
     └──────────────┴───────────────┘
                    │
          ┌─────────▼──────────┐
          │   Abacus.ai        │
          │   RouteLLM API     │
          │   (Single Endpoint)│
          └────────────────────┘
```

### Tier 1: Planning Models

**Models:** GPT-4, Claude 3.5 Sonnet

**Use Cases:**
- Architecture and design decisions
- Complex problem decomposition
- Strategic code changes
- Security-sensitive operations
- Test failure diagnosis (after 2+ failures)

**Characteristics:**
- **Speed:** Slower (4-10s typical)
- **Cost:** Higher ($0.03-0.06 per 1K tokens)
- **Quality:** Highest reasoning capability

### Tier 2: Coding Models

**Models:** DeepSeek-Coder-33B, CodeLlama-70B-Instruct

**Use Cases:**
- Patch generation from prompts
- Standard refactoring tasks
- Feature implementation
- Bug fixes
- Code optimization

**Characteristics:**
- **Speed:** Medium (5-15s typical)
- **Cost:** Medium ($0.01-0.02 per 1K tokens)
- **Quality:** Code-specialized, high accuracy

### Tier 3: Fast Models

**Models:** Llama 3.1 8B Instruct, Gemma 2 9B IT

**Use Cases:**
- Simple code edits
- Boilerplate generation
- Documentation writing
- Comment generation
- Variable renaming

**Characteristics:**
- **Speed:** Fast (1-3s typical)
- **Cost:** Low ($0.001-0.005 per 1K tokens)
- **Quality:** Good for simple tasks

---

## Smart Task Classification

### Classification Algorithm

```python
def classify_task(task: Task) -> ModelTier:
    """Determine which model tier to use"""
    
    # Security-sensitive → Planning model
    if has_security_keywords(task.prompt):
        return ModelTier.PLANNING
    
    # Large changes → Planning model
    if task.estimated_lines > 200:
        return ModelTier.PLANNING
    
    # Multiple test failures → Planning model
    if task.test_failures >= 2:
        return ModelTier.PLANNING
    
    # High complexity → Planning model
    complexity = calculate_complexity(task)
    if complexity > 0.7:
        return ModelTier.PLANNING
    
    # Explicit architecture/design prompts
    if is_architectural(task.prompt):
        return ModelTier.PLANNING
    
    # Standard coding tasks
    if task.type in [TaskType.REFACTOR, TaskType.FEATURE]:
        return ModelTier.CODING
    
    # Simple edits, docs, boilerplate
    return ModelTier.FAST
```

### Escalation Triggers

**Automatic escalation to planning models when:**

1. **Security Keywords Detected:**
   - `auth`, `password`, `token`, `jwt`, `crypto`, `ssl`, `certificate`
   - `session`, `cookie`, `oauth`, `api_key`, `secret`

2. **High Complexity:**
   - Cyclomatic complexity > 10
   - Multiple nested loops/conditionals
   - Cross-module dependencies

3. **Large Change Scope:**
   - Estimated patch size > 200 lines
   - Multiple files affected (> 5)
   - Database schema changes

4. **Repeated Failures:**
   - 2+ test failures on same code
   - Previous model unable to fix issue

5. **Explicit Request:**
   - User specifies `--model planning`
   - Prompt contains "design", "architecture", "strategy"

---

## Cost Management

### Budget Configuration

```yaml
budget:
  daily_usd_cap: 10.0           # Maximum daily spend
  alert_threshold: 0.80         # Alert at 80%
  track_by_model: true          # Per-model tracking
  
  # Optional: per-model limits
  model_limits:
    gpt-4o: 5.0                 # Max $5/day for GPT-4
    claude-3-5-sonnet: 5.0      # Max $5/day for Claude
```

### Cost Tracking

**Per-Request Tracking:**
```python
@dataclass
class APIRequest:
    model: str
    prompt_tokens: int
    completion_tokens: int
    cost_usd: float
    latency_ms: int
    timestamp: datetime
    task_type: str
    success: bool
```

**Daily Budget Enforcement:**
```python
class CostGuard:
    def check_budget(self, estimated_cost: float) -> BudgetResult:
        today_spent = self.get_today_spending()
        daily_limit = self.config.daily_usd_cap
        
        if today_spent + estimated_cost > daily_limit:
            if today_spent >= daily_limit:
                return BudgetResult.EXCEEDED
            else:
                return BudgetResult.WARNING
        
        return BudgetResult.OK
```

**Cost Monitoring:**
```bash
# View today's spending
evogitctl ai status

# View cost breakdown by model
evogitctl ai costs --breakdown

# View historical costs
evogitctl ai costs --range last-7-days
```

---

## Model Configuration

### Configuration File

```yaml
models:
  # Planning models (deep reasoning)
  planning_model: gpt-4o
  planning_fallback: claude-3-5-sonnet
  planning_temperature: 0.2
  planning_max_tokens: 4096
  
  # Coding models (specialized generation)
  coding_model: deepseek-coder-33b
  coding_fallback: codellama-70b-instruct
  coding_temperature: 0.1
  coding_max_tokens: 2048
  
  # Fast models (quick operations)
  fast_model: llama-3.1-8b-instruct
  fast_fallback: gemma-2-9b-it
  fast_temperature: 0.1
  fast_max_tokens: 1024
```

### Available Models

**Via Abacus.ai RouteLLM:**

| Model | Type | Context | Best For |
|-------|------|---------|----------|
| `gpt-4o` | Planning | 128K | Complex reasoning |
| `claude-3-5-sonnet` | Planning | 200K | Strategic planning |
| `deepseek-coder-33b` | Coding | 16K | Code generation |
| `codellama-70b-instruct` | Coding | 16K | Code refactoring |
| `llama-3.1-8b-instruct` | Fast | 8K | Simple edits |
| `gemma-2-9b-it` | Fast | 8K | Boilerplate |
| `gpt-3.5-turbo` | Fast | 16K | Quick tasks |
| `mistral-7b-instruct` | Fast | 8K | Documentation |

---

## API Integration

### Request Format

```python
headers = {
    "Authorization": f"Bearer {api_key}",
    "Content-Type": "application/json"
}

request = {
    "model": "gpt-4o",
    "messages": [
        {"role": "system", "content": system_prompt},
        {"role": "user", "content": user_prompt}
    ],
    "temperature": 0.2,
    "max_tokens": 4096,
    "stream": False
}

response = requests.post(
    f"{endpoint}/chat/completions",
    headers=headers,
    json=request
)
```

### Response Handling

```python
class AIOrchestrator:
    def execute_request(self, task: Task) -> AIResponse:
        # Select model
        model = self.model_router.select_model(task)
        
        # Check budget
        if not self.cost_guard.check_budget(estimated_cost):
            raise BudgetExceededError()
        
        # Execute with fallback
        try:
            response = self.api_client.chat_completion(
                model=model.primary,
                messages=messages
            )
        except ModelError:
            response = self.api_client.chat_completion(
                model=model.fallback,
                messages=messages
            )
        
        # Track costs
        self.cost_guard.track_request(response)
        
        return response
```

---

## Performance Optimization

### Caching Strategy

**Response Caching:**
- Cache AI responses for identical prompts
- 24-hour TTL for cached responses
- Semantic similarity matching (future)

**Code Context Caching:**
- Cache repository maps for faster context
- Incremental updates on file changes
- LRU eviction for large repos

### Parallel Execution

**Batch Operations:**
```python
# Generate patches for multiple files in parallel
patches = await asyncio.gather(*[
    self.code_generator.generate_patch(file, prompt)
    for file in changed_files
])
```

### Rate Limiting

**Respectful API Usage:**
- Max 10 concurrent requests
- Exponential backoff on rate limits
- Request queuing for high-volume operations

---

## Error Handling

### Automatic Retry Logic

```python
class APIClient:
    @retry(
        stop=stop_after_attempt(3),
        wait=wait_exponential(multiplier=1, min=2, max=10),
        retry=retry_if_exception_type(APIError)
    )
    def chat_completion(self, **kwargs):
        return self._make_request(**kwargs)
```

### Fallback Strategy

1. **Primary model fails** → Try fallback model
2. **Both tier models fail** → Escalate to next tier
3. **All models fail** → Return error, preserve state

---

## Usage Examples

### Basic AI Generation

```bash
# Let AI plan and generate code
evogitctl ai generate --pad <pad_id> "add user login feature"

# Force specific model tier
evogitctl ai generate --model planning --pad <pad_id> "refactor auth system"
```

### AI Code Review

```bash
# Review changes with AI
evogitctl ai review --pad <pad_id>

# Generate commit message
evogitctl ai commit-message --pad <pad_id>
```

### Cost Monitoring

```bash
# Check AI status and costs
evogitctl ai status

# View cost breakdown
evogitctl ai costs --breakdown

# Set daily budget
evogitctl config set budget.daily_usd_cap 15.0
```

---

## Best Practices

### Effective Prompting

**Good Prompts:**
- ✅ "Add Redis caching to search endpoint with 5-minute TTL"
- ✅ "Refactor auth module to use dependency injection"
- ✅ "Fix bug where user session expires too early"

**Poor Prompts:**
- ❌ "Fix it" (too vague)
- ❌ "Do something with the code" (no clear intent)
- ❌ "Make it better" (subjective)

### Cost Optimization

1. **Use Fast Models First** - Try simple edits with fast models
2. **Batch Operations** - Group similar tasks together
3. **Set Reasonable Budgets** - Start with $5-10/day
4. **Monitor Usage** - Check `evogitctl ai status` regularly
5. **Cache Results** - Enable response caching

### Security Considerations

1. **API Key Safety** - Use environment variables, never hardcode
2. **Code Privacy** - Only prompts sent to API, code stays local
3. **Audit Logs** - All AI operations logged with hashes
4. **Review AI Changes** - Always review before promoting to trunk

---

## See Also

- **[System Architecture](System-Architecture)** - Overall system design
- **[Cost Management Guide](../guides/Cost-Management)** - Budget optimization
- **[AI Pair Programming](../guides/AI-Pair-Programming)** - Working with AI
- **[Phase 2 Completion](../phases/Phase-2-Completion)** - AI implementation details

---

*Last Updated: October 17, 2025*
