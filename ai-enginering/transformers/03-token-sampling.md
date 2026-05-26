## Token Sampling

In the autoregressive loop, the model generates a probability distribution for every word in its vocabulary. Token sampling is the mathematical method that transforms this massive list of probabilities into a single selected word.

**Why Sampling Matters:**
If a model always picked the #1 most probable word, it would be:
- Highly repetitive and robotic
- Completely predictable and boring
- Incapable of creativity or variety

To make AI sound natural, creative, or strictly logical depending on the task, engineers use different sampling algorithms that introduce controlled randomness while maintaining quality.

## Common Token Sampling Strategies

| **Method** | **How It Works** | **Pros** | **Cons** | **Best For** |
|---|---|---|---|---|
| **Greedy Decoding** | Always pick the single highest probability token (100% deterministic) | Fast, predictable, logically sound | Very prone to repetitive loops ("I am, I am, I am"). No creativity. | Code generation, math problems, strict data extraction |
| **Temperature** | Adjusts the probability curve before sampling. Low temp (<1.0) sharpens the curve; high temp (>1.0) flattens it | Fine-grained control of creativity vs. logic | High temperatures can cause completely irrelevant words (hallucinations) | Creative writing with high temp; factual Q&A with low temp |
| **Top-K Sampling** | Keep only the top K highest-probability tokens and discard the rest before sampling | Prevents gibberish from very low-probability words | Static K is rigid. Sometimes 10+ options are good; sometimes only 1 | General text generation, often combined with temperature |
| **Top-P (Nucleus Sampling)** | Add up probabilities from highest to lowest until reaching a target percentage P (e.g., 90%), discard the rest | Highly dynamic. Pool shrinks when confident, expands when uncertain | Slightly more computationally expensive than Top-K | Current industry standard for conversational AI and chatbots |

## Deep Dive: Each Sampling Method

### 1. Greedy Decoding (Argmax Sampling)

**What it does:** Pick the token with the highest probability every single time, no randomness involved.

**Example:**
```
Probabilities: {the: 0.45, a: 0.30, an: 0.15, every: 0.10}
Result: Always picks "the" (45%)
```

**Pros:**
- Deterministic and predictable
- Fast (no randomness calculation)
- Good for logic-based tasks

**Cons:**
- Creates repetitive loops—models get stuck saying the same phrases
- No diversity or creativity
- Often produces lower-quality outputs than other methods

**Use Case:** Code generation, math word problems, extracting structured data

---

### 2. Temperature

**What it does:** Scales the probability distribution before sampling. Think of it as adjusting how "confident" or "bold" the model should be.

- **Low Temperature** (< 1.0): Makes confident tokens even more confident. Sharpens the probability peaks.
- **High Temperature** (> 1.0): Makes all tokens more equal. Flattens the probability distribution.
- **Temperature = 1.0**: No change to the original probabilities

**Visual Example:**

```
Original probabilities: {the: 0.45, a: 0.30, an: 0.15, every: 0.10}

Low Temperature (0.3):  {the: 0.68, a: 0.20, an: 0.08, every: 0.04}
                         (top choice even more likely)

High Temperature (1.5): {the: 0.35, a: 0.32, an: 0.19, every: 0.14}
                         (more balanced, more options viable)
```

**Pros:**
- Simple slider for controlling randomness
- Intuitive mental model

**Cons:**
- Too much randomness (high temp) = hallucinations and nonsense
- Can be unpredictable across different vocabularies

**Use Case:** 
- Low temperature (0.3-0.7): Factual Q&A, code, summarization
- High temperature (1.0+): Brainstorming, creative writing, dialogue

---

### 3. Top-K Sampling

**What it does:** Only consider the K most probable tokens, delete everything else, then sample from that reduced pool.

**Example with K=5:**

```
All probabilities: {the: 0.45, a: 0.30, an: 0.15, every: 0.10, ...999 other words with tiny probabilities}

After Top-K filtering (K=5):
Keep: {the: 0.45, a: 0.30, an: 0.15, every: 0.10, some: 0.05}
Discard: The remaining 999 words

Sample from: these 5 tokens only
```

