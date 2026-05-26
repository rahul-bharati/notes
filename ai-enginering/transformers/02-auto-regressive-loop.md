## What is the Autoregressive Loop?

The Autoregressive Loop is the mechanism that LLMs use to generate text. If a Transformer is the "brain" that understands language, the autoregressive loop is the "mouth" that speaks one word at a time.

**Breaking Down the Term:**
- **Auto** = self
- **Regressive** = predicting based on past values
- So an autoregressive model predicts the next word based purely on all the words it has already generated

When you prompt an LLM with "The sky is", it doesn't just output "blue" and stop. Instead, it predicts one word at a time in a continuous loop, constantly using its own previous outputs as context for the next prediction.

## How the Autoregressive Loop Works

Here's the step-by-step process:

**1. The Forward Pass**
- You input a prompt: "The sky is"
- The model converts this into embeddings and runs the entire sequence through all the Transformer layers
- This produces what the model "understands" about your prompt

**2. The Probability Distribution**
- The model outputs logits—raw prediction scores—that get converted into a probability distribution
- This is essentially a list of probabilities for every word in its vocabulary. Example: {blue: 85%, cloudy: 10%, dark: 4%, pizza: 0.0001%}
- These probabilities represent how likely each word is to come next, based on everything the model learned during training

**3. The Sampling Phase**
- Now the model must choose which word to generate. It has several strategies:
  - **Greedy decoding** (low temperature): Pick the highest probability word (blue)
  - **Temperature-based sampling** (high temperature): Roll the dice and pick probabilistically (might choose "cloudy" even though it's less likely)
  - **Beam search**: Keep track of multiple possible paths and pick the best overall sequence
- Temperature is a hyperparameter that controls randomness: lower = more predictable, higher = more creative

**4. The Feedback Loop (The Critical Step)**
- The selected word (blue) is appended to your original prompt
- New sequence: "The sky is blue"

**5. Repeat Until Completion**
- The model feeds this longer sequence ("The sky is blue") back through the entire Transformer
- It generates a new probability distribution and samples the next word again
- This repeats until the model generates an [EOS] token (End-Of-Sequence) or reaches a token limit

## Why This Matters: Key Implications

Understanding the autoregressive loop reveals why LLMs have certain limitations and why they behave the way they do.

**The Compute Cost Problem (O(N²) Complexity)**
Every time the model generates one new word, it must recalculate the mathematical weights for all previous words through the entire Transformer stack. This is because the self-attention mechanism compares each token to every other token.

Example: Generating a 1,000-word response means:
- Iteration 1: Process 1 word
- Iteration 2: Process 2 words
- Iteration 3: Process 3 words
- ... all the way to...
- Iteration 1,000: Process 1,000 words

This quadratic growth explains why:
- Text generation is much slower than understanding text (the initial forward pass)
- Long responses take exponentially longer to generate
- Even with GPUs (specialized processors for AI), long outputs are computationally expensive

**The Compounding Error Problem (Hallucinations)**
Here's the critical vulnerability: the model treats its own generated token as ground truth for the next iteration.

If the model makes a mistake at step 5 and outputs a wrong or made-up word, that hallucinated word becomes the undeniable input for step 6. The model doesn't know it hallucinated—it just sees that word as context.

**Real Example:**
- You ask: "What is the capital of France?"
- Model correctly predicts: "The capital of France is"
- Through bad sampling, it generates "Germany" (wrong)
- Now the model sees: "The capital of France is Germany"
- Step 6: The model might predict "is a country in Europe"
- Step 7: It gets progressively more confident in its fabricated narrative

This is why hallucinations propagate and compound—one probabilistic mistake can derail entire response chains. Once the feedback loop starts spinning with an error, it's self-reinforcing.

## Practical Implications for AI Systems

**Why This Matters for Production Systems:**
- **Latency**: Real-time applications can't use autoregressive generation for long responses. Streaming helps by showing tokens as they're generated rather than waiting for the full response.
- **Reliability**: LLMs are non-deterministic (same prompt can produce different outputs). You can't rely on them for mission-critical tasks without additional verification layers.
- **Context Length Limits**: The longer your prompt (context window), the slower generation becomes. This is why models have token limits (4K, 8K, 128K, etc.).
- **Token Efficiency**: Every token costs compute time during generation. This is why techniques like prompt engineering (being concise) matter for both cost and speed.

**Common Optimization Techniques:**
- **Caching**: Store computed attention weights from early tokens so they don't get recalculated
- **Speculative Decoding**: Predict multiple tokens at once and verify in parallel
- **Temperature Tuning**: Balance between quality (low temperature) and creativity/speed (high temperature)

## Next: Understanding Error Propagation

Now that you understand the mechanics of token sampling, the natural next question is: **What happens when sampling goes wrong?**

See `04-token-error-propagation.md` for a deep dive into how a single bad token can cascade into hallucinations and completely derail LLM outputs.

---

## Related Topics

**Previous:** [`01-introduction-to-transformers.md`](01-introduction-to-transformers.md) - What is a Transformer?  
**Next:** [`04-token-error-propagation.md`](04-token-error-propagation.md) - How errors cascade

**Also Explore:**
- [`03-token-sampling.md`](03-token-sampling.md) - How sampling works
- [`05-constrained-output.md`](05-constrained-output.md) - Preventing invalid outputs
- [`06-knowledge-grounding-and-rag.md`](06-knowledge-grounding-and-rag.md) - Adding real knowledge
- [`07-chain-of-thought-reasoning.md`](07-chain-of-thought-reasoning.md) - Making LLMs reason

**Key Concepts:** Autoregressive Loop, Forward Pass, Logits, EOS Token, Non-deterministic
