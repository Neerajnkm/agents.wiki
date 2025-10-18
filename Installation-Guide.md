# Installation Guide

This guide covers the complete installation process for the AI Agents System.

## Prerequisites

### System Requirements
- **CPU**: Multi-core processor (4+ cores recommended)
- **RAM**: Minimum 8GB (16GB+ recommended)
- **Storage**: 1GB free space minimum
- **GPU**: Optional but recommended
- **Internet**: Required for API calls

### Software Requirements
- Python 3.12 or higher
- Git
- System dependencies for document processing

## System Dependencies

### Ubuntu/Debian
```bash
sudo apt-get update
sudo apt-get install -y tesseract-ocr poppler-utils
```

### CentOS/RHEL
```bash
sudo yum install -y tesseract poppler-utils
```

### macOS
```bash
brew install tesseract poppler
```

## Installation Steps

1. Clone the Repository
```bash
git clone https://github.com/Neerajnkm/agents.git
cd Agents
```

2. Set up Virtual Environment
```bash
python -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
```

3. Install Dependencies
```bash
python update_root_requirements.py
pip install -r requirements.txt
```

4. Environment Configuration
Create a `.env` file in the root directory:
```env
OPENAI_API_KEY=your_openai_key
GOOGLE_API_KEY=your_google_key
HUGGINGFACEHUB_API_TOKEN=your_huggingface_key
GROQ_API_KEY=your_groq_key
CHROMADB_PERSIST_DIR=chroma_db
LOG_LEVEL=INFO
```

## Verify Installation

1. Check Environment
```bash
python -c "import langchain; print(langchain.__version__)"
```

2. Test RAG Agent
```bash
python -m langchain_agents.rag_agent.main
```

## Troubleshooting

### Common Issues

1. **ModuleNotFoundError**
   - Ensure virtual environment is activated
   - Run `pip install -r requirements.txt` again

2. **API Key Errors**
   - Verify `.env` file exists and contains valid keys
   - Check API key permissions and quotas

3. **ChromaDB Errors**
   - Ensure CHROMADB_PERSIST_DIR exists and is writable
   - Check system has sufficient disk space

For more issues, see the [Troubleshooting](Troubleshooting) guide.