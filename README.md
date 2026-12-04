# NutriChat

Ask questions about the *Human Nutrition* textbook and get answers grounded in the book, with page citations. Built as a Retrieval-Augmented Generation (RAG) pipeline that runs fully locally.

## How it works

PDF → sentence chunks → embeddings (all-mpnet-base-v2) → retrieval (dot product) → prompt with context → Gemma 2 9B via Ollama → answer + sources

## Example

**Q:** What are the macronutrients, and what do they do?

**A:** Macronutrients are carbohydrates, lipids, proteins, and water...

Sources: pages 5, 8, 7, 4

## Run it

1. Install [Ollama](https://ollama.com) and run `ollama pull gemma2:9b`
2. `pip install -r requirements.txt`
3. Download the textbook PDF into `data/` ([source link])
4. Run `nutrition-rag.ipynb` top to bottom

## Limitations

- Tables in the PDF are parsed poorly, so some retrieved chunks are noisy
- No relevance cutoff yet, so unrelated questions can still retrieve loosely related text

## What I learned

[One or two sentences, for example: how embeddings power search, and how device handling differs between CUDA and Apple Silicon.]

## Credits

Based on Daniel Bourke's RAG tutorial, adapted to run on a Mac with Ollama.
