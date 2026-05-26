# AI Engineering Glossary

A comprehensive guide to terminology used throughout the AI Engineering documentation, with a focus on Large Language Models and Transformers.

---

## A

### **Attention Weights**
Numerical values (typically 0-1) that indicate how much a token should "focus on" or consider other tokens when making predictions. Calculated by the self-attention mechanism in Transformers.

### **Autoregressive Loop**
The generation mechanism where each token (word) is predicted based on all previously generated tokens. The output of step T becomes the input for step T+1, enabling sequential text generation but also allowing errors to propagate.

---

## B

### **Beam Search**
A decoding strategy that maintains multiple possible generation paths simultaneously and selects the highest-probability overall sequence. More robust than greedy decoding but slower than sampling.

### **BPE (Byte Pair Encoding)**
A tokenization technique that breaks text into subword units, balancing between character-level and word-level processing. Common in transformer models.

---

## C

### **Chain-of-Thought (CoT)**
A prompting technique that asks an LLM to generate intermediate reasoning steps before providing a final answer, improving accuracy on complex tasks like math and logic.

### **Constrained Decoding**
A technique that physically restricts which tokens can be generated at each step using a Finite State Machine (FSM), ensuring output matches a predefined schema (JSON, grammar, regex, etc.).

### **Context Window**
The maximum number of tokens an LLM can consider at once. Typical values: 4K, 8K, 32K, 128K, 200K tokens. Larger windows allow processing longer documents but increase computational cost.

### **Cumulative Probability**
In Top-P sampling, the running sum of token probabilities during selection. Top-P keeps tokens until cumulative probability reaches a threshold (e.g., 90%).

---

## D

### **Defensive Hallucination**
When an LLM generates false information to justify or maintain coherence with a previous incorrect token, attempting to "defend" the error logically.

### **Deterministic**
Producing the same output given the same input, guaranteed. LLMs are non-deterministic due to probabilistic sampling; deterministic outputs require methods like greedy decoding or constrained decoding.

---

## E

### **Embedding**
A numerical vector (array of numbers) representing the meaning of a word or token. Similar concepts produce similar embeddings. Used in Transformers and for semantic similarity searches in RAG.

### **Encoder**
The part of a Transformer that reads input and produces a rich mathematical representation. Used in seq2seq models; many modern LLMs (like GPT) use only a Decoder.

### **EOS Token (End-Of-Sequence)**
A special token that signals the end of a generated sequence, causing the autoregressive loop to stop generating new tokens.

---

## F

### **Feed-Forward Network**
A standard neural network layer that processes information after the self-attention mechanism. Typically includes fully-connected layers with non-linearities. Applied individually to each token.

### **Finite State Machine (FSM)**
An automaton that transitions between states based on inputs. In constrained decoding, the FSM enforces which tokens are valid at each step by tracking the generation state.

### **Fine-tuning**
The process of training an already-trained LLM on new, domain-specific data to adapt it to specific tasks or styles. Requires GPU compute and creates permanent weight changes.

---

## G

### **Grounding**
The practice of injecting factual information or context into an LLM's prompt before generation, ensuring the model has access to relevant facts and reducing hallucinations.

### **Greedy Decoding**
A token selection strategy that always picks the highest-probability token at each step. Deterministic but prone to repetitive output.

---

## H

### **Hallucination**
When an LLM generates false, fabricated, or made-up information with confidence. Common in out-of-distribution questions or when the model lacks relevant knowledge.

### **Hyperparameter**
A configuration value set before training/generation that controls model behavior. Examples: temperature, top-k, top-p, learning rate.

---

## I

### **Inference**
The process of running a trained LLM to generate text. Includes prompt processing, token sampling, and output generation. "Inference cost" refers to computational expense of running the model.

---

## J

### **JSON Schema**
A formal specification for describing the structure of JSON data. Used in constrained decoding to ensure LLM outputs match a specific JSON format.

---

## K

### **Knowledge Cutoff**
The date at which an LLM's training data ends. The model has no knowledge of events or information after this date, leading to hallucinations on "future" questions.

### **Knowledge Graph**
A structured database representing entities (things) and their relationships. Used for grounding to provide precise, factual information to LLMs.

