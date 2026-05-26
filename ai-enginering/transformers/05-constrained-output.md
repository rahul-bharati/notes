## Constrained Decoding: Forcing LLMs to Follow Rules

After understanding how token errors propagate in the autoregressive loop, the natural solution is: **Can we prevent invalid tokens from being selected in the first place?**

Yes. Constrained decoding does exactly that—it physically blocks the model from generating tokens that violate your rules.

## The Problem: LLMs Love to Chat

Large Language Models are fine-tuned to be "helpful assistants." This creates a fundamental mismatch when you need structured output.

**What You Need:** Parseable, machine-readable output
```json
{
  "result": "approved",
  "confidence": 0.85,
  "action": "BUY"
}
```

**What the Model Often Does:** Contextual, conversational response
```
Sure! I can help you with that. Based on the market analysis, here is the result:

json
{
  "result": "approved",
  "confidence": 0.85,
  "action": "BUY"
}

Let me know if you need any clarification!
```

**The Problem:** Your parser crashes trying to read this. The surrounding text makes the response unparseable.

**Why Prompting Doesn't Work:**
You might try: "Output ONLY JSON, nothing else." This works sometimes, but the probabilistic nature of the autoregressive loop means it will eventually fail. The model might output conversational text 95% of the time, but that 5% failure rate is unacceptable in production systems.

---

## The Solution: Constrained Decoding with Finite State Machines

Constrained decoding doesn't ask the model nicely—it physically forces compliance at the mathematical level.

**How It Works:**

1. **You define a schema** (the rules for valid output)
2. **A Finite State Machine (FSM) monitors the loop** step by step
3. **At each token prediction, the FSM masks invalid tokens to probability 0%**
4. **The model is mathematically unable to violate the schema**

### Step-by-Step: The Masking Process

Let's say your schema is: "Output must be valid JSON with keys 'action' (string) and 'amount' (number)."