**Pros:**
- Simple to understand
- Prevents obvious gibberish (words with 0.00001% probability)
- Works well with temperature

**Cons:**
- Rigidity: K=40 might include garbage in one context but exclude good options in another
- Requires manual tuning for each use case

**Use Case:** General-purpose text generation, especially when combined with temperature

---

### 4. Top-P (Nucleus Sampling)

**What it does:** Instead of a fixed count, keep tokens until their cumulative probability reaches P (usually 90%). This creates a dynamic pool that shrinks when the model is confident.

**Example with P=0.90:**

```
Sorted by probability: {the: 0.45, a: 0.30, an: 0.15, every: 0.05, ...}

Cumulative probability:
- the: 0.45 total (running total)
- the + a: 0.75 total
- the + a + an: 0.90 total ← Reaches 90%, STOP HERE

Keep: {the: 0.45, a: 0.30, an: 0.15}
Discard: {every: 0.05, ...} (they would push cumulative over 0.90)

Sample from: these 3 tokens only
```

**Pros:**
- Smart and adaptive. Pool grows/shrinks based on model confidence
- Industry standard for production chatbots and conversational AI
- Works well across different contexts

**Cons:**
- Slightly more computation than Top-K (need to calculate cumulative probabilities)
- Still requires tuning P (0.9 vs 0.95)

**Use Case:** Chatbots, conversational AI, general-purpose text generation

---

## Combining Sampling Methods

Modern AI systems rarely use just one sampling method. They're often stacked together for better results.

**Common Combinations:**

1. **Top-P + Temperature** (most common in production)
   - First: Top-P creates a safe pool of reasonable tokens (e.g., P=0.90)
   - Then: Temperature adjusts the probability curve within that pool (e.g., temperature=0.7)
   - Result: Safe + creative

2. **Top-K + Top-P**
   - Set a hard ceiling with Top-K (max 40 tokens)
   - Then apply Top-P dynamically within that ceiling
   - Result: Prevents both gibberish and being too creative

3. **Greedy + Top-P**
   - Use Top-P to create a safe pool
   - Then greedily pick the best from that pool
   - Result: Deterministic but diverse

**Real Example from ChatGPT-like APIs:**
```
{
  "temperature": 0.7,
  "top_p": 0.9,
  "top_k": 40,
  "max_tokens": 2000
}
```

This means: "Keep probabilities in the top 90% pool, but never consider more than 40 tokens. Then adjust their relative weights using temperature 0.7 before sampling. Generate up to 2,000 tokens."

## Practical Implications

**For Reliability:**
- Low temperature + Top-P = Consistent, factual outputs
- Use for: Customer support bots, data extraction, code generation

**For Creativity:**
- High temperature + Top-P = Diverse, creative outputs
- Use for: Content writing, brainstorming, dialogue

**For Speed:**
- Greedy decoding = Fastest (no randomness calculation)
- Top-K = Fast (fixed computation)
- Top-P = Slightly slower (cumulative calculation)
- Use for: Real-time applications, streaming responses

**Balancing Act:**
The art of prompt engineering isn't just about the prompt—it's also about tuning these sampling parameters to match your use case. A parameter that works for customer support will fail for creative writing, and vice versa.

---

## Next: Understanding Error Propagation

Now that you understand the mechanics of token sampling, the natural next question is: **What happens when sampling goes wrong?**

See `04-token-error-propagation.md` for a deep dive into how a single bad token can cascade into hallucinations and completely derail LLM outputs.

---

## Related Topics

**Previous:** [`02-auto-regressive-loop.md`](02-auto-regressive-loop.md) - How text is generated  
**Next:** [`04-token-error-propagation.md`](04-token-error-propagation.md) - How errors cascade

**Also Explore:**
- [`05-constrained-output.md`](05-constrained-output.md) - Preventing invalid outputs
- [`06-knowledge-grounding-and-rag.md`](06-knowledge-grounding-and-rag.md) - Adding real knowledge
- [`07-chain-of-thought-reasoning.md`](07-chain-of-thought-reasoning.md) - Making LLMs reason

**Key Concepts:** Temperature, Top-K, Top-P (Nucleus Sampling), Greedy Decoding, Probability Distribution, Hyperparameter
