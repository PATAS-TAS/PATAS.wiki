# PATAS LLM Roadmap

This document outlines the long-term strategy for LLM integration in PATAS, including the potential development of a domain-specific PATAS-LLM for on-premise deployment.

**Last updated:** 2025-11-18

---

## Purpose & Scope

### Current Architecture: LLM-Agnostic Design

PATAS is designed to be LLM-agnostic in production. The system uses a small abstraction layer (`v2_llm_engine.py`) that allows swapping between different LLM providers:

- External cloud providers (OpenAI, Anthropic, etc.)
- Local/on-premise models (via compatible APIs)
- No LLM at all (deterministic pattern mining only)

This design ensures PATAS remains functional even when LLM services are unavailable, degraded, or disabled for privacy reasons. The two-stage processing pipeline further reinforces this: Stage 1 (fast scanning) operates entirely without LLM, while Stage 2 (deep analysis) uses LLM only when available and enabled.

### Why Consider an In-House Model?

While the current architecture provides flexibility, there are compelling reasons to consider building a domain-specific PATAS-LLM in the long term:

**Privacy and On-Premise Deployment:**
- Large messaging platforms require strict data privacy controls
- External LLM providers may not meet regulatory requirements for sensitive abuse/spam logs
- On-premise deployment eliminates data leaving the platform's infrastructure

**Control over Behavior and Evaluation:**
- Domain-specific models can be fine-tuned for abuse/spam/fraud detection tasks
- Predictable behavior for pattern discovery and rule generation
- Easier to evaluate and validate against platform-specific metrics

**Predictable Cost and Latency:**
- No per-request API costs or rate limits
- Predictable inference latency for real-time or batch processing
- Better cost scaling for high-volume platforms processing millions of messages

---

## Design Constraints for a Future PATAS-LLM

If we decide to build a PATAS-LLM, it must satisfy the following constraints:

### On-Premise Friendly

- **Limited RAM:** Model must fit within reasonable memory constraints (target: 8-16GB for inference)
- **Predictable Latency:** Inference should complete within acceptable time windows for batch processing
- **Simple Deployment:** Easy to deploy and monitor within existing infrastructure
- **Infrastructure Integration:** Should run seamlessly inside a large messaging platform's infrastructure without complex orchestration

### Domain-Specific Focus

- **Abuse/Spam/Fraud Logs:** Model is optimized for short, noisy messages typical of abuse reports
- **Multi-Language Support:** Must handle multiple languages common in global messaging platforms
- **Pattern Recognition:** Focused on detecting URLs, phone numbers, usernames, unicode tricks, and semantic patterns
- **Short Context:** Messages are typically short (under 200 tokens), but batches may require moderate context windows

### Dense Model Architecture

- **Small to Mid-Sized:** Target 1-3B parameters, up to ~7B if needed for quality
- **Dense Transformer:** Standard transformer architecture, not Mixture-of-Experts (MoE)
- **Rationale:** MoE models are complex to deploy, have unpredictable latency, and require more RAM for routing logic

### Single Modality and Reasonable Context

- **Text-Only:** No multimodal vision/audio requirements
- **Moderate Context Window:** Sufficient for batches of messages and pattern summaries (target: 4K-8K tokens)
- **No "Infinite Context":** Focus on efficient processing of message batches, not document-level analysis

---

## Training Strategy (Phased Plan)

If we proceed with building PATAS-LLM, the following phased approach would be used:

### Phase 0: External LLM + Evaluation Harness

**Status:** Current state

- Continue using external LLMs/embeddings through the existing abstraction layer
- Build a comprehensive evaluation harness around PATAS:
  - Per-rule metrics: precision, recall, coverage
  - Pattern-type quality assessment: URL, KEYWORD, SIGNATURE, SEMANTIC
  - Cost and runtime tracking per N messages
  - Stability metrics across dataset sizes (10K, 100K, 1M+)

**Deliverables:**
- Automated evaluation pipeline
- Baseline metrics for external LLM providers
- Versioned evaluation datasets

### Phase 1: Dataset Curation

**Goal:** Build high-quality training datasets from anonymized abuse/spam logs

- **Labeled Messages:**
  - Spam vs ham classification
  - Abuse category labels (scam, phishing, harassment, etc.)
  - Multi-language coverage

- **Pattern Discovery Tasks:**
  - Groups of messages belonging to one pattern
  - Pattern type annotations (URL, KEYWORD, SIGNATURE, SEMANTIC)
  - Pattern boundaries and variations

- **SQL Rule Generation Targets:**
  - Pattern → SQL rule mappings
  - Rule correctness labels
  - Rule safety annotations (false positive risk)

- **Explanation Tasks:**
  - Rule + examples → human-readable explanations
  - Rationales for moderators
  - Edge case documentation

**Deliverables:**
- Curated, anonymized training datasets
- Data quality metrics and validation
- Privacy-preserving data processing pipeline

### Phase 2: Mid-Training / Continued Pre-Training

**Goal:** Adapt a base model to the abuse/spam domain

- Select a suitable open-source base model (e.g., Llama 2/3, Mistral, or similar)
- Continue pre-training on anonymized abuse/spam logs
- Focus on domain adaptation:
  - Understanding short, noisy messages
  - Recognizing abuse patterns (URLs, phones, unicode tricks)
  - Multi-language spam detection

**Deliverables:**
- Domain-adapted base model
- Evaluation metrics showing improvement over base model

### Phase 3: Supervised Fine-Tuning (SFT)

**Goal:** Fine-tune model on PATAS-specific tasks

- **Task 1: Pattern Discovery**
  - Input: Batch of messages
  - Output: Proposed pattern with type, examples, and confidence