**Step 1: Start of output (FSM in "Start" state)**
- The model wants to output: "Sure!..." (probability 0.7), "{" (probability 0.2)
- The FSM knows JSON must start with "{"
- FSM masks: "Sure!" → 0%, "...let me help" → 0%, all non-{ tokens → 0%
- FSM unmasks: "{" → 1.0 (forced selection)
- Result: Model outputs "{"

**Step 2: Opening brace (FSM in "ObjectKey" state)**
- The model predicts a key
- FSM knows only valid keys are: "action", "amount"
- FSM masks: all other words → 0%, numbers → 0%, special characters → 0%
- FSM unmasks: "action" → probability distribution, "amount" → probability distribution
- Model can now choose between the two valid keys

**Step 3: Value assignment (FSM in "KeyValue" state)**
- If the key was "action" (a string), FSM only allows string tokens
- If the key was "amount" (a number), FSM only allows numeric tokens
- Invalid tokens like "true" or "{" are masked to 0%

This continues until the entire output is generated, and **the syntax is guaranteed to be valid 100% of the time**.

---

## Different Types of Constraints

Constrained decoding can enforce different levels of structure:

### 1. JSON Schema Constraints

**Most Common:** Force output to match a specific JSON structure.

```
Schema:
{
  "type": "object",
  "properties": {
    "decision": {"type": "string", "enum": ["approve", "reject", "review"]},
    "score": {"type": "number", "minimum": 0, "maximum": 100},
    "reason": {"type": "string"}
  },
  "required": ["decision", "score"]
}

Only valid outputs:
{"decision": "approve", "score": 85.5, "reason": "Meets criteria"}
{"decision": "reject", "score": 12}
```

**Use Cases:** API responses, structured data extraction, configuration generation

---

### 2. Regex Constraints

**Flexible:** Define patterns using regular expressions.

```
Schema: ^(Yes|No)\. .*$

Valid outputs:
Yes. The market conditions are favorable.
No. The volatility is too high.

Invalid outputs:
Yeah, definitely...
Not really, but...
```

**Use Cases:** Controlled text patterns, template-based outputs

---

### 3. Grammar-Based Constraints (EBNF/BNF)

**Structured:** Define full grammars for complex outputs.

```
Email Grammar:
email = username "@" domain
username = [a-zA-Z0-9]+
domain = [a-zA-Z0-9]+ "." [a-z]+

Valid outputs:
user123@example.com
rahul@company.org

Invalid outputs:
user@@@example.com
invalid..email@.com
```

**Use Cases:** Programming language generation, structured queries, formal specifications

---

### 4. Whitelist/Blacklist Constraints

**Simple:** Restrict to a set of allowed tokens.

```
Whitelist: ["positive", "negative", "neutral"]

Valid outputs:
positive
negative
neutral

Any other output: blocked
```

**Use Cases:** Classification, sentiment analysis, categorical decisions

---

## How This Connects to Token Error Propagation

Remember from `04-token-error-propagation.md`: A single bad token can cascade into hallucinations and derail the entire output.

**Constrained decoding prevents this cascade at the source:**
- Bad token selected? FSM masks it to 0%
- Model forced to pick a valid token
- No defensive hallucinations
- No task drift
- No pattern hijacking

This is why constrained decoding is so powerful for high-stakes applications.

---

## The Trade-off: Syntax vs. Reasoning

**Advantage:** Perfect syntax every time.

**Disadvantage:** Constrained decoding can reduce reasoning quality.

**Why?** 
When you constrain output to JSON-only, you prevent the model from using "chain-of-thought" reasoning (showing intermediate steps). 

**Example - Math Word Problem:**

**Unconstrained (better reasoning):**
```
Let me work through this step by step:
1. First, I need to identify the variables
2. Then, I set up the equation: 2x + 5 = 15
3. Solving: x = 5
Therefore, the answer is {"result": 5}
```

**Constrained to JSON-only (poor reasoning):**
```
{"result": 5}
```

The model jumps to the answer without showing work. The syntax is perfect, but it had less opportunity to "think" through the problem, so the accuracy might be lower.

**Real-World Impact:**
- Simple classification: No impact (good vs. bad is straightforward)
- Complex analysis: Significant impact (model needs reasoning steps)
- Mathematical problems: High impact (model benefits from scratchpad reasoning)

---

## Popular Libraries & Tools

Different frameworks provide constrained decoding:

| **Tool** | **What It Does** | **Best For** | **Performance** |
|---|---|---|---|
| **Guidance** (Python) | Template-based constraints with variables | Structured generation, templates | Fast (optimized C++) |
| **llama-cpp** (C++) | EBNF grammar constraints | Local models, strict schemas | Very fast (native) |
| **Outlines** (Python) | JSON Schema, Regex, CFG constraints | Flexible constraint types | Fast (batched processing) |
| **JSON Mode** (API) | Built-in JSON constraint in APIs | Cloud API users (GPT, Claude) | Easy (first-party support) |
| **Guardrails** (Python) | Validation + re-prompting on failures | Lenient constraints with fallback | Slower (requires retry loops) |

**How They Compare:**
- **Strictest & Fastest:** FSM-based (llama-cpp, Guidance)
- **Most Flexible:** Grammar-based (Outlines)
- **Easiest to Use:** API built-in (JSON Mode)
- **Most Robust:** Guardrails (tolerates some failures)

---

## Real-World Applications (Beyond Trading)

### 1. Customer Support Chatbot
**Constraint:** Response must be one of 5 predefined replies
```
{
  "response": "I can help with that",
  "escalate_to_human": false,
  "ticket_id": "TKT_12345"
}
```
**Purpose:** Ensure bot stays on-brand, responses are trackable

---

### 2. Content Moderation System
**Constraint:** Output must be category (allowed, flagged, removed) + reason code
```json
{
  "action": "flagged",  // Only: "allowed", "flagged", "removed"
  "reason": "VIOLENCE", // Predefined reason codes only
  "confidence": 0.92
}
```
**Purpose:** Structured logging, audit trails, predictable downstream handling

---

### 3. Code Generation
**Constraint:** Valid Python function signature + implementation
```
def function_name(arg1: type1, arg2: type2) -> return_type:
    # implementation here
    pass
```
**Purpose:** Generated code must be immediately executable

---

### 4. Medical Diagnosis Assistant
**Constraint:** Output includes required fields (diagnosis, confidence, contraindications)
```json
{
  "primary_diagnosis": "string (max 100 chars)",
  "confidence": "0.0-1.0",
  "contraindications": ["list of strings"],
  "recommend_specialist": "Cardiologist|Surgeon|Other",
  "severity": "low|medium|high|critical"
}
```
**Purpose:** Ensures all critical information is included, no hallucinated medical advice outside schema

---

## When to Use Constrained Decoding

**Use constrained decoding when:**
✅ Downstream system needs machine-readable input
✅ Invalid outputs cause crashes or errors
✅ You need 100% valid syntax
✅ You're building high-stakes systems (medical, financial, autonomous vehicles)
✅ You need to log and audit every output

**Consider alternatives when:**
❌ You need maximum reasoning quality (reasoning might diminish)
❌ Output format is variable and hard to schema-ify
❌ You need creative, free-form text
❌ The constraint is too rigid for valid variations

---

## Implementation Strategies

### 1. Hard Constraints (Best Reliability)
Use FSM-based constrained decoding. Model **cannot** violate schema.
```python
import outlines

model = outlines.gpt("gpt-4")
schema = {"type": "object", "properties": {...}}

# Output is guaranteed valid JSON
result = outlines.generate.json(model, schema, prompt)
```

### 2. Soft Constraints with Re-prompting (Best Flexibility)
Attempt normal generation, validate, re-prompt if invalid.
```python
from guardrails import Guard

guard = Guard.from_pydantic(MyValidationSchema)
result, validated, errors = guard.validate(model_output)

if not validated:
    result = model.generate_with_updated_prompt(errors)
```

### 3. Hybrid Approach (Best Balance)
Use constrained decoding for structure, post-processing for semantics.
```python
# Step 1: Constrained JSON output (guaranteed valid structure)
response = constrained_generate_json(model, schema, prompt)

# Step 2: Validate semantic constraints (business logic)
if response["amount"] < 0:
    raise ValueError("Amount must be positive")
```

---

## Performance Implications

**Speed Impact:**
- **Without constraints:** Fast (no overhead) but might retry failed outputs
- **With FSM constraints:** ~10-15% slower per token (masking overhead)
- **Trade-off:** Slower generation but 100% success rate (no retries)

**Quality Impact:**
- **Without constraints:** Better reasoning, but might violate schema
- **With constraints:** Perfect schema, but slightly lower quality reasoning
- **Trade-off:** Choose based on importance of output structure vs. reasoning

---

## Key Takeaway

Constrained decoding is a critical tool for production AI systems. It converts LLMs from probabilistic assistants into **deterministic components** that can be safely integrated into automated systems.

But remember: **constraints don't add reasoning, they only enforce structure.** Use them to guarantee format correctness, not to guarantee correctness of the underlying logic.

---

## Related Topics

**Previous:** [`04-token-error-propagation.md`](04-token-error-propagation.md) - Understanding the vulnerabilities  
**Next:** [`06-knowledge-grounding-and-rag.md`](06-knowledge-grounding-and-rag.md) - Adding real knowledge

**Also Explore:**
- [`03-token-sampling.md`](03-token-sampling.md) - Understanding sampling parameters
- [`07-chain-of-thought-reasoning.md`](07-chain-of-thought-reasoning.md) - Making LLMs reason

**Key Concepts:** Constrained Decoding, FSM (Finite State Machine), JSON Schema, Logits, Masking, EBNF Grammar, Beam Search
