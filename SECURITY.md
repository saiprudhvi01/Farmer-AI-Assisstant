# Security Policy

## Supported Versions

Currently, only the latest version of FarmMitra is supported with security updates.

| Version | Supported |
|---------|-----------|
| Latest   | ✅        |

## Reporting a Vulnerability

If you discover a security vulnerability, please report it responsibly.

### How to Report

**Do NOT** open a public issue for security vulnerabilities.

Instead, send an email to: saiprudhvibodempudi11@gmail.com

Please include:
- A description of the vulnerability
- Steps to reproduce the issue
- Potential impact
- If applicable, a proposed fix

### Response Time

We aim to respond to security reports within 48 hours and provide a fix within 7 days, depending on severity.

### What Happens Next

1. We will acknowledge receipt of your report
2. We will investigate the vulnerability
3. We will develop a fix
4. We will coordinate disclosure with you
5. We will release a security update

## Security Best Practices

### For Users

- Keep your API keys (GEMINI_API_KEY) secure and never commit them to version control
- Use environment variables for sensitive configuration
- Keep dependencies updated
- Use strong, unique passwords for any accounts

### For Developers

- Follow secure coding practices
- Validate all user inputs
- Use parameterized queries for database operations
- Keep dependencies updated
- Review code for security issues before committing

## Dependency Security

We regularly update dependencies to address security vulnerabilities. Please keep your local dependencies updated:

```bash
pip install --upgrade -r requirements.txt
```

## API Keys

Never commit API keys to the repository. Always use environment variables:

```env
# .env file (never commit this)
GEMINI_API_KEY=your_api_key_here
FLASK_SECRET_KEY=your_secret_key_here
```

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.
