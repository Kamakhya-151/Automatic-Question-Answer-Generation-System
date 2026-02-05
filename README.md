# 🤖 Automatic Question–Answer Generation System

## 📌 Project Overview

This project presents an **end-to-end automated pipeline** that converts any given **text or PDF document** into well-structured **question–answer pairs**. The system supports multiple languages and can generate questions in **Hindi, English, or other languages** based on user preference.

Built using **LangChain and advanced prompt engineering**, the system is capable of generating various types of questions, making it useful for educational content creation, assessments, and automated learning tools.

---

## ✨ Key Capabilities

### 🌍 Multilingual Support
- Accepts input as **plain text or PDF** in any language.
- Produces questions and answers in the desired language (Hindi, English, or others).

### 📝 Multiple Question Formats
The system can generate:
- ✅ Multiple Choice Questions (MCQs) with correct answers  
- ✅ Short Answer Questions  
- ✅ Long Answer Questions  
- ✅ True/False Questions with explanations  
- ✅ Fill in the Blanks  

### 🔢 Customizable Question Generation
- Users can define the **total number of questions**.
- The system can:
  - Automatically distribute questions across types, **or**
  - Focus on a **specific question format** as required.

### 🧩 Modular & Scalable Design
- Built using **LangChain’s structured pipelines and prompt templates**.
- Supports multiple Large Language Models (LLMs), including:
  - GPT-3.5  
  - GPT-4  
  - Azure OpenAI models  

### 📂 Batch Processing
- Allows processing of **multiple documents at once**.
- Generated output can be saved in:
  - 📄 JSON format  
  - 📑 CSV format  
  - 📝 Plain text format  

---

## ⚙️ Prerequisites

Before running the project, ensure you have:

- **Python 3.9 or higher**
- An **OpenAI API Key** (or Azure OpenAI key), set as an environment variable:

```bash
export OPENAI_API_KEY="your_openai_api_key"
