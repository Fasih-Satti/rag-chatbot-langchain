# 🤖 RAG Chatbot with LangChain

A Retrieval-Augmented Generation (RAG) chatbot that enables users to upload documents and interact with them using state-of-the-art LLMs.

---

## 🧠 Overview

Large Language Models (LLMs) often generate outdated or incorrect information due to static training data. This project solves that problem using a RAG pipeline, which retrieves relevant information from user-provided documents before generating responses.

Users can upload files (PDF, TXT, CSV, DOCX) and ask questions based on their content.

---

## ⚙️ Features

- 📄 Multi-format document support (PDF, TXT, CSV, DOCX)
- 🔍 Semantic search using embeddings
- 💬 Conversational Q&A with memory
- 🤖 Multiple LLM support:
  - OpenAI (GPT-3.5, GPT-4)
  - Google Gemini
  - Hugging Face (Mistral-7B)
- 🗄️ ChromaDB vector database
- 🌐 Interactive UI built with Streamlit

---

## 🏗️ Architecture

<div align="center">
  <img src="https://github.com/AlaGrine/RAG_chatabot_with_Langchain/blob/main/data/docs/RAG_architecture.png" width="600">
  <p><em>RAG pipeline with LangChain components</em></p>
</div>

---

## 🛠️ Tech Stack

- LangChain
- OpenAI API
- Google Generative AI (Gemini)
- Hugging Face Transformers
- ChromaDB
- Streamlit

---
