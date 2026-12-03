# Engineering review: On-prem Task Assignment Assistant

This prototype extracts task candidates from Turkish documents and meeting transcripts, ranks possible assignees, and asks a lead to approve assignments. The core design question is how to make this workflow inspectable on CPU hardware while keeping the source material in the deployment environment.

## Start here

| What to inspect | Where |
| --- | --- |
| User flow and technical overview | [Project README](../README.md#ne-yapıyor) |
| A synthetic input suitable for a local demo | [Sample meeting note](../samples/demo/canli_demo_notu.txt) |
| Task detection and scoring | [Extraction service](../backend/app/services/extraction.py), [evaluation harness](../backend/scripts/evaluate.py) |
| Assignee rationale and approval workflow | [Assignment service](../backend/app/services/assignment.py), [scenario checks](../backend/scripts/scenario_test.py) |
| Labels, data collection, and model iteration | [Data protocol](VERI_TOPLAMA.md) |

## Decisions worth discussing

| Decision | Rationale | Trade-off |
| --- | --- | --- |
| Use an encoder and lightweight classifier for extraction | Candidate scoring can be evaluated against labeled sentences independently of the optional language model. | The classifier is sensitive to changes in document domain and writing style. |
| Rank assignees with explicit signals and require approval | A lead can inspect the recommendation rationale and retain control before committing an assignment. | A ranking still depends on how complete the team’s historical tasks and workload data are. |
| Use local generation for Q&A and reports | The decoder can operate on retrieved source passages in the local environment. | Small models can add unsupported details. The UI relates outputs to source text and flags weak support. |

## What the reported numbers cover

| Check | Reported result | Scope |
| --- | --- | --- |
| Task extraction, blind v2 | **F1 0.89** vs. **0.55** for rules; precision 0.81 and recall 1.00 | Two unseen e-commerce documents, 25 positive tasks. A small held-out check of extraction. |
| End-to-end scenario checks | **23/23**, including **13/13** assignee checks | Developer-authored regression scenarios. They cover expected behaviors in scripted inputs. |
| CPU latency | No aggregate benchmark reported | Individual response timing is shown in the interface. |

The bundled scoring harness is an entry point for comparing providers on its available evaluation sets. Read [the project’s result table](../README.md#sonuçlar) for distinctions among cross-validation, validation, and blind experiments. The headline blind score is specific to task extraction and does not measure recommendation quality or rollout readiness.

## Local review path

1. Follow [local setup](../README.md#hızlı-başlangıç) in a disposable development environment. The default Docker environment uses the mock provider. Use it to inspect the UI flow. The first build needs access to image and package sources.
2. As a demo lead, submit the synthetic note, inspect a candidate’s original sentence and its suggested assignee, then approve, edit, or reject it. Use the [demo instructions](../README.md#demo) if you need to seed the development database.
3. For a separate model check, follow [encoder setup](../README.md#encoder-modu-eğitimsiz-cpu). Start with the hashing backend for a lightweight run, then use the multilingual encoder if you want to compare scoring. The embedding model can require a download on first use.

Treat this as a **development prototype**. The repo uses development identity switching. Production authentication and document authorization are outstanding. Scanned and table-heavy PDFs are known difficult inputs. Use synthetic demo data for external walkthroughs.
