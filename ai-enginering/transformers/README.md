# AI Engineering: Transformers Learning Path

Welcome to the comprehensive guide on Transformer-based Large Language Models (LLMs). This learning path takes you from foundational concepts to production-ready techniques for building reliable AI systems.

---

## 📚 Table of Contents

### **Foundation**
1. **[01-introduction-to-transformers.md](01-introduction-to-transformers.md)**
   - What is a Transformer?
   - Self-Attention Mechanism
   - How Transformers work (4 stages)
   - Why Transformers revolutionized AI
   - **Concepts:** Neural Networks, Embeddings, Self-Attention, Transformer Blocks

### **Generation Mechanics**
2. **[02-auto-regressive-loop.md](02-auto-regressive-loop.md)**
   - How LLMs generate text one token at a time
   - The 5-step autoregressive process
   - Compute costs (O(N²) complexity)
   - Hallucination propagation
   - **Concepts:** Autoregressive Loop, Logits, Forward Pass, EOS Token

3. **[03-token-sampling.md](03-token-sampling.md)**
   - Token sampling strategies (Greedy, Temperature, Top-K, Top-P)
   - How to control creativity vs. logic
   - Combining sampling methods
   - Real API configuration examples
   - **Concepts:** Temperature, Top-K, Top-P (Nucleus Sampling), Probability Distribution, Hyperparameters

### **Understanding Problems**
4. **[04-token-error-propagation.md](04-token-error-propagation.md)**
   - How single bad tokens cascade into hallucinations
   - Task drift, logical cascades, pattern hijacking
   - Mitigation strategies for production systems
   - Real-world costs of error propagation
   - **Concepts:** Defensive Hallucination, Compounding Error, Probabilistic vs. Deterministic

### **Solutions & Techniques**
5. **[05-constrained-output.md](05-constrained-output.md)**
   - Using FSMs to force valid output
   - JSON Schema, Regex, Grammar constraints
   - Trade-offs: Syntax vs. Reasoning
   - Popular libraries (Outlines, Guidance, llama-cpp)
   - **Concepts:** Constrained Decoding, FSM, Finite State Machine, Masking, JSON Schema

6. **[06-knowledge-grounding-and-rag.md](06-knowledge-grounding-and-rag.md)**
   - Overcoming knowledge cutoff limitations
   - 4 grounding approaches (Manual, Live APIs, Knowledge Graphs, RAG)
   - Complete RAG pipeline (5 stages)
   - RAG vulnerabilities and mitigations
   - **Concepts:** RAG, Retrieval-Augmented Generation, Vector Database, Embeddings, Semantic Chunking

7. **[07-chain-of-thought-reasoning.md](07-chain-of-thought-reasoning.md)**
   - Making LLMs think step-by-step
   - Different reasoning approaches (CoT, ToT, Hidden Reasoning)
   - How reasoning amplifies both correctness and errors
   - Context window implications
   - **Concepts:** Chain-of-Thought (CoT), Tree-of-Thought (ToT), Reasoning Scratchpad

---

## 🎯 Learning Paths

### **For AI Beginners**
Start here and go sequentially:
1. Introduction → Autoregressive Loop → Token Sampling → Error Propagation → Solutions

### **For Engineers Building Systems**
Jump to practical sections:
- Token Sampling (03) → Constrained Output (05) → Knowledge Grounding (06)

### **For Researchers/Advanced Users**
Focus on depth:
- Error Propagation (04) → All Solutions → Reasoning (07)

### **For Production Systems**
Build reliability:
- Error Propagation (04) → Constrained Output (05) → Knowledge Grounding (06) → Reasoning (07)

---

## 🔑 Key Concepts Covered

**Core Architecture:**
- Transformers, Self-Attention, Embeddings, Positional Encoding

**Generation:**
- Autoregressive Loop, Logits, Token Sampling, Temperature, Top-K, Top-P

**Reliability:**
- Error Propagation, Hallucinations, Constrained Decoding, FSMs

**Knowledge & Reasoning:**
- RAG, Vector Databases, Grounding, Chain-of-Thought, Tree-of-Thought

**Production:**
- Latency, Context Windows, Cost Analysis, Verification Layers

---

## 🚀 Quick Reference

### **How to Control LLM Behavior**

| **Problem** | **Solution** | **Reference** |
|---|---|---|
| Random/unpredictable output | Use Temperature, Top-K, Top-P | [03-token-sampling.md](03-token-sampling.md) |
| Invalid output format | Constrained Decoding | [05-constrained-output.md](05-constrained-output.md) |
| Hallucinated facts | RAG / Knowledge Grounding | [06-knowledge-grounding-and-rag.md](06-knowledge-grounding-and-rag.md) |
| Poor reasoning | Chain-of-Thought | [07-chain-of-thought-reasoning.md](07-chain-of-thought-reasoning.md) |
| Cascading errors | Layered constraints + validation | [04-token-error-propagation.md](04-token-error-propagation.md) |

### **Performance Trade-Offs**

| **Technique** | **Improves** | **Cost** |
|---|---|---|
| Reasoning (CoT) | Accuracy +40-80% | 5-6x more tokens |
| Constrained Decoding | Format reliability 100% | ~10-15% latency overhead |
| RAG | Factual accuracy | Retrieval latency (~50-200ms) |
| Temperature Tuning | Creativity control | None (inference-time only) |

---

## 📖 How to Use These Docs

1. **Read sequentially** for a complete understanding of LLM architecture
2. **Use Table of Contents** to jump to specific topics
3. **Check "Related Topics"** at the end of each file for cross-references
4. **Refer to glossary** (in parent folder) for terminology definitions
5. **See key concepts** at the end of each file for quick review

---

## ⚙️ Technical Stack Referenced

Languages: Python (most examples)

**Key Libraries:**
- **Sampling:** Transformers library, vLLM
- **Constraints:** Outlines, Guidance, llama-cpp, Guardrails
- **RAG:** LangChain, Llama-Index, Pinecone, Milvus, Weaviate
- **APIs:** OpenAI, Anthropic, Together AI

**Databases:**
- Pinecone, Milvus, Weaviate, FAISS (Vector databases)
- PostgreSQL + pgvector (Traditional DB with vector support)

---

## 🎓 Next Steps

After completing this learning path, explore:
- **Fine-tuning:** Adapting LLMs to specific domains
- **Prompt Engineering:** Advanced techniques for better outputs
- **Multimodal Models:** Vision-language capabilities
- **Agents:** Autonomous systems with tool use
- **Evaluation:** Measuring LLM quality and reliability

---

## 💡 Key Takeaway

Modern LLM systems aren't just about the model—they're about the entire pipeline:

```
Good Prompts + RAG Grounding + Smart Sampling + Constrained Decoding + Reasoning + Validation = Reliable AI
```

Understand each component, and you can build production systems that are:
- ✅ Accurate (fewer hallucinations)
- ✅ Reliable (predictable behavior)
- ✅ Fast (optimized inference)
- ✅ Maintainable (clear architecture)
- ✅ Scalable (handle production load)

---

**Last Updated:** May 27, 2026  
**Status:** Complete Learning Path

For questions or suggestions, refer to the [Glossary](../GLOSSARY.md) for terminology definitions.

