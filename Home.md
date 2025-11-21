# PATAS Core Documentation

**Pattern-Adaptive Transmodal Anti-Spam System**

PATAS Core technical documentation. This wiki contains technical documentation for integration and deployment.

---

## Quick Navigation

### Getting Started
- [Quick Start Guide](Quick-Start) - Installation and basic usage
- [Architecture](Architecture) - System architecture and design principles
- [Code Overview](Code-Overview) - Code structure and navigation guide
- [Configuration](Configuration) - Configuration reference and environment variables
- [Configuration Examples](Configuration-Examples) - Example configurations for different deployment scenarios
- [Scaling & Cost Design](Scaling-and-Cost-Design) - How PATAS handles millions of logs efficiently
- [Comparison and Positioning](Comparison-and-Positioning) - PATAS vs traditional approaches
- [Roadmap](Roadmap) - Development roadmap and future enhancements
- [Migration Guide](Migration-Guide) - Database migration instructions

### Core Concepts
- [Safety Profiles](Safety-Profiles) - Conservative, Balanced, and Aggressive profiles
- [LLM Usage](LLM-Usage) - LLM integration and privacy guarantees
- [PATAS LLM Roadmap](PATAS-LLM-Roadmap) - Long-term LLM strategy and potential in-house model
- [PATAS LLM Preparation Notes](PATAS-LLM-Preparation-Notes) - Phase 0 implementation details

### Telegram Integration
- [Engineering Notes for Telegram](Engineering-Notes-for-Telegram) - Technical overview for Telegram engineers
- [Telegram Safety Guide](Telegram-Safety-Guide) - Safety profiles and enforcement model

### API Documentation
- [API Reference](API-Reference) - Complete API endpoint documentation
- [API Quickstart](API-Quickstart) - Quick start guide for API usage
- [API Enhancements v2.1](API-Enhancements-v2.1) - New API features: filtering, explanations, risk assessment

### Safety and Privacy
- [Privacy and Data Protection](Privacy-and-Data-Protection) - Privacy modes and data handling
- [Security](Security) - Security considerations and best practices
- [Security Audit Checklist](Security-Audit-Checklist) - Comprehensive security checklist

### Operations
- [Deployment](Deployment) - Production deployment guide
- [Load Testing Guide](Load-Testing-Guide) - Load testing tools and procedures

---

## What is PATAS?

PATAS is an autonomous pattern discovery and rule management system for anti-spam operations. It analyzes historical message logs, automatically discovers spam patterns, generates safe blocking rules, and evaluates their effectiveness before deployment.

**Key Characteristics:**
- **Signal engine, not enforcement** - PATAS provides patterns and metrics that inform anti-spam decisions
- **On-premise deployment** - Designed for deployment within your infrastructure
- **Two-stage processing** - Fast scanning + deep analysis for 70-90% cost reduction
- **Deterministic and rule-based** - Core engine is deterministic; ML/LLM is optional
- **Safety-first design** - Multiple safety profiles with clear risk boundaries

---

## Core Workflow

1. **Ingest** - Load historical message logs into PATAS
2. **Discover** - Automatically identify recurring spam patterns (two-stage: fast scan + deep analysis)
3. **Generate** - Create safe SQL rules from discovered patterns
4. **Evaluate** - Test rules on historical data (shadow mode)
5. **Promote** - Activate rules that meet safety thresholds
6. **Monitor** - Track rule performance and deprecate underperforming rules

---

## Documentation Structure

**Architecture and Design:**
- Start with [Architecture](Architecture) for high-level understanding
- Review [Code Overview](Code-Overview) to understand codebase structure
- See [Configuration](Configuration) for setup and tuning

**Scaling and Performance:**
- [Scaling & Cost Design](Scaling-and-Cost-Design) - How PATAS scales efficiently

**Telegram Integration:**
- Start with [Engineering Notes for Telegram](Engineering-Notes-for-Telegram)
- Review [Telegram Safety Guide](Telegram-Safety-Guide)

**API and Operations:**
- Review [API Reference](API-Reference) for integration
- See [Configuration](Configuration) and [Quick Start](Quick-Start) for deployment
- See [Deployment](Deployment) for production setup

---

## Repository

- **GitHub**: [kiku-jw/PATAS](https://github.com/kiku-jw/PATAS)
