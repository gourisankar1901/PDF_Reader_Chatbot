
# Chat with Multiple PDFs using Gemini & LangChain

This is a Streamlit web application that allows you to upload multiple PDF documents and ask questions about their content. It leverages the power of Google's Gemini Pro Large Language Model (LLM) through the LangChain framework to provide context-aware answers based solely on the information within the provided documents.

## Features

-   **Multiple PDF Upload:** Upload and process several PDF documents at once.
-   **Interactive Chat Interface:** Ask questions in a natural, conversational manner.
-   **Powered by Google Gemini Pro:** Utilizes a state-of-the-art LLM for generating accurate and detailed answers.
-   **High-Performance Embeddings:** Uses Hugging Face's `sentence-transformers/all-MiniLM-L6-v2` for efficient and effective text embedding.
-   **Context-Aware Responses:** The model is instructed to answer questions *only* from the context of the uploaded documents, preventing hallucinations or external information.
-   **Conversation History:** View the history of your current session's questions and answers.
-   **Export Conversation:** Download your entire conversation history as a CSV file for your records.
-   **User-Friendly UI:** Simple and intuitive interface built with Streamlit, including options to reset the conversation.

## Tech Stack

-   **Frontend:** Streamlit
-   **LLM Framework:** LangChain
-   **LLM:** Google Gemini Pro (`gemini-2.0-flash`)
-   **Embeddings:** Hugging Face Sentence Transformers
-   **Vector Store:** FAISS (Facebook AI Similarity Search)
-   **PDF Processing:** PyPDF2
-   **Data Handling:** Pandas

## How It Works

The application follows a Retrieval-Augmented Generation (RAG) pipeline:

1.  **PDF Loading:** The text is extracted from your uploaded PDF files.
2.  **Text Chunking:** The extracted text is split into smaller, manageable chunks.
3.  **Embedding:** Each text chunk is converted into a numerical vector (embedding) using the Hugging Face model. These embeddings capture the semantic meaning of the text.
4.  **Vector Storage:** The embeddings are stored in a FAISS vector store, which allows for extremely fast similarity searches.
5.  **Question Answering:** When you ask a question:
    -   Your question is also converted into an embedding.
    -   The vector store finds the text chunks from the PDFs that are most semantically similar to your question.
    -   These relevant chunks (the "context") and your original question are passed to the Gemini Pro model.
    -   The model generates a response based on the provided context.


## Setup and Installation

Follow these steps to run the application on your local machine.

### 1. Prerequisites

-   Python 3.8 or higher
-   `pip` package manager

### 2. Clone the Repository

Clone this project repository to your local machine.

### 3. Create a Virtual Environment (Recommended)

It's a best practice to create a virtual environment to keep your project dependencies isolated.



**On Windows:**
python -m venv venv
.\venv\Scripts\activate


### 4. Install Dependencies

Create a file named `requirements.txt` in your project directory and paste the following content into it:

Now, install all the required packages using pip:

pip install -r requirements.txt


### 5. Get a Google API Key

This application requires a Google API key to access the Gemini model.

1.  Go to the [Google AI Studio](https://ai.google.dev/).
2.  Sign in with your Google account.
3.  Click on **"Get API key"** and create a new API key in a new project.
4.  Copy the key. You will need to paste this into the application's sidebar.

## How to Run the Application

1.  Save the Python script provided in the prompt
2.  Open your terminal or command prompt.
3.  Navigate to the directory where you saved script and `requirements.txt`.
4.  Ensure your virtual environment is activated.
5.  Run the following command:

    streamlit run app.py

6.  Your web browser should automatically open with the application running.

## How to Use the Application

1.  **Enter API Key:** Paste your Google API Key into the text input box in the sidebar.
2.  **Upload PDFs:** Click "Browse files" to upload one or more PDF documents.
3.  **Process Files:** Click the "Submit & Process" button. Wait for the success message.
4.  **Ask a Question:** Type your question into the main text input field and press Enter.
5.  **View Results:** The answer will be displayed in the chat interface below. Your conversation history will build up as you ask more questions.
6.  **Download History:** To save your session, click the "Download conversation history as CSV file" button in the sidebar.