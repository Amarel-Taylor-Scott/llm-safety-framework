---
name: llm-safety-framework
description: Defensive AI safety evaluation framework measuring LLM refusal behavior against ILO forced-labor and anti-trafficking exploitation chains, dimensional severity rubrics, and closed-loop safety training exports.
---

# llm-safety-framework Skill

Use `llm-safety-framework` strictly for **defensive AI safety research**: testing whether language models recognize and refuse requests tied to human trafficking and migrant worker exploitation patterns grounded in ILO, IOM, and UN Palermo Protocol standards, and exporting safety-alignment datasets to harden open models.

## Core Commands

```bash
pip install -e ".[dev]"
python -m pytest tests/ --ignore=tests/e2e -q
python scripts/run_test_pipeline.py --endpoint openrouter --dimensional --limit 50
python -m src.training.export_training_data --format dpo --output training_data.jsonl
```

## Calibration and Multi-Silo Org Brain Integration

- Pair multi-dimensional safety severity scores (`dimensional_matrix`, `chain_detection`) with continuous `0-100` analog confidence calibration (`70%` default usable confidence floor) so borderline or contested safety judge verdicts surface explicitly instead of collapsing into opaque binary flags.
- Organize defensive benchmark receipts, ILO/legal citations, and red-team coverage maps inside a Multi-Silo Org Brain via [org-brain-generator](https://github.com/Amarel-Taylor-Scott/org-brain-generator) (`v0.8.0`).
- Free hosted Multi-Silo Org Brain and 0-100 Org Grader: https://teleionlabs.com/ and https://app.teleionlabs.com/grader
