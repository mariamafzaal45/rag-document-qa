# RAG Document Question Answering

## Overview

This project demonstrates a simple Retrieval-Augmented Generation (RAG) system using Python, LangChain, FAISS, and HuggingFace Embeddings. Instead of answering questions from general knowledge, the system reads a PDF document, retrieves the most relevant information, and uses it to answer user questions.

---

## Project Objective

The main objective of this project is to understand how Retrieval-Augmented Generation (RAG) works by building a document-based question answering system.

The project performs the following tasks:

- Load a PDF document.
- Split the document into smaller text chunks.
- Generate embeddings for each chunk.
- Store the embeddings in a FAISS vector database.
- Retrieve the most relevant content based on a user's question.
- Display the retrieved information.

---

## Technologies Used

- Python 3
- LangChain
- FAISS
- HuggingFace Embeddings
- Sentence Transformers
- PyPDF
- Jupyter Notebook
- Visual Studio Code

---

## File Description

### RAG_Document_QA.ipynb

This notebook contains the complete implementation of the RAG pipeline. It loads the PDF, creates embeddings, stores them in a vector database, and retrieves relevant information for user queries.

### document.pdf

The PDF document used as the knowledge source. Any document between 3 and 10 pages can be used.

### requirements.txt

Lists all Python libraries required to run the notebook.

### README.md

Provides project documentation and setup instructions.

---

## Installation

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code or Jupyter Notebook.
3. Install the required libraries:

```bash
pip install -r requirements.txt
```

---

## Running the Notebook

1. Place your PDF file in the project folder and name it **document.pdf**.
2. Open **RAG_Document_QA.ipynb**.
3. Run each notebook cell from top to bottom.
4. Enter a question when prompted.
5. The notebook retrieves the most relevant sections from the PDF.

---

## Features

- Loads PDF documents.
- Splits documents into smaller chunks.
- Creates vector embeddings.
- Stores vectors using FAISS.
- Retrieves relevant text based on user questions.
- Demonstrates the retrieval stage of a RAG system.

---

## Example Questions

You can ask questions such as:

- What is the main topic of the document?
- What are the key findings?
- Who is the author?
- What recommendations are provided?
- What conclusion is given in the document?

---

## Testing

The notebook was tested using multiple questions based on the uploaded document. The retrieved text was compared with the original PDF to verify that the information matched the document. Any unsupported or hallucinated responses should be identified and documented.

---

## Expected Output

After running the notebook successfully, the system will:

- Load the PDF.
- Create text chunks.
- Generate embeddings.
- Build a FAISS vector database.
- Retrieve the most relevant information for each question.

---

## Conclusion

This project demonstrates how Retrieval-Augmented Generation (RAG) improves the quality of AI responses by grounding answers in a user-provided document. Instead of relying only on pre-trained knowledge, the system retrieves relevant information from the uploaded PDF, making responses more accurate and reliable.
