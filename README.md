# GenAiChatbotRAG

This is a Python Streamlit application where a user uploads a text-based PDF file and asks questions about the PDF content. The chatbot answers only from the uploaded PDF content.

## Prerequisites

- Python 3.10 or newer
- An OpenAI API key

## Setup

1. Open PowerShell in the project folder:

   ```powershell
   cd Relative Path to \GenAiChatbotRAG, like C:/folder/folder/.../GenAiChatbotRAG
   ```

2. Create a virtual environment if one does not already exist:

   ```powershell
   python -m venv .venv
   ```

3. Activate the virtual environment:

   ```powershell
   .\.venv\Scripts\Activate.ps1
   ```

   If PowerShell blocks activation, run this first:

   ```powershell
   Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
   ```

   Then activate the virtual environment again.

4. Install the required packages:

   ```powershell
   pip install -r requirements.txt
   ```

5. Create or update the `.env` file in the project root:

   ```env
   OPENAI_API_KEY=your_openai_api_key_here
   ```

## Run The App

Start the Streamlit app:

```powershell
python -m streamlit run ragchatbot.py
```

Streamlit will print a local URL. Open it in your browser, usually:

```text
http://localhost:8501
```

Upload a PDF from the sidebar, then enter your question in the text box.
