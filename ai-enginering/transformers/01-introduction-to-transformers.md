## What is a Transformer?

A neural network architecture that helps computers understand and generate language. Introduced by Google in 2017 in "Attention Is All You Need," it's the foundation behind Large Language Models (LLMs) like ChatGPT and Claude.

**The Key Difference:**
- **Previous models**: Processed text sequentially (word by word, left to right). This was slow because they had to wait for each word before moving to the next.
- **Transformers**: Process all words at the same time and figure out how they relate to each other. This is much faster and more accurate.

## The Secret: Self-Attention Mechanism

The breakthrough that makes Transformers special is called the Self-Attention Mechanism. Think of it as the model asking: "Which words should I focus on to understand this word's meaning?"

For each word, the model calculates attention scores—simple numbers that show the importance of every other word relative to it.

**Real Example:** 
"I sat by the river **bank**." vs. "I deposited money at the **bank**."

The self-attention mechanism reads both sentences and assigns high attention scores to "river" in the first case and "money/deposited" in the second. This helps it understand that "bank" means different things depending on context.

## How Transformers Work

When you input text into a Transformer model, it goes through several stages:

**1. Tokenization and Embedding**
- Your text is split into tokens (words or word pieces like "ing" or "un")
- Each token becomes an embedding—a vector (a list of numbers) that captures what the word means and how it relates to other words
- Why? Neural networks work with numbers, not text

**2. Positional Encoding**
- Transformers read all tokens at once, not left to right. This creates a problem: how does it know word order?
- Solution: Add positional encodings—special numerical values attached to each token that indicate its position
- This ensures "The dog bit the man" is understood differently than "The man bit the dog"

**3. Self-Attention Layer**
- For each token, the model computes attention weights—percentages showing which other tokens are most relevant
- It's like asking: "Out of all the words here, which ones matter most to understand this word?"
- The result is a context-aware representation where each word now understands its surroundings

**4. Feed-Forward Network**
- After attention maps out relationships between words, the data passes through a feed-forward network—a standard neural network layer that processes and transforms this information
- Modern LLMs stack many Transformer blocks (these 4 steps repeated) on top of each other—sometimes 100+ layers deep

**Architecture Note:** The complete Transformer has an Encoder (reads and processes input) and a Decoder (generates output). Many modern models like GPT simplify this by using only the Decoder.

## Why Transformers Changed Everything

The big advantage of Transformers is parallelization—they process all words simultaneously instead of waiting for each word one by one.

**Why this matters:**
- **Speed**: You can train on multiple documents at once using multiple GPUs (graphics processors), making training 100x faster than older methods
- **Scale**: This speed allows models to learn from massive datasets (billions of words from the internet), which was impossible before
- **Results**: Larger models trained on more data = dramatically better AI capabilities

---

## Related Topics

**Next in Learning Path:** [`02-auto-regressive-loop.md`](02-auto-regressive-loop.md) - Understand how Transformers generate text one token at a time

**Also Explore:**
- [`03-token-sampling.md`](03-token-sampling.md) - How to control randomness in generation
- [`04-token-error-propagation.md`](04-token-error-propagation.md) - How errors cascade through generation
- [`05-constrained-output.md`](05-constrained-output.md) - How to force valid outputs

**Key Concepts:** Self-Attention, Embeddings, Transformer Blocks, Neural Networks, Large Language Models (LLMs)
