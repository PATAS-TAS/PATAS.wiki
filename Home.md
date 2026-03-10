# PATAS Core Documentation

**Pattern-Adaptive Transmodal Anti-Spam System**

PATAS is an autonomous pattern discovery and rule management system for anti-spam operations. It analyzes historical message logs, automatically discovers spam patterns, generates safe blocking rules, and evaluates their effectiveness before deployment.

---

## What is PATAS?

**Key Characteristics:**
- **Signal engine, not enforcement** - PATAS provides patterns and metrics that inform anti-spam decisions
- **On-premise deployment** - Designed for deployment within your infrastructure
- **Two-stage processing** - Fast scanning + deep analysis for 70-90% cost reduction
- **Deterministic and rule-based** - Core engine is deterministic; ML/LLM is optional
- **Safety-first design** - Multiple safety profiles with clear risk boundaries

**Core Workflow:**
1. **Ingest** - Load historical message logs into PATAS
2. **Discover** - Automatically identify recurring spam patterns (two-stage: fast scan + deep analysis)
3. **Generate** - Create safe SQL rules from discovered patterns
4. **Evaluate** - Test rules on historical data (shadow mode)
5. **Promote** - Activate rules that meet safety thresholds
6. **Monitor** - Track rule performance and deprecate underperforming rules

---

## Getting Started

**New to PATAS?** Start here:

1. **[Quick Start Guide](Quick-Start)** - Installation, configuration, and basic usage (10-15 minutes)
2. **[Architecture](Architecture)** - Understand system design and components
3. **[API Quickstart](API-Quickstart)** - Quick start guide for API integration
4. **[FAQ](FAQ)** - Frequently asked questions
5. **[Product PRD](Product-PRD)** - Complete Product Requirements Document

---

## Documentation

### Core Concepts

- **[Safety Profiles](Safety-Profiles)** - Conservative, Balanced, and Aggressive profiles
- **[Custom Profiles](Custom-Profiles)** - Define custom aggressiveness profiles with specific thresholds
- **[LLM Usage](LLM-Usage)** - LLM integration and privacy guarantees
- **[Threshold Calibration Guide](Threshold-Calibration-Guide)** - How to calibrate thresholds for your use case
- **[Incremental Mining](Incremental-Mining)** - Process only new messages for faster, cheaper operations

### Performance & Deployment

- **[Performance and Cost](Performance)** - Real-world metrics, throughput, and cost estimates
- **[On-Premise Deployment](On-Premise-Deployment)** - Local LLM/embedding models, air-gapped deployment
- **[Scaling & Cost Design](Scaling-and-Cost-Design)** - How PATAS handles millions of logs efficiently
- **[Scaling Guide](Scaling-Guide)** - Horizontal scaling strategies

### API & Integration

- **[API Reference](API-Reference)** - Complete API endpoint documentation (includes filtering, explanations, risk assessment)
- **[API Quickstart](API-Quickstart)** - Quick start guide for API integration
- **[Engineering Notes](Engineering-Notes)** - Technical overview for engineering teams
- **[Code Overview](Code-Overview)** - Code structure and navigation guide

### Legacy Public Docs

- **[Legacy Public Wiki Import](Legacy-Public-Wiki)** - Imported reference pages preserved from the archived `PATAS-public` wiki

### Configuration & Deployment

- **[Configuration](Configuration)** - Configuration reference and environment variables
- **[Configuration Examples](Configuration-Examples)** - Example configurations for different deployment scenarios
- **[Production Deployment Guide](Production-Deployment-Guide)** - Production deployment and maintenance
- **[Migration Guide](Migration-Guide)** - Database migration instructions

### Scaling & Performance

- **[Performance and Cost](Performance)** - Real-world metrics, throughput, and cost estimates
- **[Horizontal Scaling](Horizontal-Scaling)** - Scaling to 10M+ messages with multiple instances
- **[Scaling & Cost Design](Scaling-and-Cost-Design)** - How PATAS handles millions of logs efficiently
- **[Scaling Guide](Scaling-Guide)** - Horizontal scaling strategies
- **[Distributed Locks](Distributed-Locks)** - Multi-instance coordination
- **[Checkpointing](Checkpointing)** - Resume pattern mining from checkpoints
- **[Performance Guide](Performance-Guide)** - Performance benchmarks and optimization
- **[Load Testing Guide](Load-Testing-Guide)** - Load testing tools and procedures

### Operations & Monitoring

- **[Monitoring Setup](Monitoring-Setup)** - Grafana and Prometheus setup guide
- **[Alerting](Alerting)** - Alert rules and AlertManager configuration

### Safety & Security

- **[Safety Guide](Safety-Guide)** - Safety profiles and enforcement model
- **[Security](Security)** - Security considerations and best practices
- **[Security Testing](Security-Testing)** - Security testing procedures and tools
- **[Security Audit Checklist](Security-Audit-Checklist)** - Comprehensive security checklist
- **[Secret Management](Secret-Management)** - Best practices for managing secrets
- **[Privacy and Data Protection](Privacy-and-Data-Protection)** - Privacy modes and data handling

### Future Development

- **[Roadmap](Roadmap)** - Planned enhancements after successful pilot

---

## Repository

- **GitHub**: [KikuAI-Lab/PATAS](https://github.com/KikuAI-Lab/PATAS)
