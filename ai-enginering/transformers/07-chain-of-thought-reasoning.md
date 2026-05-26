## Structured Reasoning: Making LLMs Think Out Loud

Everything we've covered so far—grounding, constrained decoding, token sampling—helps control *what* the model outputs. But there's another critical lever: **forcing the model to show its work**.

This is the domain of structured reasoning techniques, most famously **Chain-of-Thought (CoT) prompting**, which makes LLMs more accurate by having them generate intermediate reasoning steps before arriving at a final answer.

---

## The Problem: Direct Answers Are Poor Answers

When you ask an LLM to solve a complex problem directly, it often fails.

**Example - Math Word Problem:**

```
Question: "Alice has 5 apples. She buys 3 more. Then she gives half of 
them to Bob. How many does Alice have left?"

Direct Answer (often wrong): "Alice has 5.5 apples"
   (The model just blends probabilities without logic)

Chain-of-Thought Answer (usually correct):
"Let me work through this step-by-step:
1. Alice starts with 5 apples
2. She buys 3 more: 5 + 3 = 8 apples
3. She gives half to Bob: 8 ÷ 2 = 4 apples for Alice
4. Therefore, Alice has 4 apples"
```

**Why is CoT better?** By generating intermediate tokens, the model's self-attention mechanism has explicit text to ground its reasoning, making the final answer more likely to be correct.

---

## How Chain-of-Thought Works

### The Mechanism: Leveraging the Autoregressive Loop

Recall from `02-auto-regressive-loop.md`: Each token becomes context for the next token (step T+1 depends on step T).

Chain-of-Thought exploits this by inserting intermediate reasoning tokens into the sequence.

**Standard Generation (No CoT):**
```
Question → [Model] → Final Answer
"How many apples?" → [Model] → "4"
(Model jumps directly to conclusion)
```

**Chain-of-Thought Generation:**
```
Question → [Model] → Reasoning Step 1 → Reasoning Step 2 → ... → Final Answer
"How many apples?" → "Alice starts with 5" → "Buys 3 more = 8" → "Gives half away" → "Alice has 4"
                     ↑                        ↑                  ↑                  ↑
                  These tokens become context for each subsequent prediction
```

Each reasoning step becomes input for the next prediction, allowing the model to build on previous logic.

### Why This Works at a Technical Level

**Self-Attention Advantage:** When the model generates intermediate reasoning tokens, the Transformer's self-attention mechanism can heavily weight these newly-generated, logically coherent tokens when predicting the final answer.

**Explicit Context:** Instead of trying to solve the problem implicitly in the probability distribution, the model has explicit text it generated demonstrating the logic.

**Error Surface:** Writing out steps makes errors more visible and correctable. A wrong step is obvious; a probabilistic blend is invisible.

---

## Different Reasoning Approaches

### 1. Chain-of-Thought (CoT) - Visible Reasoning

**What it does:** Model generates intermediate steps as visible text.

```
System: "Let's work through this step-by-step."

User: "If a train travels 60 mph for 3 hours, how far does it go?"

Model Output:
"Let me break this down:
- Speed = 60 mph
- Time = 3 hours
- Distance = Speed × Time
- Distance = 60 × 3 = 180 miles

The train travels 180 miles."
```

**Pros:**
- Transparent (user sees the reasoning)
- Easy to debug (where did it go wrong?)
- Works well for simple-to-moderate problems

**Cons:**
- Consumes more tokens (slower generation)
- Intermediate steps might contain hallucinations
- User might follow flawed reasoning

**Use Case:** Educational contexts, explanation-required tasks, debugging

---

### 2. Tree-of-Thought (ToT) - Explorer Reasoning

**What it does:** Model generates multiple reasoning paths, explores them, and picks the best.

```
Question: "Best strategy to win chess?"

Model generates Branch 1: "Control center, then attack flanks"
                Branch 2: "Defend king first, then counterattack"
                Branch 3: "Focus on piece development from opening"

Model evaluates each branch:
- Branch 1: score = 0.62
- Branch 2: score = 0.58
- Branch 3: score = 0.72 ✓

Returns: "Focus on piece development from opening" (highest score)
```

**Pros:**
- Explores multiple possibilities before committing
- Can self-correct by comparing branches
- Better for complex problems with many branches

**Cons:**
- Expensive (N times more inference)
- Each branch can still hallucinate
- Slows generation significantly

**Use Case:** Complex reasoning, code generation, strategic planning