---

## L

### **Large Language Model (LLM)**
A transformer-based neural network trained on vast amounts of text, capable of understanding and generating human language. Examples: GPT-4, Claude, Llama.

### **Latency**
The time delay between input and output. Lower latency is preferred for real-time applications. Constrained decoding and RAG add latency due to their overhead.

### **Logits**
Raw, unnormalized output scores from a neural network before applying softmax. The logits are converted to probabilities to create a probability distribution for token selection.

### **Lost in the Middle Phenomenon**
The observation that LLM attention mechanisms weight tokens at the beginning and end of context highly, while ignoring tokens in the middle of long contexts (U-shaped attention curve).

---

## M

### **Masking (in Constrained Decoding)**
The process of setting invalid token probabilities to 0%, forcing the model to select only from valid options. The FSM masks tokens that violate the schema.

### **Metadata Filtering**
Adding structured information (source, version, date, category) to data chunks to enable filtering before retrieval, ensuring only relevant/current information is used.

---

## N

### **Neural Network**
A computational model inspired by biological neurons, consisting of layers of interconnected nodes. The core architecture enabling deep learning and LLMs.

### **Non-deterministic**
Producing potentially different outputs given the same input, due to randomness. LLMs are non-deterministic because token sampling introduces randomness.

### **Nucleus Sampling (Top-P)**
A dynamic sampling strategy that selects from tokens whose cumulative probability reaches a threshold (e.g., 90%). More adaptive than Top-K because the pool size adjusts based on confidence.

---

## O

### **O(N²) Complexity**
"Big O" notation describing computational cost. Each token generation requires O(N²) operations in Transformers because self-attention compares each token to all others. Makes long sequences expensive.

---

## P

### **Pattern Hijacking**
When an LLM gets "locked" into a high-probability pattern from training data despite instructions to do something different. Example: Math problem follows Celsius-to-Fahrenheit formula incorrectly.

### **Positional Encoding**
Special numerical values added to each token's embedding that indicate its position in the sequence. Enables the Transformer to understand word order despite processing all tokens simultaneously.

### **Probabilistic**
Involving probability or randomness. LLMs are probabilistic systems; they compute probability distributions over tokens rather than deterministic rules.

### **Prompt Engineering**
The art and science of crafting inputs to LLMs to elicit desired behavior. Includes choosing phrasing, providing examples (few-shot), adding constraints, and using reasoning techniques.

---

## Q

### **Query Embedding**
In RAG systems, the vector representation of a user's question, used to search for similar document chunks in the vector database using similarity search.

---

## R

### **RAG (Retrieval-Augmented Generation)**
A system architecture that combines a retrieval component (vector database search) with a generative LLM. Retrieval happens first; retrieved documents ground the LLM's generation.

### **Reranking**
A second-pass ranking of retrieved documents, applying a more sophisticated scoring function after initial retrieval. Improves quality of grounded information and addresses "Lost in the Middle" issues.

---

## S

### **Sampling**
The process of selecting a token from a probability distribution. Different sampling methods (temperature, Top-K, Top-P) produce different trade-offs between quality and diversity.

### **Self-Attention**
A mechanism where each token attends to (compares with) all other tokens in a sequence to produce a context-aware representation. The core innovation in Transformers.

### **Self-Refinement**
A technique where an LLM generates an answer, then iteratively improves it by self-critique and revision, leading to higher-quality outputs.

### **Semantic Chunking**
Breaking documents into logical units (sections, paragraphs) based on meaning, rather than arbitrary character counts. Preserves context within each chunk.

### **Semantic Search**
Searching for documents/chunks based on meaning similarity using embeddings, rather than keyword matching. Powered by vector database similarity.

### **Softmax**
A function that converts raw logits into a probability distribution, ensuring all outputs sum to 1. Applied before token sampling.

---

## T

### **Task Drift**
When a single missampled token causes the LLM to interpret the task differently. Example: Sampling "function" instead of "def" causes Python code generation to become JavaScript.

### **Temperature**
A hyperparameter (typically 0-2) that controls randomness in sampling. Lower values sharpen probabilities (more predictable), higher values flatten them (more random/creative).

