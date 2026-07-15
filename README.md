# LLM from Scratch

A large language model training pipeline built from scratch using PyTorch, implementing the GPT-2 architecture for next-token prediction.

## Training Data

The model is trained on **Think Like a Monk** by Jay Shetty.

## Requirements

- Python 3.12+
- [uv](https://github.com/astral-sh/uv) package manager
- A HuggingFace account and API token

## Setup

1. Clone the repository:
   ```bash
   git clone https://github.com/suyashv00/llm-from-scratch.git
   cd llm-from-scratch
   ```

2. Install dependencies:
   ```bash
   uv sync
   ```

3. Create a `.env` file in the project root:
   ```
   HF_TOKEN=your_huggingface_token_here
   ```

4. Add your training text file at `data/input.txt`.

5. Launch Jupyter and open `llm-train.ipynb`:
   ```bash
   uv run jupyter notebook
   ```

## References

- **Book:** [Build a Large Language Model (From Scratch)](https://www.manning.com/books/build-a-large-language-model-from-scratch) by Sebastian Raschka
- **Video Series:** [Vizuara — LLM from Scratch](https://www.youtube.com/playlist?list=PLPTV0NXA_ZSgsLAr8YCgCwhPIJNNtexWu) on YouTube
- **Paper:** [Language Models are Unsupervised Multitask Learners](https://cdn.openai.com/better-language-models/language_models_are_unsupervised_multitask_learners.pdf) (GPT-2) by OpenAI
