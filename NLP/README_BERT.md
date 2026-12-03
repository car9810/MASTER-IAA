
# BERT Question Answering — Fine-Tuning for Extractive QA

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Hugging%20Face-FFD21E?logo=huggingface&logoColor=black)
![NLP](https://img.shields.io/badge/NLP-BERT-blue)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)

## Overview

This project explores Natural Language Processing (NLP) through the fine-tuning of a pre-trained BERT model for extractive question answering.

The system receives a question and a textual context, identifying the most relevant answer span within the provided text.

The project combines pre-trained language models, custom data preprocessing, tokenization, PyTorch training loops and question answering evaluation.

Developed as part of the Master's Degree in Applied Artificial Intelligence at Instituto Europeo de Posgrado (IEP).

## Objectives

- Explore transformer-based language models.
- Implement an extractive question answering system.
- Prepare and tokenize textual datasets.
- Fine-tune a pre-trained BERT model using PyTorch.
- Implement custom datasets and data loaders.
- Evaluate answer predictions using token-level F1.
- Identify limitations and opportunities for model improvement.

## Dataset

The project uses the Stanford Question Answering Dataset (SQuAD 2.0), a benchmark dataset for reading comprehension and question answering.

[Official SQuAD Dataset](https://rajpurkar.github.io/SQuAD-explorer/)

Each answerable record contains:

- Context: a passage of text.
- Question: a question related to the context.
- Answer: the expected answer.
- Answer start: the character position of the answer.

After filtering records without answers, the notebook extracts 86,821 answerable examples.

To reduce computational requirements, the experiment uses a limited subset:

| Dataset | Samples |
|---|---:|
| Initial training subset | 100 |
| Evaluation subset | 25 |

The evaluation subset is subsequently used for additional model updates in the original implementation, limiting the validity of the reported evaluation results.

## Technologies

| Technology | Purpose |
|---|---|
| Python | Programming and model development |
| PyTorch | Model training and optimization |
| Hugging Face Transformers | Pre-trained language models and tokenization |
| BERT | Extractive question answering |
| Pandas | Data manipulation |
| NumPy | Numerical operations |
| Google Colab | Interactive experimentation and GPU acceleration |

## Model Architecture

The project uses the following pre-trained model:

`bert-large-uncased-whole-word-masking-finetuned-squad`

The model is loaded using Hugging Face's `BertForQuestionAnswering` class.

BERT processes the question and context and predicts the start and end token positions of the answer.

The selected answer is extracted directly from the input context rather than generated as new text.

## Methodology

### 1. Pre-trained Model Inference

The original BERT model is loaded and tested using the Hugging Face question answering pipeline.

This initial experiment demonstrates the model's ability to extract relevant information from a given context before additional fine-tuning.

### 2. Data Preparation

- Download the SQuAD 2.0 training dataset.
- Parse the original JSON structure.
- Extract contexts, questions and answers.
- Filter records without answers.
- Select smaller subsets to reduce training time.

### 3. Tokenization and Answer Alignment

The project implements custom functions to:

- Tokenize contexts and questions.
- Convert tokens into numerical identifiers.
- Identify answer start and end token positions.
- Prepare model inputs with padding and truncation.

The original implementation uses token sequence matching to identify answer spans. More robust alignment with the complete encoded sequence is a potential improvement.

### 4. PyTorch Dataset

A custom `SquadDataset` class is implemented using `torch.utils.data.Dataset`.

The dataset converts encoded inputs and answer positions into PyTorch tensors.

DataLoaders are used to organize samples into batches.

### 5. Fine-Tuning

The model is fine-tuned using a custom PyTorch training loop.

| Parameter | Value |
|---|---|
| Optimizer | AdamW |
| Learning rate | 5e-5 |
| Batch size | 4 |
| Initial training epochs | 1 |
| Device | GPU (CUDA) or CPU |

The training process includes:

- Forward propagation.
- Loss calculation.
- Backpropagation.
- Parameter optimization.

### 6. Evaluation

The notebook implements two evaluation functions:

- Exact Match: checks whether the predicted answer exactly matches the reference.
- F1 Score: measures token overlap between the predicted and reference answers.

The reported aggregate result uses the custom token-level F1 implementation.

The original evaluation loop also performs parameter updates, which introduces evaluation data leakage and requires correction.

## NLP Workflow

```mermaid
flowchart TD
    A[SQuAD 2.0 Dataset] --> B[Data Extraction]
    B --> C[Sample Selection]
    C --> D[BERT Tokenization]
    D --> E[Answer Span Alignment]
    E --> F[PyTorch Dataset]
    F --> G[DataLoader]
    G --> H[Pre-trained BERT]
    H --> I[Fine-Tuning]
    I --> J[Question Answering Pipeline]
    J --> K[Answer Predictions]
    K --> L[F1 Score Analysis]
```

## Example Predictions

### Example 1 — Pre-trained Model

**Question:**

What tasks can perform the Artificial Intelligence?

**Predicted answer:**

pattern recognition, decision making, natural language processing

### Example 2 — After Initial Fine-Tuning

**Question:**

Why is Python programming popular?

**Predicted answer:**

its simplicity

### Example 3 — After Additional Model Updates

**Question:**

Why is Python programming popular?

**Predicted answer:**

to its simplicity and the wide variety of libraries

These examples illustrate how the model extracts relevant answer spans from the supplied context.

## Experimental Results

The following values were recorded in the original notebook:

| Metric | Value |
|---|---:|
| Final batch loss after initial training | 3.8013 |
| Final batch loss after additional model updates | 1.2416 |
| Approximate token-level F1 score | 0.35 |

The model produces correct or partially correct answers in several examples. However, some predictions include unnecessary words or incomplete answer spans.

These results are exploratory and should not be interpreted as independent test performance, since the evaluation subset was also used for model updates.

## How to Run

### 1. Install Dependencies

```bash
pip install pandas numpy torch transformers==4.52.2 jupyter
```

### 2. Open the Notebook

[Practica_3_NLP.ipynb](./Practica_3_NLP.ipynb)

The notebook can be opened in Google Colab or Jupyter Notebook.

GPU acceleration is recommended due to the size of the BERT model.

### 3. Download the Dataset

The notebook downloads the SQuAD 2.0 dataset from its official source.

An internet connection is required to download both the dataset and the pre-trained model.

### 4. Execute the Notebook

Review the original dependency installation cells and run the notebook sequentially.

The evaluation loop should be corrected before using the notebook to obtain independent performance metrics.

## Key Skills Demonstrated

- Natural Language Processing (NLP).
- Transformer-based language models.
- Hugging Face Transformers.
- Transfer Learning and Fine-Tuning.
- Text tokenization.
- Custom PyTorch datasets.
- Neural network training loops.
- Extractive question answering.
- Model evaluation and error analysis.

## Limitations and Future Improvements

- Increase the number of training samples.
- Experiment with additional training epochs.
- Separate training, validation and test datasets.
- Remove gradient updates from the evaluation loop.
- Improve answer span alignment using tokenizer offset mappings.
- Handle truncated contexts and long documents.
- Include unanswerable questions from SQuAD 2.0.
- Use standardized SQuAD evaluation metrics.
- Compare performance before and after fine-tuning.
- Save and export the fine-tuned model.
- Develop an interactive question answering interface.

## Project Status

Academic proof of concept developed for educational and portfolio purposes.
