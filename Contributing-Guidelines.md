# Contributing Guidelines

Thank you for your interest in contributing to the AI Agents System! This guide will help you understand our development process and standards.

## 📋 Table of Contents
- [Code of Conduct](#code-of-conduct)
- [Getting Started](#getting-started)
- [Development Workflow](#development-workflow)
- [Pull Request Process](#pull-request-process)
- [Coding Standards](#coding-standards)
- [Testing Guidelines](#testing-guidelines)
- [Documentation](#documentation)

## Code of Conduct

### Our Standards
- Use welcoming and inclusive language
- Be respectful of differing viewpoints
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards other community members

### Unacceptable Behavior
- Trolling, insulting/derogatory comments
- Public or private harassment
- Publishing others' private information
- Other conduct which could reasonably be considered inappropriate

## Getting Started

1. Fork the Repository
```bash
git clone https://github.com/<your-username>/Agents.git
cd Agents
```

2. Create a Development Branch
```bash
git checkout -b feature/your-feature-name
```

3. Set Up Development Environment
```bash
python -m venv env
source env/bin/activate  # On Windows: env\Scripts\activate
python update_root_requirements.py
pip install -r requirements.txt
```

## Development Workflow

### 1. Project Structure
Follow the established project structure:
```
Agents/
├── langchain_agents/      # Framework-specific implementations
├── wrappers/             # LLM provider wrappers
├── chroma_db/            # Vector database storage
└── requirements.txt      # Project dependencies
```

### 2. Code Organization
- Keep files focused and single-purpose
- Use meaningful directory names
- Follow the existing pattern for new agents

### 3. Version Control
- Make atomic commits
- Write clear commit messages
- Keep branches up to date with main

## Pull Request Process

1. **Before Creating a PR**
   - Update documentation
   - Add/update tests
   - Run test suite
   - Check code formatting
   - Update requirements if needed

2. **PR Description Template**
```markdown
## Description
[Describe your changes here]

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Documentation update
- [ ] Performance improvement
- [ ] Code cleanup

## Testing
- [ ] Unit tests added/updated
- [ ] Integration tests added/updated
- [ ] Manual testing performed

## Documentation
- [ ] README updated
- [ ] Wiki pages updated
- [ ] Code comments added
- [ ] API documentation updated
```

3. **Review Process**
   - Address reviewer comments
   - Keep discussions constructive
   - Update PR as needed
   - Squash commits when ready

## Coding Standards

### Python Standards
- Follow PEP 8 guidelines
- Use type hints
- Maximum line length: 88 characters
- Use descriptive variable names

### Code Formatting
```bash
# Install development dependencies
pip install black isort mypy pytest

# Format code
black .
isort .

# Type checking
mypy .
```

### Documentation Standards
- Use docstrings for all public functions/classes
- Update README.md when needed
- Keep wiki documentation current
- Add examples for complex features

### Example Documentation Format
```python
def process_document(path: str) -> Dict[str, Any]:
    """
    Process a document and extract relevant information.

    Args:
        path (str): Path to the document file

    Returns:
        Dict[str, Any]: Extracted information dictionary

    Raises:
        FileNotFoundError: If document doesn't exist
        ValueError: If document format is invalid
    """
    pass
```

## Testing Guidelines

### 1. Test Structure
- Place tests in `tests/` directory
- Match test file names with source files
- Use descriptive test names

### 2. Test Categories
- Unit tests for individual components
- Integration tests for workflows
- Performance tests for benchmarks

### 3. Writing Tests
```python
def test_feature_functionality():
    """Test feature under normal conditions."""
    # Arrange
    input_data = ...
    
    # Act
    result = feature(input_data)
    
    # Assert
    assert result == expected
```

### 4. Running Tests
```bash
# Run all tests
pytest

# Run with coverage
pytest --cov=.

# Run specific test file
pytest tests/test_specific.py
```

## Documentation

### 1. Code Documentation
- Add docstrings to all public interfaces
- Include usage examples
- Document exceptions and edge cases

### 2. README Updates
- Keep feature list current
- Update installation steps
- Document new configuration options

### 3. Wiki Documentation
- Update relevant wiki pages
- Add new pages for major features
- Keep examples up to date

## Questions & Support

- Create GitHub issues for bugs
- Use discussions for questions
- Check existing issues first

## License

By contributing, you agree that your contributions will be licensed under the same MIT License that covers the project.