### **Token**
The basic unit of text processed by LLMs, typically a word or subword piece. Models generate text one token at a time in the autoregressive loop.

### **Tokenization**
The process of breaking text into tokens. Affects both model efficiency and ability to represent meaning. Common methods: byte-pair encoding, character-level, word-level.

### **Top-K Sampling**
A sampling strategy that keeps only the K highest-probability tokens and discards the rest. Simple but rigid; K must be tuned per task.

### **Top-P (Nucleus Sampling)**
A sampling strategy that dynamically selects tokens whose cumulative probability reaches P (e.g., 0.9). More adaptive than Top-K, industry standard for production.

### **Transformer Block**
A complete Transformer unit containing self-attention and feed-forward layers. Modern LLMs stack dozens (or hundreds) of these blocks.

### **Transformer**
A neural network architecture based on self-attention, enabling parallel processing of sequences and efficient scaling. The foundation of modern LLMs.

### **Tree-of-Thought (ToT)**
A reasoning technique that explores multiple reasoning paths simultaneously, evaluates them, and selects the best, improving accuracy on complex problems.

---

## U

### **U-Shaped Attention Curve**
The phenomenon that Transformer attention mechanisms weight the beginning and end of sequences more heavily than the middle. Explained by positional embeddings and model architecture.

---

## V

### **Vector**
An array of numbers representing a data point. Embeddings are vectors in high-dimensional space where semantic similarity correlates with geometric distance.

### **Vector Database**
A specialized database optimized for storing and searching high-dimensional vectors. Enables fast semantic search for RAG systems. Examples: Pinecone, Milvus, Weaviate.

---

## W

### **Weight**
A learnable parameter in a neural network. Determined during training; frozen during inference. Transformer models have billions of weights.

---

## Z

### **Zero-Shot**
Using an LLM to solve a problem with no task-specific examples or training, relying on the model's general knowledge. Often produces worse results than few-shot or fine-tuning.

---

## Mathematical/Technical Symbols

| **Symbol** | **Meaning** | **Context** |
|---|---|---|
| O(N²) | Complexity notation | Transformer attention complexity |
| P (in Top-P) | Cumulative probability threshold | Top-P sampling; typically 0.85-0.95 |
| T (in step T) | Time step or token position | Autoregressive loop notation |
| τ (tau) | Temperature parameter | Sampling temperature |
| σ (softmax) | Softmax function | Converting logits to probabilities |

---

## Related Resources

- **Full Learning Path:** See [transformers/README.md](transformers/README.md)
- **Transformer Basics:** [transformers/01-introduction-to-transformers.md](transformers/01-introduction-to-transformers.md)
- **Advanced Techniques:** ([transformers/04-token-error-propagation.md](transformers/04-token-error-propagation.md) through [transformers/07-chain-of-thought-reasoning.md](transformers/07-chain-of-thought-reasoning.md))

---

## Quick Reference by Category

### **Architecture**
Transformer, Encoder, Decoder, Self-Attention, Embedding, Positional Encoding, Feed-Forward Network, Attention Weights

### **Generation**
Autoregressive Loop, Token, Tokenization, Logits, EOS Token, BPE

### **Sampling**
Temperature, Top-K, Top-P, Greedy Decoding, Beam Search, Softmax, Probability Distribution

### **Quality Control**
Constrained Decoding, FSM, JSON Schema, Masking

### **Knowledge**
RAG, Grounding, Vector Database, Embedding, Knowledge Graph, Semantic Search, Semantic Chunking, Reranking

### **Reasoning**
Chain-of-Thought, Tree-of-Thought, Self-Refinement

### **Limitations**
Hallucination, Knowledge Cutoff, Task Drift, Pattern Hijacking, Defensive Hallucination

### **Performance**
Latency, Context Window, O(N²) Complexity, Inference

### **Training**
Fine-tuning, Weight, Hyperparameter, Neural Network

---

**Glossary Last Updated:** May 27, 2026  
**Coverage:** Large Language Models, Transformers, Retrieval-Augmented Generation, Prompt Engineering

For corrections or additions, refer to the documentation files in the transformers/ folder.

