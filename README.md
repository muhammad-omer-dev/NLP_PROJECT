# Urdu Topic Classification: LoRA vs. Full Fine-Tuning

**Group 32 NLP Project**

This project compares LoRA and full fine-tuning of **Qwen2.5-0.5B-Instruct** on the **SIB-200 Urdu topic-classification dataset**. It includes two classification approaches and an English-to-Urdu catastrophic-forgetting experiment. The methods and results are explained in our final report.

## Files

- `lora-vs-full-fine-tuning.ipynb` — Original generative experiments: zero-shot, seven-shot, LoRA, and full fine-tuning.
- `classification_head.ipynb` — Classification-head LoRA/full experiments and English-to-Urdu sequential training.

## How to run

1. Open [Kaggle Notebooks](https://www.kaggle.com/code) and import the notebook you want to run.
2. In Kaggle notebook settings, enable a **GPU** and **Internet access** so the notebook can download the model and dataset.
3. Run the notebook cells **from top to bottom** (or use **Run All**). Package setup, dataset loading, preprocessing, training, and evaluation are handled by the notebooks.
4. After execution, check the output folders created in `/kaggle/working/` for saved models, prediction CSVs, JSON results, and plots. Download any results you want to keep.

**Choose the notebook based on what you need:**

- Run the **generative notebook** to reproduce the original generative experiments.
- Run **only the classification-head notebook** to reproduce the classification-head and catastrophic-forgetting experiments.
- 
Training needs a CUDA GPU and may take considerable time. The notebooks use libraries including PyTorch, Transformers, Datasets, PEFT, scikit-learn, pandas, and Matplotlib; use their setup cells to install compatible versions.

## Model and data

- Model: [Qwen2.5-0.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-0.5B-Instruct)
- Dataset: [SIB-200](https://huggingface.co/datasets/Davlan/sib200)

For experimental settings, results, limitations, and references, see **Group32_Report.pdf**.
