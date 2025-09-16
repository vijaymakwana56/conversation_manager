# Conversation Management & Classification using Groq API

This project implements two core tasks using the **Groq API** (with OpenAI SDK compatibility):  
1. Conversation management with summarization.  
2. JSON schema classification & information extraction.  

The work is implemented in **Google Colab**, and this repository tracks the notebook version.

---

## Tasks

### Task 1: Conversation Management with Summarization
- Maintain a running history of user–assistant chats.  
- Summarize conversation history to keep it concise.  
- Support truncation by:
  - Number of turns (`n` messages).  
  - Character/word length.  
- Perform **periodic summarization** (after every *k*-th conversation run).  
- Demonstration includes:
  - Multiple conversation samples.  
  - Different truncation settings.  
  - Summarization after every *k*-th run.  

### Task 2: JSON Schema Classification & Information Extraction
- Define a JSON schema to extract **name, email, phone, location, and age**.  
- Implement structured outputs with **OpenAI function calling** (via Groq API).  
- Demonstration:
  - Parsing of at least 3 sample chats.  
  - Validation of outputs against the schema.  

---

## Setup

### 1. Install dependencies
```bash
pip install openai==0.28
