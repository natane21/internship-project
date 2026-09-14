# 🇪🇹 Amharic NLP Text Summarization System

An AI-powered text summarization system designed to generate concise and meaningful summaries from Amharic text.

This project focuses on applying Natural Language Processing (NLP) and Transformer-based language models to improve automatic text summarization for the Amharic language.

---

## 📌 Project Overview

Amharic is one of the most widely spoken languages in Ethiopia, yet it has relatively limited resources for modern Natural Language Processing applications.

This project aims to develop an AI-based summarization system that can automatically transform long Amharic texts into shorter summaries while preserving the most important information.

The system is designed as part of an internship project and focuses on dataset preparation, machine-assisted annotation, Transformer-based model fine-tuning, evaluation, and API integration.

---

## 🎯 Objectives

- Develop an automatic Amharic text summarization system
- Prepare and clean a large Amharic text dataset
- Create high-quality summarization training data
- Fine-tune a multilingual Transformer model for Amharic
- Evaluate summarization quality using standard NLP metrics
- Develop an API for model inference
- Integrate the trained model with a web application

---

## ✨ Key Features

- 🇪🇹 Amharic text summarization
- 🤖 Transformer-based NLP model
- 📚 Large-scale Amharic dataset
- 🧹 Text preprocessing and data cleaning
- 🏷️ Machine-assisted annotation
- 📊 ROUGE-based evaluation
- ⚡ FastAPI inference API
- 🌐 Web application integration
- 🔤 Support for Amharic Unicode text

---

## 🧠 Model

The project investigates multilingual Transformer architectures for Amharic text summarization.

### Selected Model

**mT5 (Multilingual Text-to-Text Transfer Transformer)**

The project uses:

`csebuetnlp/mT5_multilingual_XLSum`

The model is adapted for Amharic summarization through fine-tuning on an Amharic summarization dataset.

---

## 📊 Dataset

The project uses a large Amharic text corpus collected and prepared for summarization.

### Dataset Categories

- 📰 News
- 🏛️ Politics
- ⚽ Sport
- ❤️ Health
- 💼 Business
- 🎬 Entertainment & Technology

The dataset preparation pipeline includes:

1. Data collection
2. Text cleaning
3. Unicode normalization
4. Duplicate removal
5. Data validation
6. Summarization annotation
7. Dataset splitting
8. Model training

---

## 🏗️ System Architecture

```text
                ┌─────────────────────┐
                │   Amharic Article   │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Text Preprocessing  │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   Fine-tuned mT5    │
                │   Summarization     │
                │       Model         │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │  Generated Summary  │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │    FastAPI API      │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   React Web App     │
                └─────────────────────┘
