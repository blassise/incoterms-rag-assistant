# Incoterms 2020 RAG Assistant

A Retrieval-Augmented Generation (RAG) assistant that answers questions using information retrieved from an uploaded Incoterms 2020 document.

The project combines semantic search with a large language model to produce answers grounded in the source document.

## Project Objective

The objective is to demonstrate how RAG can improve document-based question answering by retrieving relevant passages before generating a response. The assistant is instructed to answer only from the retrieved context and acknowledge when the document does not contain enough information.

## How It Works

1. Upload an Incoterms document in `.docx` format.
2. Extract and clean the document text.
3. Divide the text into overlapping chunks.
4. Generate embeddings with Sentence Transformers.
5. Store the embeddings in a FAISS vector index.
6. Convert the user’s question into an embedding.
7. Retrieve the three most relevant document chunks.
8. Send the retrieved context and question to Gemini.
9. Generate a grounded answer.

## Technology Stack

- Python
- Google Colab
- Sentence Transformers
- FAISS
- LangChain Text Splitters
- Gemini API
- python-docx

## Model Configuration

- Embedding model: `all-MiniLM-L6-v2`
- Generative model: `gemini-3.5-flash`
- Chunk size: 500 characters
- Chunk overlap: 100 characters
- Retrieved chunks: 3

## Repository Contents

- `Incoterms_2020_RAG_Assistant.ipynb`: Complete Colab notebook
- `README.md`: Project overview and instructions
- `requirements.txt`: Required Python packages

## Running the Project

1. Open the notebook in Google Colab.
2. Run the dependency installation cell.
3. Open the Colab Secrets panel.
4. Create a secret named `GEMINI`.
5. Paste your Gemini API key into the secret’s Value field.
6. Enable Notebook access.
7. Run the notebook cells in order.
8. Upload an Incoterms `.docx` document when prompted.
9. Enter a question using the `ask_incoterms()` function.

Example:

```python
print(
    ask_incoterms(
        "Who is responsible for import clearance under DDP?"
    )
)
```

## Example Output

> Based on the provided document, the seller is responsible for import clearance under DDP, including handling and paying for the applicable import-clearance formalities.

## Security

The Gemini API key is stored in Colab Secrets and is not written directly into the notebook or committed to GitHub.

## Document Notice

Source documents are not included in this repository. Users should upload documents they are legally permitted to use.

## Limitations

- The current notebook processes one `.docx` document at a time.
- Answer quality depends on the content and formatting of the uploaded document.
- Retrieved passages may not contain every detail needed to answer a question.
- The assistant is intended for educational and portfolio purposes and does not provide legal advice.

## Author

Beatriz E. Lassise

## Copyright

Copyright @ 2026 Beatriz E. Lassise. All rights reserved. No license is granted for reuse, modification, or redistribution.
