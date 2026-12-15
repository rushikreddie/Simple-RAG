
<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:020617,30:1D4ED8,70:06B6D4,100:7C3AED&height=250&section=header&text=Simple%20RAG&fontSize=75&fontColor=ffffff&fontAlignY=38&desc=Retrieval%20Augmented%20Generation%20%7C%20Chat%20With%20Your%20PDFs&descSize=17&descAlignY=60&animation=fadeIn" width="100%"/>

<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=600&size=22&duration=3000&pause=1000&color=38BDF8&center=true&vCenter=true&width=700&lines=Ask+questions+from+your+PDF+documents;Retrieve+relevant+information+with+RAG;Generate+context-aware+AI+answers;Powered+by+LlamaIndex+%26+Ollama" />

<br/>

<p>
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/Streamlit-FF4B4B?style=for-the-badge&logo=streamlit&logoColor=white"/>
  <img src="https://img.shields.io/badge/LlamaIndex-7C3AED?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Ollama-000000?style=for-the-badge"/>
  <img src="https://img.shields.io/badge/Qdrant-DC244C?style=for-the-badge&logo=qdrant&logoColor=white"/>
</p>

### 🚀 An AI-powered document question-answering system using Retrieval-Augmented Generation.

[Features](#-features) • [Architecture](#-architecture) • [Installation](#-installation) • [Usage](#-usage) • [Future Improvements](#-future-improvements)

</div>

---

## 🌟 About The Project

**Simple-RAG** is a Retrieval-Augmented Generation (RAG) application that allows users to interact with PDF documents using natural language.

Instead of manually searching through lengthy documents, users can upload PDFs, ask questions, retrieve relevant information, and receive AI-generated answers based on the document context.

The project explores two RAG implementations:

- **Streamlit Application:** An interactive PDF question-answering application.
- **Jupyter Notebook:** A RAG pipeline exploring Qdrant vector storage and cross-encoder reranking.

The objective is to understand how modern AI applications combine document processing, embeddings, vector search, retrieval, and Large Language Models.

## ✨ Features

<table>
<tr>
<td width="50%">

### 📄 PDF Processing
- Upload PDF documents.
- Extract document content.
- Process documents for retrieval.
- Work with multiple PDF files in the notebook.

</td>
<td width="50%">

### 🧠 Intelligent Retrieval
- Generate text embeddings.
- Retrieve relevant document context.
- Perform semantic search.
- Experiment with reranking.

</td>
</tr>
<tr>
<td width="50%">

### 🤖 Local LLM
- Powered by Ollama.
- Uses Llama 3.2 1B.
- Context-aware responses.
- Streaming AI output.

</td>
<td width="50%">

### 💬 Interactive Interface
- Streamlit-based interface.
- Conversational question answering.
- Chat history using session state.
- Simple PDF upload experience.

</td>
</tr>
</table>

## 🏗️ Architecture

<div align="center">

### Retrieval-Augmented Generation Workflow

</div>

```mermaid
flowchart TD
    A["📄 PDF Document"] --> B["Document Loading"]
    B --> C["Text Extraction"]
    C --> D["Text Chunking"]
    D --> E["Embedding Generation"]
    E --> F["Vector Index / Qdrant"]
    
    G["👤 User Question"] --> H["Query Embedding"]
    H --> I["Semantic Retrieval"]
    F --> I
    
    I --> J["Relevant Context"]
    J --> K["Cross-Encoder Reranking"]
    K --> L["Llama 3.2 via Ollama"]
    L --> M["💬 AI Generated Answer"]

    style A fill:#1d4ed8,color:#fff
    style M fill:#059669,color:#fff
    style L fill:#7c3aed,color:#fff
```

> Note: The cross-encoder reranking stage is explored in the notebook pipeline. It is not currently integrated into the Streamlit application's query engine.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| Python | Core programming language |
| Streamlit | Interactive web application |
| LlamaIndex | RAG orchestration |
| Ollama | Local LLM execution |
| Llama 3.2 1B | Language model |
| Hugging Face | Embedding model |
| BAAI/bge-large-en-v1.5 | Text embeddings |
| Qdrant | Vector database in notebook |
| Sentence Transformers | Cross-encoder reranking |
| Jupyter Notebook | Experimentation |

## 📂 Project Structure

```text
Simple-RAG/
│
├── app.py
│   └── Streamlit PDF Chat Application
│
├── notebook.ipynb
│   └── RAG Pipeline with Qdrant and Reranking
│
├── docs/
│   └── PDF Documents for Notebook
│
├── qdrant_data/
│   └── Local Vector Database Storage
│
├── .gitignore
├── LICENSE
└── README.md
```

## ⚙️ Installation

### 1. Clone the Repository

```bash
git clone https://github.com/rushikreddie/Simple-RAG.git

cd Simple-RAG
```

### 2. Create a Virtual Environment

**macOS / Linux**

```bash
python3 -m venv .venv

source .venv/bin/activate
```

**Windows**

```bash
python -m venv .venv

.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
python -m pip install --upgrade pip

pip install streamlit llama-index-core llama-index-llms-ollama llama-index-embeddings-huggingface ipython sentence-transformers
```

For the Qdrant notebook:

```bash
pip install qdrant-client llama-index-vector-stores-qdrant llama-index-readers-file jupyterlab
```

### 4. Install Ollama

Download Ollama:

https://ollama.com/download

Pull the Llama 3.2 model:

```bash
ollama pull llama3.2:1b
```

Ensure Ollama is running locally before launching the application.

## 🚀 Usage

### Run the Streamlit Application

```bash
streamlit run app.py
```

Open your browser:

```text
http://localhost:8501
```

### Run the Jupyter Notebook

Place your PDF documents inside the `docs/` directory.

Launch Jupyter:

```bash
jupyter lab
```

Open:

```text
notebook.ipynb
```

Execute the notebook cells in order to explore document loading, embeddings, Qdrant storage, retrieval, reranking, and response generation.

## 🔍 How RAG Works

**1. Document Loading**

The PDF document is loaded and its text is extracted.

**2. Chunking**

The document is divided into smaller text chunks for efficient retrieval.

**3. Embedding Generation**

The embedding model converts text into numerical vector representations.

**4. Vector Storage**

The generated embeddings are indexed for similarity-based retrieval. The notebook explores persistent local Qdrant storage.

**5. Retrieval**

When a user asks a question, the system searches for relevant document context.

**6. Reranking**

The notebook experiments with a cross-encoder to improve the ordering of retrieved passages.

**7. Response Generation**

The retrieved context is passed to Llama 3.2 through Ollama to generate a natural-language answer.

## 🧪 Models Used

| Model | Application |
|---|---|
| `llama3.2:1b` | Local language generation |
| `BAAI/bge-large-en-v1.5` | Text embeddings |
| `cross-encoder/ms-marco-MiniLM-L-2-v2` | Document reranking |

## ⚠️ Current Limitations

- The Streamlit application builds an index from the uploaded PDF.
- Persistent Qdrant storage is explored separately in the notebook.
- The Streamlit application does not currently use the notebook's cross-encoder reranker.
- Large documents may require additional processing time and memory.
- Generated answers should be verified against the original documents.

## 🔮 Future Improvements

- [ ] Integrate Qdrant with the Streamlit application.
- [ ] Support multiple PDF uploads.
- [ ] Add document-level source citations.
- [ ] Integrate cross-encoder reranking into the application.
- [ ] Add conversational memory.
- [ ] Improve retrieval accuracy.
- [ ] Add document management and deletion.
- [ ] Deploy the application to a cloud platform.
- [ ] Add Docker support.
- [ ] Add automated testing and dependency version management.

## 🤝 Contributing

Contributions are welcome!

1. Fork this repository.
2. Create a feature branch.

```bash
git checkout -b feature/NewFeature
```

3. Commit your changes.

```bash
git commit -m "Add new feature"
```

4. Push your branch.

```bash
git push origin feature/NewFeature
```

5. Open a Pull Request.

## 👨‍💻 Author

<div align="center">

### Rushik Reddy

AI/ML Engineer | Generative AI | RAG | Python

<a href="https://github.com/rushikreddie">
  <img src="https://img.shields.io/badge/GitHub-rushikreddie-181717?style=for-the-badge&logo=github"/>
</a>

</div>

## ⭐ Support

If you find this project useful, consider giving it a ⭐ on GitHub!

<div align="center">

<img src="https://capsule-render.vercel.app/api?type=waving&color=0:7C3AED,50:06B6D4,100:020617&height=130&section=footer" width="100%"/>

### Built with ❤️ using Python, LlamaIndex and Ollama

**Turning documents into conversations.**

</div>
