# API Documentation

## Core Components

### LLM Wrappers

#### Base Interface
All LLM wrappers implement this common interface:

```python
class BaseLLMWrapper:
    """Base interface for LLM providers."""
    
    def generate(self, prompt: str) -> str:
        """Generate text from prompt."""
        raise NotImplementedError
        
    def embed(self, texts: List[str]) -> List[List[float]]:
        """Generate embeddings for texts."""
        raise NotImplementedError
```

#### Provider-Specific Implementations

1. **OpenAI Wrapper**
```python
from wrappers.openai_wrapper import OpenAIWrapper

wrapper = OpenAIWrapper(api_key="your-key")
response = wrapper.generate("Your prompt")
embeddings = wrapper.embed(["Text 1", "Text 2"])
```

2. **Groq Wrapper**
```python
from wrappers.groq_wrapper import GroqWrapper

wrapper = GroqWrapper(api_key="your-key")
response = wrapper.generate("Your prompt")
```

3. **Google (Gemini) Wrapper**
```python
from wrappers.gemini_wrapper import GeminiWrapper

wrapper = GeminiWrapper(api_key="your-key")
response = wrapper.generate("Your prompt")
```

### Agent Components

#### PDF Extractor Agent
```python
from langchain_agents.rag_agent.agents.pdf_extractor_agent import PDFExtractorAgent

extractor = PDFExtractorAgent()
result = extractor.extract("path/to/document.pdf")
```

**Returns**:
```python
{
    "text": str,          # Extracted text content
    "metadata": {         # Document metadata
        "title": str,
        "author": str,
        "pages": int,
        # ...
    }
}
```

#### Processing Agent
```python
from langchain_agents.rag_agent.agents.processing_agent import ProcessingAgent

processor = ProcessingAgent()
processed = processor.process({
    "text": "Your text content",
    "metadata": {}
})
```

**Returns**:
```python
{
    "chunks": List[str],  # Text chunks
    "metadata": Dict      # Processing metadata
}
```

#### Embedding Agent
```python
from langchain_agents.rag_agent.agents.embedding_agent import EmbeddingAgent

embedder = EmbeddingAgent()
embeddings = embedder.embed({
    "chunks": ["Text chunk 1", "Text chunk 2"],
    "metadata": {}
})
```

**Returns**:
```python
{
    "embeddings": List[List[float]],  # Vector embeddings
    "texts": List[str],               # Original texts
    "metadata": Dict                  # Embedding metadata
}
```

#### VectorDB Agent
```python
from langchain_agents.rag_agent.agents.vectordb_agent import VectorDBAgent

vectordb = VectorDBAgent()

# Store embeddings
vectordb.store({
    "embeddings": [[0.1, 0.2], [0.3, 0.4]],
    "texts": ["Text 1", "Text 2"],
    "metadata": {}
})

# Search similar texts
results = vectordb.search("query text", k=3)
```

**Returns**:
```python
{
    "texts": List[str],       # Similar texts
    "distances": List[float], # Similarity scores
    "metadata": List[Dict]    # Associated metadata
}
```

#### RAG Agent
```python
from langchain_agents.rag_agent.agents.rag_agent import RAGAgent
from langchain_agents.rag_agent.llm.llm_caller import LLMCentralCaller

llm = LLMCentralCaller()
rag = RAGAgent(llm)

answer = rag.answer_query("Your question")
```

**Returns**:
```python
str  # Generated answer based on retrieved context
```

### Configuration Classes

#### LLM Configuration
```python
from dataclasses import dataclass

@dataclass
class LLMConfig:
    """LLM provider configuration."""
    model: str
    temperature: float = 0.7
    max_tokens: int = 4000
    top_p: float = 1.0
```

#### Vector Store Configuration
```python
@dataclass
class VectorDBConfig:
    """Vector database configuration."""
    persist_dir: str
    distance_function: str = "cosine"
    n_results: int = 4
```

## Usage Examples

### Complete RAG Pipeline
```python
# Initialize components
extractor = PDFExtractorAgent()
processor = ProcessingAgent()
embedder = EmbeddingAgent()
vectordb = VectorDBAgent()
llm = LLMCentralCaller()
rag = RAGAgent(llm)

# Process document
extracted = extractor.extract("document.pdf")
processed = processor.process(extracted)
embeddings = embedder.embed(processed)
vectordb.store(embeddings)

# Query
answer = rag.answer_query("What is the main topic?")
```

### Custom LLM Integration
```python
from typing import List
from wrappers.base_wrapper import BaseLLMWrapper

class CustomLLMWrapper(BaseLLMWrapper):
    def __init__(self, api_key: str):
        self.api_key = api_key
        # Initialize your LLM client
        
    def generate(self, prompt: str) -> str:
        # Implement generation logic
        pass
        
    def embed(self, texts: List[str]) -> List[List[float]]:
        # Implement embedding logic
        pass
```

## Error Handling

### Common Exceptions
```python
class DocumentError(Exception):
    """Base class for document processing errors."""
    pass

class ExtractionError(DocumentError):
    """Raised when text extraction fails."""
    pass

class EmbeddingError(Exception):
    """Raised when embedding generation fails."""
    pass

class VectorDBError(Exception):
    """Raised when vector database operations fail."""
    pass
```

### Error Handling Example
```python
try:
    extracted = extractor.extract("document.pdf")
except ExtractionError as e:
    logger.error(f"Extraction failed: {e}")
    # Handle error
```

## Advanced Features

### Batch Processing
```python
# Process multiple documents
documents = ["doc1.pdf", "doc2.pdf", "doc3.pdf"]
results = []

for doc in documents:
    extracted = extractor.extract(doc)
    processed = processor.process(extracted)
    embeddings = embedder.embed(processed)
    results.append(embeddings)
```

### Async Support
```python
async def process_document(path: str):
    """Process document asynchronously."""
    extracted = await extractor.extract_async(path)
    processed = await processor.process_async(extracted)
    embeddings = await embedder.embed_async(processed)
    await vectordb.store_async(embeddings)
```

## Performance Optimization

### Caching
```python
from functools import lru_cache

@lru_cache(maxsize=100)
def get_embedding(text: str) -> List[float]:
    """Cache embeddings for frequently used texts."""
    return embedder.embed({"chunks": [text]})["embeddings"][0]
```

### Batch Size Optimization
```python
def process_large_document(text: str, batch_size: int = 32):
    """Process large documents in batches."""
    chunks = processor.chunk_text(text)
    embeddings = []
    
    for i in range(0, len(chunks), batch_size):
        batch = chunks[i:i + batch_size]
        batch_embeddings = embedder.embed({"chunks": batch})
        embeddings.extend(batch_embeddings["embeddings"])
        
    return embeddings
```

## Security Considerations

### API Key Management
- Store keys in environment variables
- Rotate keys regularly
- Use key permissions wisely

### Data Protection
- Implement rate limiting
- Validate input data
- Sanitize user queries
- Log access patterns

## Monitoring and Logging

### Performance Metrics
```python
import time
from contextlib import contextmanager

@contextmanager
def measure_time(operation: str):
    """Measure operation execution time."""
    start = time.time()
    yield
    duration = time.time() - start
    logger.info(f"{operation} took {duration:.2f} seconds")
```

### Usage Example
```python
with measure_time("document_processing"):
    extracted = extractor.extract("document.pdf")
    processed = processor.process(extracted)
```

For more detailed information about specific components, refer to their respective documentation in the codebase.