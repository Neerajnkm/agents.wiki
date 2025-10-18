# Troubleshooting Guide

## Common Issues and Solutions

### Installation Issues

#### ModuleNotFoundError
**Problem**: Missing dependencies when running the agent
```
ModuleNotFoundError: No module named 'langchain'
```

**Solutions**:
1. Verify virtual environment is activated
2. Reinstall dependencies:
   ```bash
   pip install -r requirements.txt
   ```
3. Check Python version compatibility (requires 3.12+)

#### OCR/PDF Processing Issues
**Problem**: PDF extraction fails or produces garbled text

**Solutions**:
1. Verify system dependencies:
   - Check Tesseract installation
   - Verify Poppler installation
   - Ensure proper permissions
2. Check PDF file:
   - Verify file isn't corrupted
   - Ensure file is text-based or properly scanned
3. Adjust OCR settings in configuration

### Vector Database Issues

#### ChromaDB Connection Errors
**Problem**: Cannot connect to or write to ChromaDB

**Solutions**:
1. Check persistence directory:
   - Verify path exists
   - Ensure write permissions
   - Check disk space
2. Clear corrupted database:
   - Backup `chroma_db` folder
   - Delete and recreate database
3. Verify ChromaDB version compatibility

#### Embedding Issues
**Problem**: Embedding generation fails or crashes

**Solutions**:
1. Check API keys and quotas
2. Reduce batch size
3. Monitor memory usage
4. Use chunking for large documents

### LLM API Issues

#### Rate Limiting
**Problem**: Hitting API rate limits

**Solutions**:
1. Implement backoff strategy
2. Check API quota
3. Switch providers temporarily
4. Optimize request batching

#### API Authentication
**Problem**: API key authentication failures

**Solutions**:
1. Verify key in `.env`
2. Check key permissions
3. Rotate API keys
4. Check provider status

### Performance Issues

#### High Memory Usage
**Problem**: System consuming excessive memory

**Solutions**:
1. Adjust chunk size
2. Implement batch processing
3. Clear cache periodically
4. Monitor memory usage

#### Slow Processing
**Problem**: Document processing taking too long

**Solutions**:
1. Optimize chunk size
2. Enable async processing
3. Use batch operations
4. Check system resources

### Configuration Issues

#### Environment Variables
**Problem**: Missing or incorrect environment configuration

**Solutions**:
1. Copy `.env.example` to `.env`
2. Set all required variables
3. Check variable names
4. Verify file permissions

#### Path Issues
**Problem**: File not found errors

**Solutions**:
1. Use absolute paths
2. Check directory structure
3. Verify file permissions
4. Create missing directories

## Debugging Steps

### 1. Check Logs
```bash
tail -f agents.log
```

### 2. Enable Debug Mode
Set in `.env`:
```env
LOG_LEVEL=DEBUG
```

### 3. Run Diagnostics
```python
python -m langchain_agents.rag_agent.main --diagnose
```

### 4. Monitor Resources
- Check CPU usage
- Monitor memory
- Watch disk space
- Track API usage

## Getting Help

### 1. Check Documentation
- Review relevant wiki pages
- Check configuration guide
- Read development guide

### 2. Common Solutions
- Clear cache
- Restart services
- Update dependencies
- Check system requirements

### 3. Support Channels
- Create GitHub issue
- Check existing issues
- Review FAQ section

For configuration options, see [Configuration Guide](Configuration-Guide).