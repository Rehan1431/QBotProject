# QBot Project 🤖

A Retrieval-Augmented Generation (RAG) Question-Answering bot built with Python. This application processes PDF documents and allows users to ask questions about the content using IBM Watsonx and LangChain. It features a user-friendly web interface powered by Gradio.

## Features
* **Document Processing:** Reads and extracts text from PDFs using `pypdf`.
* **Vector Database:** Stores and retrieves document embeddings locally using `ChromaDB`.
* **AI Integration:** Powered by `ibm-watsonx-ai` and `langchain` for highly accurate, context-aware answers.
* **Web UI:** Interactive chat interface built with `gradio`.

## Prerequisites
* **Python 3.11 or 3.12** (Note: Python 3.13+ is not currently recommended due to AI library compatibility).
* An IBM Cloud / Watsonx account with valid API credentials.

## Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Rehan1431/QBotProject.git](https://github.com/Rehan1431/QBotProject.git)
   cd QBotProject
