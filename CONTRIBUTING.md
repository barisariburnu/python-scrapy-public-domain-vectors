# Contributing to Public Domain Vectors Scraper

First off, thank you for considering contributing to Public Domain Vectors Scraper! It's people like you that make this tool better for everyone.

## Code of Conduct

By participating in this project, you are expected to uphold our Code of Conduct: be respectful, inclusive, and considerate of others.

## How Can I Contribute?

### Reporting Bugs

Before creating bug reports, please check the existing issues to avoid duplicates. When you create a bug report, include as many details as possible:

**Bug Report Template:**

```markdown
**Describe the bug**
A clear and concise description of what the bug is.

**To Reproduce**
Steps to reproduce the behavior:
1. Run command '...'
2. Set configuration '...'
3. See error

**Expected behavior**
A clear and concise description of what you expected to happen.

**Screenshots/Logs**
If applicable, add screenshots or log output to help explain your problem.

**Environment:**
 - OS: [e.g. Ubuntu 22.04, Windows 11]
 - Python Version: [e.g. 3.10.5]
 - Scrapy Version: [e.g. 2.11.0]
 - MongoDB Version: [e.g. 6.0]

**Additional context**
Add any other context about the problem here.
```

### Suggesting Enhancements

Enhancement suggestions are tracked as GitHub issues. When creating an enhancement suggestion, include:

- **Clear title and description** of the suggested enhancement
- **Use case**: Explain why this enhancement would be useful
- **Possible implementation**: If you have ideas on how to implement it
- **Alternatives considered**: List any alternative solutions you've considered

### Pull Requests

1. **Fork the repository** and create your branch from `main`
2. **Make your changes** following the code style guidelines
3. **Test your changes** thoroughly
4. **Update documentation** if needed
5. **Write clear commit messages**
6. **Submit a pull request**

## Development Setup

1. Fork and clone the repository:
   ```bash
   git clone https://github.com/barisariburnu/python-scrapy-public-domain-vectors.git
   cd python-scrapy-public-domain-vectors
   ```

2. Create a virtual environment and install dependencies:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Set up your `.env` file:
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Code Style Guidelines

### Python Code Style

- Follow [PEP 8](https://www.python.org/dev/peps/pep-0008/) style guide
- Use 4 spaces for indentation (no tabs)
- Maximum line length: 100 characters
- Use descriptive variable names
- Add docstrings to functions and classes

**Example:**

```python
def download_vector(url: str, save_path: str) -> bool:
    """
    Download a vector file from the given URL.
    
    Args:
        url: The URL of the vector file
        save_path: Path where the file should be saved
        
    Returns:
        bool: True if download successful, False otherwise
    """
    try:
        # Implementation here
        return True
    except Exception as ex:
        print(f"Error downloading {url}: {ex}")
        return False
```

### Commit Messages

- Use the present tense ("Add feature" not "Added feature")
- Use the imperative mood ("Move cursor to..." not "Moves cursor to...")
- Limit the first line to 72 characters or less
- Reference issues and pull requests after the first line

**Examples:**

```
Add support for custom categories

- Allow users to specify custom categories via config
- Update documentation with example usage
- Fixes #123
```

## Project Structure

Understanding the project structure will help you contribute effectively:

```
publicdomainvectors/
├── spiders/              # Scrapy spiders
│   └── publicdomainvectors.py
├── items.py             # Item definitions and processing logic
├── pipelines.py         # Data pipelines
├── settings.py          # Scrapy settings and configuration
├── middlewares.py       # Custom middlewares
└── user_agents.py       # User agent rotation
```

## Testing

Before submitting a pull request:

1. **Test basic functionality**:
   ```bash
   python main.py
   ```

2. **Test with different configurations**:
   - Test with MONGO_URI
   - Test with MONGO_USERNAME/MONGO_PASSWORD
   - Test with custom DATA_PATH

3. **Test edge cases**:
   - Empty/missing configuration
   - Invalid URLs
   - Network errors
   - Corrupted files

## Documentation

- Update the README.md if you change functionality
- Update CHANGELOG.md following the format
- Add inline comments for complex logic
- Update docstrings if you modify function signatures

## Review Process

After you submit a pull request:

1. **Automated checks** will run (if configured)
2. **Maintainers will review** your code
3. **Address feedback** by pushing new commits
4. Once approved, your PR will be **merged**

## Areas That Need Help

We're particularly looking for contributions in these areas:

- 🧪 **Testing**: Adding unit tests and integration tests
- 📖 **Documentation**: Improving documentation and examples
- 🐛 **Bug Fixes**: Fixing reported issues
- ✨ **Features**: Implementing requested features
- 🌍 **Localization**: Translating documentation
- ⚡ **Performance**: Optimizing scraping speed and memory usage

## Questions?

Feel free to:
- Open an issue with your question
- Contact the maintainer: [@barisariburnu](https://github.com/barisariburnu)

## Recognition

Contributors will be recognized in:
- The project's README.md
- Release notes in CHANGELOG.md
- GitHub's contributors page

Thank you for contributing to Public Domain Vectors Scraper! 🎉

---

**Note**: By contributing to this project, you agree that your contributions will be licensed under the GNU General Public License v3.0.
