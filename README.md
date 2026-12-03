# EPINET Manual Assistant

A CPU-only retrieval-augmented generation (RAG) chatbot built during an internship at Oil and Natural Gas Corporation (ONGC). It answers questions about a technical PDF in a Streamlit chat interface and prompts the model to include page numbers so readers can check the source. Document indexing, retrieval, reranking, and answer generation run locally once the packages and model files are in place.

## How it works

| Stage | Implementation |
|---|---|
| Ingest | PyPDF2 extracts selectable text and records the PDF page number. |
| Chunk | LangChain splits the text into 1,500-character chunks with 300 characters of overlap. |
| Index | all-MiniLM-L6-v2 creates embeddings on the CPU. Chroma stores the vectors and page metadata locally. |
| Retrieve | Chroma retrieves five candidate chunks. A local cross-encoder reranks them and passes up to three to the model. |
| Answer | TinyLlama 1.1B Chat (Q4_K_M GGUF) generates a response through `llama-cpp-python`. Streamlit displays it and keeps chat history for the session. |

## Run locally

Use the directory containing `epinet.py` as your working directory. The original project used Python 3.9. The commands below use the dependencies imported by the app and preserve the original LangChain and Chroma versions. The archived `requirements.txt` contains mismatched PyTorch and torchvision pins, so use the smaller install below for a clean environment.

```powershell
py -3.9 -m venv .venv
.\.venv\Scripts\python.exe -m pip install --upgrade pip
.\.venv\Scripts\python.exe -m pip install torch==2.0.1 --index-url https://download.pytorch.org/whl/cpu
.\.venv\Scripts\python.exe -m pip install numpy==1.26.4 streamlit==1.43.2 PyPDF2==3.0.1 chromadb==0.6.3 langchain==0.3.21 langchain-community==0.3.20 langchain-text-splitters==0.3.7 sentence-transformers==3.0.0 transformers==4.39.0 llama-cpp-python==0.3.8
```

If pip builds `llama-cpp-python` from source on Windows, it needs a C++ compiler and build tools.

Place these files before launching:

| Path | What to provide |
|---|---|
| `EPINET MANUAL.pdf` | A text-based PDF you have permission to use. For a public demo, use a shareable sample and set `PDF_PATH` in `epinet.py` to its filename. |
| `logo.png` | A local image for the header. Use a neutral image for a public demo if needed. |
| `models/TinyLlama-1.1B-Chat-v1.0.Q4_K_M.gguf` | The [TinyLlama Q4_K_M GGUF](https://huggingface.co/TheBloke/TinyLlama-1.1B-Chat-v1.0-GGUF). Rename the download to match the configured path on case-sensitive systems. |
| `models/all-MiniLM-L6-v2/` | The complete [all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) model and tokenizer directory. |
| `models/bge-reranker-new/` | A local BGE cross-encoder model directory with its weights, configuration, and tokenizer. The code refers to this folder through `RERANKER_PATH`. |

```powershell
.\.venv\Scripts\python.exe -m streamlit run epinet.py
```

Open the local address printed by Streamlit. The first run builds `chroma_db/` from the PDF. If you change the document or embedding model, stop the app and move the old index out of the project directory before restarting. Otherwise, the app reuses the existing index.

For a quick demo, ask a question whose answer you can find in the sample PDF, then check the page referenced in the response. The app extracts text directly, so scanned PDFs need OCR first. Treat generated answers and page references as pointers to verify against the document.

## Publishing the repository

Include the application code and setup instructions. Keep the ONGC manual, its Chroma index, and any internal reports or branded assets out of the public repository unless you have permission to share them. Keep model weights, the local virtual environment, and build outputs outside Git.