---

### 3. Hidden Reasoning / Native Thinking - Invisible Scratchpad

**What it does:** Model thinks in hidden `<thinking>` tags, only outputs final answer.

```
System: "Use <thinking> tags to reason, then provide your answer."

User: "What's 47 × 23?"

Model Generation:
<thinking>
47 × 23
= 47 × (20 + 3)
= 47 × 20 + 47 × 3
= 940 + 141
= 1081
</thinking>

**Answer: 1081**

User sees: Only "**Answer: 1081**"
Model used thinking tokens internally, user doesn't see the scratchpad
```

**Pros:**
- Retains reasoning benefits without token bloat
- Hidden flaws don't confuse users
- Better context window efficiency
- Cleaner final output

**Cons:**
- Can't debug if answer is wrong (reasoning is hidden)
- Model might skip reasoning if not careful
- Requires careful prompt engineering

**Use Case:** Production systems, where speed and clean output matter more than transparency

---

### 4. Self-Refinement / Recursive Reasoning

**What it does:** Model generates an answer, then iteratively improves itself.

```
Iteration 1:
Input: "Write a Python function to sort a list"
Output: "def sort(lst): return sorted(lst)"
Self-critique: "This is too simple, doesn't show algorithm details"

Iteration 2:
Revised: "def sort(lst):
    for i in range(len(lst)):
        for j in range(i+1, len(lst)):
            if lst[j] < lst[i]:
                lst[i], lst[j] = lst[j], lst[i]
    return lst"
Self-critique: "Better! Shows bubble sort, but should add comments"

Iteration 3:
Revised with comments, explanations, complexity analysis...
```

**Pros:**
- Iteratively higher quality
- Model can self-correct errors
- Produces more polished outputs

**Cons:**
- Expensive (multiple iterations)
- Might stop iterating prematurely
- Could spiral into endless refinement

**Use Case:** Code generation, content creation, high-stakes analysis

---

## Connecting to Previous Concepts

Reasoning techniques work *with* the other tools from above:

```
Input → RAG Grounding → CoT Reasoning → Constrained Decoding → Validation

1. RAG provides factual context
2. Chain-of-Thought forces logical steps
3. Constrained decoding ensures structural correctness
4. Validation layer catches remaining errors
```

**Example - Medical Diagnosis:**
```
1. RAG retrieves: Patient has fever + headache + neck stiffness
2. CoT: "These symptoms could indicate: (a) meningitis, (b) flu, (c) migraine.
         Meningitis typically shows all three. Flu rarely shows neck stiffness.
         Most likely: meningitis. Need spinal tap to confirm."
3. Constrained Decoding: {"diagnosis": "meningitis", "confidence": 0.92, 
                          "next_test": "spinal_tap"}
4. Validation: Checks diagnosis against retrieved medical guidelines
```

---

## Vulnerabilities of Reasoning

Despite its power, structured reasoning has critical failure modes:

### 1. The Logical Cascade

If the model generates a wrong intermediate step and fails to self-correct, the error compounds.

```
Question: "Is 9 a prime number?"

Bad Path:
Step 1: "9 is divisible by: 1 and 9 only" ← WRONG (also divisible by 3)
Step 2: "Therefore, 9 is prime" ← Builds on wrong step
Step 3: "Prime numbers are 2, 3, 5, 7, 9, 11..." ← Propagates error

The model committed to the error and built incorrect logic around it.
```

Reasoning amplifies mistakes rather than fixing them.

---

### 2. Hallucinated Justifications

The model might generate plausible-sounding intermediate steps that are completely false.

```
Question: "Why do birds fly south?"

Hallucinated CoT:
"Step 1: Magnetic fields pull birds toward the equator
Step 2: The equator has more food sources
Step 3: Therefore birds fly south

Conclusion: Birds fly south because of magnetic field attraction and food 
availability in equatorial regions"

(Sounds logical but "magnetic fields pull birds" is oversimplified/false)
```

---

### 3. Context Window Exhaustion

Reasoning generates many tokens. In multi-turn conversations, this explodes context usage.

**Example:**
```
Turn 1: User asks complex question
        Model generates 2,000 reasoning tokens
        Final answer: 100 tokens
        Context used: 2,100 tokens

Turn 2: User asks follow-up
        Context already at ~6,000 tokens (after 3+ reasoning turns)
        Only 2,000 tokens left in 8K context window
        Model is now constrained
```

---

