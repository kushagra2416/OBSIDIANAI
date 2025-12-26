# Contributing to OBSIDIANAI

Thank you for your interest in contributing to OBSIDIANAI! This document provides guidelines for contributing to the project.

## How to Contribute

### Reporting Bugs

If you find a bug, please create an issue on GitHub with:
- A clear, descriptive title
- Steps to reproduce the issue
- Expected behavior vs actual behavior
- Screenshots if applicable
- Your environment (OS, Python version, browser)

### Suggesting Features

We welcome feature suggestions! Please create an issue with:
- A clear description of the feature
- Use cases and benefits
- Any implementation ideas you might have

### Development Setup

1. **Fork and clone the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/OBSIDIANAI.git
   cd OBSIDIANAI
   ```

2. **Set up the backend**
   ```bash
   cd backend
   python -m venv venv
   venv\Scripts\activate  # On Windows
   # source venv/bin/activate  # On Linux/Mac
   pip install -r requirements.txt
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your Gemini API key
   ```

4. **Run the development server**
   ```bash
   python app.py
   ```

5. **Set up the frontend**
   ```bash
   cd ../frontend
   python -m http.server 8000
   ```

### Code Style Guidelines

- **Python**: Follow PEP 8 style guide
- **JavaScript**: Use consistent indentation (2 spaces)
- **Comments**: Write clear, concise comments for complex logic
- **Naming**: Use descriptive variable and function names

### Pull Request Process

1. Create a new branch for your feature/fix
   ```bash
   git checkout -b feature/your-feature-name
   ```

2. Make your changes and commit with clear messages
   ```bash
   git commit -m "Add: description of your changes"
   ```

3. Push to your fork
   ```bash
   git push origin feature/your-feature-name
   ```

4. Create a Pull Request on GitHub with:
   - Clear description of changes
   - Reference to related issues
   - Screenshots for UI changes

5. Wait for review and address any feedback

### Commit Message Guidelines

Use clear, descriptive commit messages:
- `Add:` for new features
- `Fix:` for bug fixes
- `Update:` for changes to existing features
- `Refactor:` for code refactoring
- `Docs:` for documentation changes

Example: `Add: user memory feature for personalized responses`

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on the code, not the person
- Help create a welcoming environment for all contributors

## Questions?

Feel free to open an issue for any questions about contributing!

## License

By contributing, you agree that your contributions will be licensed under the MIT License.
