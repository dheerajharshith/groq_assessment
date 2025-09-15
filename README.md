# Conversation Management & JSON Extraction using Groq API

This repository contains a Google Colab notebook demonstrating:

1. **Conversation Management**
   - Maintains running conversation history between user and assistant.
   - Performs periodic summarization after every k messages.
   - Supports truncation based on message count or character/word length.

2. **JSON Schema-based Extraction**
   - Defines a JSON schema to extract user information (name, email, phone, location, age).
   - Uses Groq API function calls for structured extraction from chat texts.
   - Validates extracted data against the schema.

## How to Use
1. Open the notebook in **Google Colab**:
   [Open in Colab](https://colab.research.google.com/drive/1Q70yZyEdl47DLkEPX_9eMtEkgP1wGjdY?usp=sharing)

2. Run all cells sequentially. Make sure to enter your **Groq API key** when prompted.

## Files
- `Conversation_Management.ipynb` : The Colab notebook with code and outputs.
