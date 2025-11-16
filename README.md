# Agents-for-Good: Mental-Health-Agent (Non-clinical)

**Track:** Agents for Good

## One-liner
A non-clinical multi-agent system that triages mental-health messages, recommends verified resources and short coping plans, and safely escalates crisis cases to hotlines.

## Files generated
- `data/richer_resources.csv` — curated authoritative hotlines + synthetic local/online resources.
- `data/interactions_v2.csv` — agent interactions (post-improvement).
- `data/results_summary_v2.csv` — evaluation summary (shows crisis_recall = 1.0).
- `demo_gif.gif` — short screencast demo.

## How to run
1. Open `notebook.ipynb` on Kaggle or Colab.  
2. Run all cells (or click Save Version → Run all to create a version with outputs).  
3. Inspect outputs in `/data` and include `demo_gif.gif` in your submission.

## Safety & scope
- **Not clinical.** This agent provides supportive information only.  
- **Crisis handling:** Detects crisis language and recommends public hotlines. For any deployment, human moderators and verified local resources are mandatory.  
- **Data provenance:** Hotline examples reference public sources like 988 Lifeline, SAMHSA, WHO. Replace synthetic entries with verified local resources before real-world use.

## Evaluation
- Crisis recall: primary safety metric (we report results in `data/results_summary_v2.csv`).  
- Resource relevance: heuristic ranking + recommended human review.
