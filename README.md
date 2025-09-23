# Translator & Summarizer Agent

## Overview
The **TranslatorSummarizerEnsemble** is an ensemble-based agent that combines multiple **translation** and **summarization** pipelines.  
It is designed to seamlessly switch between different language pairs for translation and also integrate summarization for text processing tasks.  

---

## Key Features
- **Device Adaptability**  
  Automatically detects whether a **GPU (CUDA)** is available and runs models on it for faster performance, otherwise falls back to **CPU**.  

- **Translation Pipelines**  
  The ensemble supports multiple translation directions using pre-trained models from **Helsinki-NLP**:
  - English → French (`en-fr`)
  - English → German (`en-de`)
  - English → Spanish (`en-es`)
  - French → English (`fr-en`)
  - German → English (`de-en`)
  - Spanish → English (`es-en`)

- **Extensibility**  
  Additional translation or summarization models can be added to the ensemble with minimal changes.  

- **Summarization Support (Planned/Optional)**  
  Can be extended to use models like:
  - **BART (facebook/bart-large-cnn)**
  - **T5 (t5-base / t5-large)**  
  for abstractive summarization tasks.  

---

## Workflow
1. **Initialization**  
   - Detects device (`GPU` or `CPU`).
   - Loads translation models for multiple language pairs.  

2. **Translation Stage**  
   - Takes input text in a source language.  
   - Passes it through the relevant translation model.  
   - Produces translated output in the target language.  

3. **Summarization Stage (if enabled)**  
   - Translated or original text can be summarized.  
   - Uses summarization pipeline to generate a concise version of the text.  

---

## Use Cases
- **Multilingual Document Processing** – Translate and summarize reports across different languages.  
- **Cross-Language Research** – Quickly translate academic or technical texts.  
- **Content Simplification** – Summarize translated texts into easy-to-digest formats.  
- **Global Communication** – Enable multilingual interaction in business or customer service contexts.  
