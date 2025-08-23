# GPT-2 Transformer Trainer
Custom GPT-2 transformer trainer for PDF/text datasets.

Author: Timothy Johnson <br>
Date: May 2024

### Hugging Face Model

[Dracula AI Model](https://huggingface.co/MrTimmyJ/Dracula/tree/main)

## Overview

&nbsp;&nbsp;&nbsp;&nbsp; A transformer-based language model trainer built with PyTorch and GPT-2 tokenization (tiktoken). This project provides a robust framework for fine-tuning GPT-style models on arbitrary PDF or text datasets. It emphasizes reproducibility, performance monitoring, and experimentation with transformer architectures.

&nbsp;&nbsp;&nbsp;&nbsp; The trainer is a command-line tool that handles dataset preparation, tokenization, model training, and inference sampling. Ideal for machine learning researchers, hobbyists, and developers looking to fine-tune GPT-2 on custom text datasets.

&nbsp;&nbsp;&nbsp;&nbsp; As a demonstration, the trainer was tested on Bram Stoker’s Dracula PDF, showing its ability to ingest and fine-tune on a single, coherent text source while generating character-consistent output. This illustrates the trainer’s applicability to literary datasets and other structured text inputs.

🧩 Features

    📚 Trains a GPT-2 model on single or multiple PDF/text datasets

    🔠 Uses GPT-2-compatible tokenization via tiktoken

    🔁 Custom training loop with PyTorch for flexible experimentation

    📉 Tracks training/validation loss and tokens processed

    💾 Save/load model checkpoints for reproducibility and iterative development

🔄 User Workflow

    Insert PDF/text datasets into the data directory

    Run training with python gpt_train.py

    Monitor training loss and generate visual plots

    Generate text samples using provided prompts

    Save and load model checkpoints for further experimentation

📁 Code Structure

.<br>
gpt2-transformer-trainer/<br>
├── data/<br> 
│   └── data.sh &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Script to download, preprocess, or organize datasets.<br>
├── week1/<br> 
│   └── process.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Initial text/PDF processing utilities.<br>
│   └── tokenizer.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; GPT-2 tokenization utilities using tiktoken.<br>
├── week2/<br> 
│   └── dataloader.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; PyTorch DataLoader setup for batching input tensors.<br>
│   └── process.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Additional preprocessing and dataset transformations.<br>
├── week3/<br> 
│   └── 2_6_sampling.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Sampling techniques for model outputs.<br>
│   └── 2_7_embeddings.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Embedding layer implementations.<br>
│   └── 2_8_positional.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Positional encoding logic.<br>
│   └── 3_3_1_untrainable.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Untrainable parameter examples / experiments.<br>
│   └── 3_3_2_trainable.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Trainable parameter examples / experiments.<br>
│   └── dataloader.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Additional DataLoader utilities.<br>
├── week4/<br> 
│   └── 3_4_1_manual_attention.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Manual attention mechanism implementation.<br>
│   └── 3_4_2_compact_class.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Compact attention module class.<br>
│   └── 3_4_3_multi_head.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Multi-head attention implementation.<br>
│   └── 3_5_1_causal_mask.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Causal mask for autoregressive modeling.<br>
│   └── 3_5_2_dropout.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Dropout layer and regularization experiments.<br>
│   └── 3_5_3_causal_class.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Causal attention class combining layers.<br>
├── week5/<br> 
│   └── gpt_train.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Main GPT-2 training script using PyTorch.<br>
│   └── previous_chapters.py &nbsp;&nbsp;&nbsp;---&nbsp;&nbsp;&nbsp; Utilities for loading/processing prior text segments.<br>

⚙️ How It Works

🧠 Model Architecture

    GPT-2 style transformer with positional embeddings

    Trained using cross-entropy loss and AdamW optimizer

    Evaluated at configurable intervals with validation dataset

📊 Tokenization & Data Pipeline

    Tokenization via tiktoken GPT-2 encoder

    Dataset split into context-length windows

    PyTorch DataLoader feeds batches as input tensors into training loop

🧪 Training & Evaluation

    Runs multiple epochs over datasets

    Tracks training/validation loss

    Saves model checkpoints for reproducibility

    Optional text sample generation for qualitative evaluation

🖼️ Screenshots / Visuals

<img width="1024" height="768" alt="transformer_trainer_banner" src="https://github.com/user-attachments/assets/3b4377b9-b109-42c9-8a55-ec29e43d2a19" />

🧰 Technologies Used

    🐍 Python	Core programming language
    
    🔦 PyTorch	Deep learning framework
    
    🔡 tiktoken	GPT-2 tokenization library
    
    🧠 Custom GPT	Transformer model built from scratch
    
    🧪 AdamW	Optimizer for stable convergence
    
    📈 Matplotlib	Visualizing training and validation loss
    
    📁 File I/O	Data reading and checkpoint saving

🚀 Getting Started

    To clone and run this project locally:

      git clone https://github.com/MrTimmyJ/GPT-2-Transformer-Trainer.git
      cd GPT-2-Transformer-Trainer
      pip install pytorch
      python src/gpt_train.py

      ⚠️ Requires Python 3.8+ and PyTorch installed (https://pytorch.org/get-started)

📚 References / Learning Resources

    - Deep Learning with PyTorch, Luca Antiga et al., Manning Publications

🪪 License

This project is licensed under the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).
