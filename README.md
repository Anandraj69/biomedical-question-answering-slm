# biomedical-question-answering-slm
Resource-efficient biomedical question answering using Small Language Models, comparing Base SLM, RAG, LoRA, and LoRA + RAG.
# Biomedical Question Answering Using Small Language Models

## About the Project

This project is about building and evaluating a question-answering system for biomedical questions using a Small Language Model (SLM).

The main aim is to understand how different techniques can improve the model's answers and what additional computational resources they require.

For the experiments, I used **Qwen2.5-1.5B-Instruct** and the **PubMedQA** dataset.

## What I Worked On

I compared four different approaches:

1. **Base Model:** Using the original language model without any additional adaptation.
2. **RAG:** Retrieving relevant information from biomedical documents and providing it to the model before generating an answer.
3. **LoRA:** Fine-tuning the model using Low-Rank Adaptation.
4. **LoRA + RAG:** Combining fine-tuning with retrieval.

For the fine-tuning experiments, I used different training data sizes: 100, 500, 2,000 and 8,000 examples.

## Tools and Technologies

- Python
- PyTorch
- Hugging Face Transformers
- Hugging Face PEFT
- FAISS
- PubMedQA
- Google Colab with a Tesla T4 GPU

## Evaluation

I evaluated the different approaches based on two main aspects:

- **Answer quality:** Accuracy, F1-score, ROUGE-L and unparseable predictions.
- **Computational cost:** Inference time, memory usage and training requirements.

I also examined the effect of using a retrieval index built only from training data, so that the results could be compared with the original retrieval experiments.

## Repository Contents

- `biomedical_qa_experiments_clean.ipynb` – Notebook containing the project experiments.
- `README.md` – Project information.
- `.gitignore` – Files excluded from Git tracking.

## Note

This project is for academic and research purposes. The results are experimental and should not be treated as medical advice or used for clinical decisions.
