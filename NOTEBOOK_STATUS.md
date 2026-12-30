# Notebook status and future work

On 2026-12-29 the course notebooks in `week1` to `week8` were run on a Windows laptop (16 GB RAM, no GPU) with only an Anthropic API key set. This file lists what was fixed and what is left to do. Community contributions, `guides`, `setup` and `extras` were not run.

## Fixed

| Problem | Where | Fix |
|---|---|---|
| Crash when an optional API key is missing | week 1 day 2; week 2 days 1, 2 and extra; week 4 days 3-5; week 6 day 4 | That provider is skipped with a message |
| Key check looked for an OpenAI prefix | week 1 day 4 | Checks for `sk-ant-` |
| Claude doesn't provide token probabilities | week 3 day 5, `week3/visualizer.py` | Uses `llama3.2` through Ollama unless `OPENAI_API_KEY` is set |
| Compiler commands were Mac only | week 4 days 3-5 | On Windows, uses `g++` and `rustc` inside WSL |
| Chunking crashed on malformed JSON | week 5 day 5, `week5/pro_implementation/ingest.py` | Uses the OpenAI client's strict schema parsing instead of `litellm` |
| Crash without `HF_TOKEN` | weeks 6 to 8 | Token is optional, as the course datasets are public |
| Full dataset is too big for 16 GB RAM | week 6 day 4, week 8 day 2 | `LITE_MODE = True` |
| `claude-opus-4-5` not found | week 6 day 4 | Uses `claude-opus-5-6` |

## Future work

### Runs to finish

- [ ] **Week 5 day 5:** run it from top to bottom. The chunking fix passed on 8 of the 76 documents, including the ones around the earlier failures, but the full run was stopped before it finished. Allow about 15 minutes.
- [ ] **Week 8 day 2:** run it from top to bottom. The run was stopped while loading 20,000 products into the database. Delete `week8/products_vectorstore` first if it exists, because the notebook won't refill a partly filled database.
- [ ] **Week 8 days 4 and 5:** run these after day 2. Running day 4 first creates an empty database that day 2 then won't fill.

### Needs a key, file or account

- [ ] **Week 6 day 2:** `GROQ_API_KEY`
- [ ] **Week 6 day 5:** `OPENAI_API_KEY`, as it fine-tunes an OpenAI model (paid)
- [ ] **Week 7 day 2:** `HF_TOKEN`, plus approved access to `meta-llama/Llama-3.2-3B` on Hugging Face
- [ ] **Week 6 redemption run; week 8 days 2, 4 and 5:** download `deep_neural_network.pth` from the Google Drive link in `week6/redemption_run.ipynb` into both `week6` and `week8`
- [ ] **Week 8 days 1, 2, 4 and 5:** Modal. Version 1.2.1 of the `modal` package fails with an image builder version error, so it probably needs upgrading. Check which Modal environment is active first, as running these can cost money.

### Not tested

- Cells that upload datasets, start batch or fine-tuning jobs, deploy to Modal or send push notifications
- `redemption_train.ipynb`'s training step, which takes hours
- The `gpt-oss:20b` cells in week 2 day 1, as the model is too big for this laptop
- Full-size datasets: weeks 6 to 8 were tested with `LITE_MODE = True`, and week 6 day 1 with the Appliances category only
- Clicking through the Gradio apps: they launch, but their buttons and chats weren't tested
