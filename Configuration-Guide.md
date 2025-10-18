# Configuration Guide

This guide covers all configuration options available in the AI Agents System.

## Environment Variables

Create a `.env` file in the project root:

```env
# Required API Keys
OPENAI_API_KEY=your_openai_key
GOOGLE_API_KEY=your_google_key
HUGGINGFACEHUB_API_TOKEN=your_huggingface_key
GROQ_API_KEY=your_groq_key

# Storage Configuration
CHROMADB_PERSIST_DIR=chroma_db

# Logging
LOG_LEVEL=INFO  # Options: DEBUG, INFO, WARNING, ERROR, CRITICAL
```

## LLM Provider Configuration

### OpenAI
```env
OPENAI_MODEL=gpt-4-1106-preview  # Options: gpt-4, gpt-3.5-turbo
OPENAI_TEMPERATURE=0.7           # Range: 0.0-2.0
OPENAI_MAX_TOKENS=4000          # Maximum response length
```

### Google (Gemini)
```env
GOOGLE_MODEL=gemini-pro         # Options: gemini-pro, gemini-pro-vision
GOOGLE_LOCATION=us-central1     # API endpoint location
```

### Groq
```env
GROQ_MODEL=mixtral-8x7b        # Default model
GROQ_MAX_TOKENS=4000           # Maximum response length
```

### HuggingFace
```env
HF_MODEL_ID=mistralai/Mixtral-8x7B-Instruct-v0.1
HF_TASK=text-generation
HF_DEVICE=cuda                 # Options: cuda, cpu
```

## Vector Database Settings

### ChromaDB
```env
CHROMA_DISTANCE_FUNCTION=cosine  # Options: cosine, l2, ip
CHROMA_N_RESULTS=4              # Number of results to return
```

## Document Processing

### PDF Processing
```env
CHUNK_SIZE=1000                # Text chunk size
CHUNK_OVERLAP=200              # Overlap between chunks
MAX_PDF_SIZE=10               # Maximum PDF size in MB
```

### OCR Settings
```env
OCR_LANGUAGE=eng              # Tesseract language
OCR_DPI=300                  # Image DPI for OCR
```

## Logging Configuration

### File Logging
```env
LOG_FILE=agents.log          # Log file path
LOG_FORMAT=%(asctime)s - %(name)s - %(levelname)s - %(message)s
LOG_ROTATION=1d              # Log rotation period
```

### Performance Monitoring
```env
ENABLE_METRICS=true          # Enable performance metrics
METRICS_INTERVAL=60         # Metrics collection interval (seconds)
```

## Rate Limiting

### API Rate Limits
```env
MAX_REQUESTS_PER_MIN=60     # Maximum API requests per minute
RATE_LIMIT_STRATEGY=token   # Options: token, sliding_window
```

## Cache Settings

### Vector Store Cache
```env
CACHE_EMBEDDINGS=true       # Cache embeddings
CACHE_TTL=3600             # Cache time-to-live (seconds)
CACHE_MAX_SIZE=1000        # Maximum cache entries
```

## Advanced Settings

### System Performance
```env
BATCH_SIZE=32              # Batch size for processing
MAX_WORKERS=4              # Maximum worker threads
ASYNC_PROCESSING=true      # Enable async processing
```

### Security
```env
ENABLE_SSL=true           # Enable SSL/TLS
SSL_CERT_PATH=certs/cert.pem
SSL_KEY_PATH=certs/key.pem
```

## Environment-Specific Configurations

### Development
```env
ENV=development
DEBUG=true
VERBOSE_LOGGING=true
```

### Production
```env
ENV=production
DEBUG=false
ENABLE_MONITORING=true
```

### Testing
```env
ENV=testing
USE_MOCK_LLM=true
TEST_DATA_DIR=tests/data
```

## Updating Configuration

1. Edit `.env` file directly
2. Use environment variables to override
3. Use command-line arguments (if implemented)

## Configuration Validation

The system validates configurations on startup:
- Required values presence
- Value type checking
- Range validation
- Path existence

For more details on specific agent configurations, see [Agent Types](Agent-Types).