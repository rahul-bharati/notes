## Token Error Propagation: The No Backtracking Vulnerability

One of the most fundamental vulnerabilities in Large Language Models stems from a single, critical flaw in the autoregressive loop: **LLMs cannot backtrack**.

**The Core Problem:**
Because the model generates text by predicting the next token based only on previous tokens, the output of step T becomes the undeniable, factual input for step T+1. If the model samples a wrong or low-probability token due to randomness (temperature, Top-P, etc.), it doesn't know it was wrong. It simply accepts that mistake as part of the new context and continues logically from there.

This creates a cascade effect where a single bad token selection locks the model into an incorrect path, and it will confidently defend that path with hallucinations.

## How One Bad Token Becomes Many Bad Tokens

### 1. Task Drift (The Context Trap)

When you ask for a Python script, the model's vocabulary probabilities heavily favor Python syntax: `def`, `class`, `import`, etc.

But if the token sampling algorithm (due to high temperature or random variance) selects `function` instead of `def`, the entire context shifts.

**What Happens:**
- The Transformer's self-attention mechanism re-evaluates the growing prompt
- It sees the word "function" and concludes: "We must be writing JavaScript"
- It abandons the original Python instruction because preceding tokens now strongly signal JavaScript
- The model's subsequent token predictions shift toward JavaScript keywords

**Result:** You asked for Python, got JavaScript, even though the model initially leaned toward Python.

---

### 2. Logical Cascades (Defending a Lie)

Consider asking: "Is 9 a prime number?"

The correct first token should be "No" (probability ~95%). But with high temperature, the model accidentally samples "Yes" (probability ~5%).

**What Happens:**
- Step 1: Samples "Yes" (wrong token)
- Step 2: The model recalculates. It now sees the prompt: "Is 9 a prime number? Yes"
- The model realizes it must justify this answer to maintain coherence
- It cannot erase "Yes" or go back—it must continue forward
- Step 3 onwards: The model hallucinates mathematical rules to explain why 9 is prime

**Example hallucination:**
"Yes, 9 is a prime number because it is only divisible by 1 and itself" ← Mathematically false, but grammatically coherent given the wrong first token.

This is called **defensive hallucination**—the model isn't trying to lie; it's trying to maintain logical consistency with its own previous (incorrect) output.

---

### 3. Pattern Hijacking (The Weight of Training Data)

Models are trained on billions of parameters, and some probability pathways are effectively "superhighways"—extremely likely sequences because they appeared thousands of times in training data.

**Common Example: Temperature Conversion**
The Celsius-to-Fahrenheit formula (multiply by 9, divide by 5, add 32) appears so frequently in training data that sampling it is extremely high probability.

If you ask for a slightly different temperature conversion and the model accidentally samples the first token of the famous formula, it goes on autopilot:
- Probability of "multiply" given the context = 0.92
- Probability of "by" after "multiply" = 0.89
- Probability of "9" after "multiply by" = 0.96
- And so on...

The model ignores your actual instructions and outputs the trained superhighway sequence.

**Real Case:** "Convert 100K to Celsius" → Model outputs "multiply by 9/5, add 32" (which converts to Fahrenheit, not Celsius)

---

## Why This Is Critical for Production Systems

**This vulnerability explains why:**

1. **LLMs are non-deterministic** - Same prompt, slightly different sampling parameters = completely different output
2. **Hallucinations propagate** - One bad token cascades into entire false narratives
3. **Context poisoning works** - Even a single wrong fact in the middle can derail the entire response
4. **Automated systems need guardrails** - Direct LLM execution without human review or deterministic verification is high-risk

**For automated trading, agentic workflows, or any high-stakes application:**
- You cannot rely purely on sampling-based output
- You need deterministic post-processing and verification layers
- Temperature should be lowered for critical decisions
- Top-P should filter aggressively (e.g., 0.85 instead of 0.95)
- Consider greedy decoding for mission-critical tasks

---

## Mitigation Strategies

### Lower Sampling Randomness for Critical Tasks

**For Critical Financial Decisions:**
```json
{
  "temperature": 0.1,      // Very low (nearly deterministic)
  "top_p": 0.85,           // Aggressive filtering
  "top_k": 10              // Very small candidate pool
}
```

**For Creative Tasks:**
```json
{
  "temperature": 1.2,      // Higher (more creative)
  "top_p": 0.95,           // Relaxed filtering
  "top_k": 50              // Larger candidate pool
}
```

### Add Verification Layers

- **Secondary verification model**: Use a smaller model to check outputs of the larger model
- **Deterministic constraint checking**: Validate outputs against business rules before execution
- **Human review gates**: Require approval for sensitive decisions
- **Beam search instead of sampling**: For deterministic decision paths where multiple good options exist

### Prompt Engineering Techniques

- **Chain-of-thought reasoning**: Force the model to show intermediate steps so errors surface early
- **Step-by-step breakdown**: Ask for explicit reasoning, making it harder to hallucinate coherently
- **Confidence scores**: Request the model output confidence in its answers
- **Verification requests**: Explicitly ask the model to double-check calculations or fact-check itself
- **Constraint embedding**: Include hard rules in the prompt ("Output must be a valid Python function" or "Temperature must be between -50 and 50")

### Architectural Solutions

- **Constrained decoding**: Only allow tokens that satisfy specific rules (e.g., valid JSON tokens only)
- **Retrieve-augmented generation (RAG)**: Ground outputs in external facts rather than pure generation
- **Fine-tuning on critical domains**: Train on high-quality examples for specific use cases
- **Ensemble methods**: Use multiple models and take the majority vote

---

## The Real Cost of Error Propagation

**In Automated Trading:**
- A single hallucinated number in a price calculation = massive financial loss
- Error propagates through multiple steps = exponential impact
- Defensive hallucinations compound: "I predicted $100K because $50K × 2" (where 2 came from nowhere)

**In Code Generation:**
- A single wrong function name (e.g., `function` instead of `def`) = completely different language
- Model confidently continues in wrong language = useless output
- Hard to catch because output is syntactically valid (just JavaScript instead of Python)

**In Factual Q&A:**
- One wrong fact → model builds defensive narratives on top of it
- User believes the confident-sounding explanation
- Especially dangerous in medical, legal, or financial contexts

---

## Key Takeaway

Token error propagation isn't a bug in the model—it's a fundamental property of the autoregressive architecture. **You cannot eliminate it; you can only mitigate it.**

This is why:
- LLMs are probabilistic tools, not deterministic engines
- They work best with human oversight
- Critical applications need guardrails and verification
- Understanding token sampling parameters directly impacts system reliability

The error propagation vulnerability is why engineers must understand the full pipeline: from self-attention → vocabulary probabilities → token sampling → error cascades.

---

## Related Topics

**Previous:** [`03-token-sampling.md`](03-token-sampling.md) - How token sampling works  
**Next:** [`05-constrained-output.md`](05-constrained-output.md) - Solutions: Constrained decoding

**Also Explore:**
- [`02-auto-regressive-loop.md`](02-auto-regressive-loop.md) - How errors begin
- [`06-knowledge-grounding-and-rag.md`](06-knowledge-grounding-and-rag.md) - Preventing factual errors
- [`07-chain-of-thought-reasoning.md`](07-chain-of-thought-reasoning.md) - Making LLMs reason better

**Key Concepts:** Defensive Hallucination, Task Drift, Pattern Hijacking, Compounding Error, Probabilistic vs. Deterministic
