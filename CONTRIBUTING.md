# Contributing to FarmMitra

Thank you for your interest in contributing to FarmMitra! We welcome contributions from developers, farmers, and anyone passionate about improving agricultural technology.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue on GitHub with:
- A clear title and description
- Steps to reproduce the bug
- Expected behavior vs. actual behavior
- Screenshots if applicable
- Your environment (OS, Python version, browser)

### Suggesting Features

We appreciate feature suggestions! Please:
- Check existing issues first to avoid duplicates
- Describe the feature and its use case
- Explain how it would benefit farmers
- Consider if you can help implement it

### Code Contributions

#### Setting Up Development Environment

1. **Fork the repository**
   ```bash
   git clone https://github.com/YOUR_USERNAME/Farmer-AI-Assisstant.git
   cd Farmer-AI-Assisstant
   ```

2. **Create a virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables**
   ```bash
   cp .env.example .env
   # Edit .env to add your GEMINI_API_KEY
   ```

5. **Run the application**
   ```bash
   python app.py
   ```

#### Making Changes

1. **Create a branch** for your feature or bugfix
   ```bash
   git checkout -b feature/your-feature-name
   # or
   git checkout -b fix/your-bugfix-name
   ```

2. **Make your changes** following our coding standards

3. **Test your changes** thoroughly

4. **Commit your changes** with a clear message
   ```bash
   git add .
   git commit -m "Add: brief description of your changes"
   ```

   Commit message format:
   - `Add:` for new features
   - `Fix:` for bug fixes
   - `Update:` for updates to existing features
   - `Docs:` for documentation changes
   - `Refactor:` for code refactoring

5. **Push to your fork**
   ```bash
   git push origin feature/your-feature-name
   ```

6. **Create a Pull Request** with:
   - Clear title and description
   - Reference related issues
   - Screenshots if applicable
   - Explanation of your changes

#### Coding Standards

- **Python**: Follow PEP 8 style guide
- **HTML**: Use semantic HTML5
- **CSS**: Use consistent naming conventions
- **Comments**: Add comments for complex logic
- **Testing**: Test your changes before submitting

#### Project Structure

```
FarmMitra/
├── app.py                 # Main Flask application
├── services/              # Service modules (Gmail, etc.)
├── templates/             # HTML templates
├── static/                # Static assets (CSS, JS, images)
├── locales/               # Translation files
├── migrations/            # Database migrations
└── requirements.txt       # Python dependencies
```

### Translation Contributions

FarmMitra supports multiple languages. To add or improve translations:

1. Edit the appropriate JSON file in `locales/`
2. Follow the existing key-value structure
3. Test the translation in the app
4. Submit a PR with your changes

### Documentation Improvements

Help us improve documentation by:
- Fixing typos or errors
- Adding examples
- Improving clarity
- Translating documentation

## Code of Conduct

- Be respectful and inclusive
- Provide constructive feedback
- Focus on what is best for the community
- Show empathy towards other contributors

## Getting Help

If you need help:
- Open an issue on GitHub
- Check existing documentation
- Reach out to maintainers

## License

By contributing, you agree that your contributions will be licensed under the MIT License.

---

Thank you for contributing to FarmMitra! 🌱