## Mitigation Strategies

### 1. Ephemeral Scratchpads (Standard Approach)

Use reasoning tokens only for the current turn, then discard them.

```
Multi-turn Conversation:

Turn 1: User asks "What's 47 × 23?"
        Model internally reasons: [generates 500 tokens]
        Output to context: Only "1081"

Turn 2: User asks follow-up
        Model context includes: Q1 + "1081" (not the 500 reasoning tokens)
        Available for Turn 2 reasoning: More tokens
```

**Pro:** Efficient context usage  
**Con:** Model forgets *how* it solved Turn 1, might retry same flawed approaches

---

### 2. State Summarization (Advanced)

Compress reasoning into a summary and keep that in context.

```
Turn 1: Model reasons (500 tokens): "47 × 23 = (40+7) × 23 = ..."
        Summarize: "Computed via distributive property"
        Output: "1081"

Turn 2: Context includes brief summary, not full reasoning
        Model can reference: "Earlier I used distributive property"
        Prevents repeating same mistakes
```

**Pro:** Retains learning without token bloat  
**Con:** Summarization itself requires inference (costs compute)

---

### 3. Selective Reasoning

Only apply reasoning to complex questions, use direct answers for simple ones.

```
Question Classification:
- "What is 2+2?" → Simple, direct answer: "4"
- "Explain quantum entanglement" → Complex, use CoT/ToT
- "Write merge sort algorithm" → Complex, use CoT + code constraints
```

**Pro:** Saves tokens where they're not needed  
**Con:** Requires a classifier to determine complexity

---

### 4. Constrained Reasoning Formats

Enforce specific reasoning templates to avoid hallucinations.

```
Constrained Format:
"Format your reasoning as:
FACTS: [List only retrievable facts]
LOGIC: [Sound logical rules only]
CONCLUSION: [Based on facts + logic]"

This prevents the model from inventing facts in reasoning steps.
```

---

## When to Use Reasoning

**Use Chain-of-Thought when:**
✅ Problem requires multiple logical steps
✅ Transparency is important (user needs to understand why)
✅ You have compute budget for extra tokens
✅ Task is complex (math, code, analysis, strategy)
✅ Accuracy matters more than speed

**Use Direct Answers when:**
❌ Problem is simple (classification, factual lookup)
❌ Latency is critical
❌ You have limited token budget
❌ Context window is already large (prior messages consumed space)
❌ Task is straightforward ("What's the capital of France?")

**Use Hidden Reasoning when:**
✅ You want CoT benefits without user-facing reasoning
✅ Your application needs clean, concise outputs
✅ You balance both accuracy and presentation

---

## Performance Impact

**Accuracy Improvement:**
- Simple tasks: +0-5% (reasoning might not help or could hurt)
- Medium tasks: +15-40% (reasoning structure helps)
- Complex tasks: +40-80% (reasoning crucial for multi-step problems)

**Token Cost:**
- Without CoT: Average ~100 output tokens
- With CoT: Average ~500 reasoning tokens + final answer
- Cost multiplier: ~5-6x more tokens generated

**Trade-off:** Better accuracy, higher latency and cost

---

## Key Takeaway

Reasoning isn't about making LLMs into logic engines. It's about exploiting the autoregressive architecture to force intermediate steps that better ground the final answer.

But reasoning remains probabilistic and fallible. Chain-of-Thought can amplify errors just as easily as it amplifies correctness.

**The most robust systems combine:**
1. **RAG** for factual grounding
2. **Structured Reasoning** for complex logic
3. **Constrained Decoding** for output format
4. **Validation Layers** for fact-checking

Together, these create LLM systems that are accurate, explainable, and reliable.

---

## Related Topics

**Previous:** [`06-knowledge-grounding-and-rag.md`](06-knowledge-grounding-and-rag.md) - Adding real knowledge  

**Also Explore:**
- [`05-constrained-output.md`](05-constrained-output.md) - Enforcing output structure
- [`04-token-error-propagation.md`](04-token-error-propagation.md) - Understanding error propagation
- [`02-auto-regressive-loop.md`](02-auto-regressive-loop.md) - How generation works
- [`03-token-sampling.md`](03-token-sampling.md) - Understanding sampling parameters

**Key Concepts:** Chain-of-Thought (CoT), Tree-of-Thought (ToT), Hidden Reasoning, Self-Refinement, Scratchpad, Context Window, Intermediate Reasoning Steps, Autoregressive Loop
