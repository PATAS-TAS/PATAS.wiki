# PATAS LLM Preparation Notes

Summary of changes made to prepare PATAS for future PATAS-LLM experiments (Phase 0 of [PATAS LLM Roadmap](PATAS-LLM-Roadmap)).

## Overview

Added infrastructure for:
1. Reproducible evaluation of different LLM/embedding configurations
2. Export of training/evaluation datasets for future PATAS-LLM
3. Support for local/on-premise LLM and embedding models

All changes are backward-compatible and do not affect production behavior unless explicitly used.

## New Modules

### `app/v2_eval_harness.py`

Evaluation harness for comparing different LLM/embedding configurations.

**Usage**:
```bash
patas eval-pipeline --days=7 --use-llm --output-dir=eval_results
```

**Features**:
- Runs full pipeline (pattern mining → shadow evaluation)
- Collects metrics: per-rule precision/recall/coverage, aggregated by pattern type
- Exports JSON and Markdown reports

### `app/v2_llm_data_export.py`

Export training datasets for future PATAS-LLM.

**Usage**:
```bash
patas export-llm-data --output-dir=data/llm --days=30
```

**Output**: Three JSONL files:
- `pattern_discovery.jsonl` - Batches of spam messages per pattern
- `rule_generation.jsonl` - Pattern → SQL rule mappings
- `rule_explanation.jsonl` - Rule + examples → explanations

## New CLI Commands

### `patas eval-pipeline`

Run evaluation harness for comparing LLM/embedding configurations.

**Options**:
- `--days N` - Days of messages to analyze (default: 7)
- `--use-llm` - Enable LLM for pattern discovery
- `--llm-provider PROVIDER` - LLM provider (openai, local, none)
- `--embedding-provider PROVIDER` - Embedding provider
- `--output-dir DIR` - Output directory (default: eval_results)

**Example**:
```bash
patas eval-pipeline --use-llm --llm-provider=openai --output-dir=eval_openai
```

### `patas export-llm-data`

Export training datasets for future PATAS-LLM.

**Options**:
- `--output-dir DIR` - Output directory (default: data/llm)
- `--days N` - Only export from last N days
- `--max-patterns N` - Maximum patterns to export

## Configuration Updates

Added to `app/config.py` for local/on-premise models:

**LLM Settings**:
- `llm_base_url` - Base URL for local LLM (e.g., "http://localhost:8000/v1")
- `llm_api_key` - API key (if required)
- `llm_max_retries` - Retry attempts (default: 3)
- `llm_timeout_seconds` - Timeout (default: 30.0)

**Embedding Settings**:
- `embedding_base_url` - Base URL for local embedding service
- `embedding_api_key` - API key (if required)
- `embedding_max_retries` - Retry attempts (default: 3)
- `embedding_timeout_seconds` - Timeout (default: 30.0)

## Evaluation Metrics

The evaluation harness collects:
- **Per-rule**: precision, recall, coverage, spam_hits, ham_hits
- **Aggregated**: by pattern type (URL, KEYWORD, SIGNATURE, SEMANTIC)
- **Overall**: average precision, total hits
- **Runtime**: time for each step
- **Cost estimate**: rough estimate of LLM/embedding costs

## Data Export Schemas

All exports use JSONL format (one JSON object per line).

**pattern_discovery.jsonl**: Pattern + batch of messages
**rule_generation.jsonl**: Pattern description + SQL rule + metadata
**rule_explanation.jsonl**: SQL rule + examples + explanation

See code documentation in `app/v2_llm_data_export.py` for detailed schemas.

## Testing

Tests: `tests/test_v2_eval_harness.py`, `tests/test_v2_llm_data_export.py`

## Backward Compatibility

- Existing CLI commands work unchanged
- Default configuration remains the same
- New commands are opt-in
- No production behavior changes unless explicitly used

## References

- [PATAS LLM Roadmap](PATAS-LLM-Roadmap) - Long-term LLM strategy
- [Architecture](Architecture) - PATAS architecture overview
- [Configuration](Configuration) - Configuration reference

