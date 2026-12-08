# LLM4CIA Benchmark

This benchmark evaluates how access to an AutomationML knowledge graph affects target discovery and change impact analysis across 48 engineering change scenarios.

[Open the interactive dashboard](https://darvishiyan.github.io/llm4cia-benchmark/) · [Download the PDF report](LLM4CIA-benchmark.pdf)

## Experimental design

Each scenario was run in six configurations. Direct LLM, Single agent and Multi-agent each ran with and without graph access, using `gpt-6-sol`. Both settings received the masked change request and selected Asset Administration Shell (AAS) facts. The graph-enabled workflows could also search the typed AutomationML asset catalog and follow its links. The comparison measures the effect of this additional evidence access within each workflow.

The 48 × 6 matrix contains **288 attempted runs** and **891 model requests**. Of the 275 runs that returned a structured response, **165 received an endpoint score** and **110 had no eligible reference**. The remaining 13 attempts failed to return a structured response.

## Matched results

The table uses the **same 20 scenarios** for both metrics and all six configurations. Each scenario contributes equally to mean endpoint F1. Target accuracy reports the share of cases where the model found the exact target or complete target set.

| Workflow | Endpoint F1 without graph | Endpoint F1 with graph | Target accuracy without graph | Target accuracy with graph |
| --- | ---: | ---: | ---: | ---: |
| Direct LLM | 35.0% | 73.9% | 0% (0/20) | 70% (14/20) |
| Single agent | 35.0% | 90.5% | 0% (0/20) | 80% (16/20) |
| Multi-agent | 35.0% | 80.5% | 0% (0/20) | 80% (16/20) |

## How to read the scores

Endpoint F1 compares predicted target–asset–distance results with verified AutomationML connectivity one or two links away in the pre-change graph. An empty prediction earns full endpoint credit if the reference set is also verified empty. Target accuracy is scored separately. Missing references are excluded from the relevant metric. The dashboard displays sample sizes for each comparison.

The results describe a topology screen on one engineering model. Assessing downstream engineering consequences requires independent expert annotations.

The 36-run pilot uses six synthetic scenarios and is reported separately. [View the synthetic pilot](https://darvishiyan.github.io/llm4cia-benchmark/?study=pilot)
