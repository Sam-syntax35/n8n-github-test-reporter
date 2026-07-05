# GitHub Test Reporter

An automated CI reporting workflow built with **n8n**, **Groq AI**, and **GitHub**.

The workflow automatically clones a repository on every push, installs dependencies, runs the test suite, generates an AI-powered HTML test report, and sends the report via email.

## Features

- GitHub Push Trigger
- Repository cloning
- Automated test execution
- AI-generated HTML test summary (Groq)
- Email notification
- Fully automated n8n workflow

## Workflow

```
GitHub Push
      │
      ▼
Execute Command
      │
      ▼
Run Tests
      │
      ▼
Groq AI
      │
      ▼
Generate HTML Report
      │
      ▼
Send Email
```

## Tech Stack

- n8n
- Groq API
- GitHub
- Node.js
- Gmail
- HTML

## Project Structure

```
github-test-reporter/
├── workflow/
│   └── github-test-reporter-workflow.json
├── screenshots/
├── README.md
└── .gitignore
```

## Screenshots

- Workflow
- Execution
- Email Output

## Author

**Mansi Sharma**  
GitHub: https://github.com/Sam-syntax35