- **Task 2: SQL Rule Generation**
  - Input: Pattern description + examples
  - Output: SQL rule expression with safety checks

- **Task 3: Rule Explanation**
  - Input: Rule + examples (spam and ham)
  - Output: Human-readable explanation for moderators

**Deliverables:**
- Fine-tuned model checkpoint
- Task-specific evaluation metrics
- Comparison against external LLM baselines

### Phase 4: RL / DPO / RPO Using Real-World Feedback

**Goal:** Align model with real-world performance metrics

- **Reward Signal Sources:**
  - PATAS metrics: false positive/negative rates, coverage on real spam
  - Human feedback: moderator accept/edit/reject decisions for rules
  - Production metrics: unban rates, rule effectiveness over time

- **Training Methods:**
  - Direct Preference Optimization (DPO) for rule quality
  - Reinforcement Learning (RL) for pattern discovery accuracy
  - Reward-weighted fine-tuning

**Deliverables:**
- Production-ready model aligned with real-world metrics
- Validation against human feedback and production data

### Phase 5: Productization

**Goal:** Deploy model for on-premise inference

- **Optimization:**
  - Quantization (INT8/INT4) for memory efficiency
  - Model pruning and distillation if needed
  - Inference optimization (batching, caching)

- **Deployment:**
  - Containerized inference service
  - Integration with PATAS abstraction layer
  - Monitoring and observability

- **Safety:**
  - Safety policies and guardrails
  - Rollback mechanisms
  - A/B testing framework

**Deliverables:**
- Production deployment package
- Monitoring dashboards
- Documentation and runbooks

---

## Evaluation-First Mindset

Evaluation is central to any LLM work in PATAS. Every change must be validated through a comprehensive evaluation harness.

### Evaluation Metrics

**Rule-Level Metrics:**
- Precision: fraction of rule hits that are actually spam
- Recall: fraction of spam messages caught by the rule
- Coverage: fraction of total spam messages covered by the rule
- False positive rate: ham messages incorrectly flagged

**Pattern-Type Metrics:**
- Quality by pattern type (URL, KEYWORD, SIGNATURE, SEMANTIC)
- Pattern discovery accuracy
- Pattern boundary detection

**System-Level Metrics:**
- Runtime per N messages
- Cost per N messages (API calls, compute)
- Stability across dataset sizes (10K, 100K, 1M+ messages)

### Evaluation Requirements

**Reproducibility:**
- All evaluations must be reproducible with versioned datasets
- Random seeds must be fixed
- Environment and dependency versions must be documented

**Versioning:**
- Evaluation results must be versioned alongside model checkpoints
- Comparison tables: "Model A vs Model B vs external LLM"
- Historical tracking of model improvements

**Comparability:**
- Standardized evaluation protocol for all models
- Fair comparison between internal and external LLMs
- Baseline metrics from current external LLM usage

---

## Tokenization and Data Representation

Tokenization is critical for abuse/spam detection because many spam patterns rely on specific token-level features.

### Why Tokenization Matters

**Core Features of Abuse/Spam:**
- URLs and domains (often obfuscated)
- Phone numbers (various formats)
- User IDs and usernames
- Emojis and unicode tricks (homoglyphs, zero-width characters)
- Keyword variations and misspellings

**Current Challenges:**
- Standard tokenizers may split URLs/domains unpredictably
- Phone numbers may be tokenized inconsistently
- Unicode tricks may be normalized away
- Multi-language tokenization may not preserve spam patterns

### Future PATAS-LLM Tokenization

A future PATAS-LLM may use:

- **Custom Tokenizer:**
  - Optimized vocabulary for URLs, domains, phone numbers
  - Stable tokenization for common spam patterns
  - Multi-language support with pattern preservation

- **Or Enhanced Standard Tokenizer:**
  - At minimum, ensure stable tokenization for abuse-relevant tokens
  - Validate that common spam patterns are tokenized consistently
  - Test tokenization on real abuse logs

**Note:** Tokenizer work is a later phase (Phase 2-3), not something we do in the current external LLM phase. Current focus is on evaluation and dataset curation.

---

## Non-Goals

To maintain focus, we explicitly state what PATAS-LLM is **not** aiming for:

**Not a Frontier-Scale General-Purpose Model:**
- We are not building a GPT-4 or Claude-scale model
- Focus is on domain-specific quality, not general capabilities

**Not a Complex MoE Architecture:**
- No Mixture-of-Experts with dozens of experts
- Dense transformer architecture only
- Simplicity and deployability over scale

**Not Multimodal:**
- Text-only focus
- No vision/audio/image analysis
- Single modality keeps deployment simple

**Not Chasing Leaderboard Scores:**
- We do not optimize for general NLP benchmarks
- Goal is robust pattern discovery and rule quality for abuse/spam logs
- Real-world production metrics matter more than academic benchmarks

---

## Current Status

**Phase 0 (External LLM + Evaluation):** In progress

- LLM abstraction layer implemented (`v2_llm_engine.py`)
- Two-stage processing pipeline operational
- Evaluation infrastructure being built
- Baseline metrics collection ongoing

**Next Steps:**
- Complete evaluation harness
- Establish baseline metrics for external LLMs
- Begin dataset curation planning (Phase 1)

---

## References

- [LLM Usage](https://github.com/kiku-jw/PATAS/wiki/LLM-Usage) - Current LLM integration guide
- [Architecture](https://github.com/kiku-jw/PATAS/wiki/Architecture) - PATAS system architecture
- [Configuration](https://github.com/kiku-jw/PATAS/wiki/Configuration) - LLM provider configuration

