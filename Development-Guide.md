# Development Guide

This guide provides detailed instructions for developers who want to contribute to or extend the AI Agents System.

## Development Setup

1. Fork and clone the repository
2. Set up development environment following the [Installation Guide](Installation-Guide)
3. Install additional development tools:
   ```bash
   pip install pytest pytest-cov black isort mypy
   ```

## Project Structure

### Core Components
```
langchain_agents/
├── rag_agent/           # RAG implementation
│   ├── agents/         # Agent components
│   │   ├── embedding_agent.py
│   │   ├── logger_agent.py
│   │   ├── pdf_extractor_agent.py
│   │   ├── processing_agent.py
│   │   ├── rag_agent.py
│   │   └── vectordb_agent.py
│   └── llm/           # LLM interface
│       └── llm_caller.py

wrappers/               # LLM provider wrappers
├── openai_wrapper.py
├── groq_wrapper.py
├── huggingface_wrapper.py
├── gemini_wrapper.py
└── llama_wrapper.py
```

## Adding a New Agent

1. Create agent directory structure:
```
your_agent_name/
├── __init__.py
├── main.py
├── README.md
├── requirements.txt
├── agents/
└── config/
```

2. Implement core components:
   - Agent logic in `agents/`
   - Configuration in `config/`
   - Entry point in `main.py`
   - Package exports in `__init__.py`

3. Update root requirements:
```bash
python update_root_requirements.py
```

## Adding LLM Providers

1. Create new wrapper in `wrappers/`:
```python
from typing import Dict, List, Optional

class NewProviderWrapper:
    def __init__(self, api_key: str):
        self.api_key = api_key
        # Initialize provider client

    def generate(self, prompt: str) -> str:
        # Implement generation logic
        pass

    def embed(self, texts: List[str]) -> List[List[float]]:
        # Implement embedding logic
        pass
```

2. Add provider-specific error handling
3. Implement rate limiting if needed
4. Add API key to `.env` template

## Code Style

- Follow PEP 8 guidelines
- Use type hints
- Document classes and functions
- Keep functions focused and small
- Write descriptive variable names

### Code Formatting
```bash
# Format code
black .

# Sort imports
isort .

# Type checking
mypy .
```

## Testing

### Unit Tests
Create tests in `tests/` directory:
```python
def test_agent_functionality():
    # Setup
    agent = YourAgent()
    
    # Test
    result = agent.process()
    
    # Assert
    assert result is not None
```

### Integration Tests
Test agent interactions:
```python
def test_agent_pipeline():
    # Test complete pipeline
    pass
```

### Running Tests
```bash
pytest tests/
pytest --cov=. tests/  # With coverage
```

## Documentation

1. Add docstrings to all public functions:
```python
def process_document(path: str) -> Dict:
    """
    Process a document and extract relevant information.

    Args:
        path (str): Path to the document

    Returns:
        Dict: Extracted information
    """
    pass
```

2. Update README.md
3. Add examples in docstrings
4. Document configuration options

## Debugging

1. Use logging:
```python
import logging

logging.basicConfig(level=logging.INFO)
logger = logging.getLogger(__name__)

logger.debug("Debug message")
logger.info("Info message")
logger.warning("Warning message")
```

2. Debug ChromaDB issues:
   - Check persistence directory
   - Verify embeddings format
   - Monitor memory usage

3. Debug LLM issues:
   - Verify API keys
   - Check rate limits
   - Monitor token usage

## Performance Tips

1. Optimize text chunking:
   - Adjust chunk size
   - Use overlap strategically
   - Monitor embedding costs

2. Vector search optimization:
   - Index properly
   - Use appropriate distance metrics
   - Implement caching

3. Memory management:
   - Clear unused embeddings
   - Monitor RAM usage
   - Implement batch processing

## Deployment

1. Prepare for production:
   - Secure API keys
   - Set up monitoring
   - Configure logging
   - Set up backup system

2. Docker deployment:
   - Use multi-stage builds
   - Optimize container size
   - Set resource limits

## Common Issues

1. Memory Issues:
   - Implement batch processing
   - Monitor memory usage
   - Clear cache periodically

2. API Rate Limits:
   - Implement exponential backoff
   - Use token bucket algorithm
   - Monitor usage

3. Performance Issues:
   - Profile code
   - Optimize bottlenecks
   - Use async where appropriate

For more details, see the [Troubleshooting](Troubleshooting) guide.