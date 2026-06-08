# Learning GenAI by Implementing Agents

An educational project exploring GenAI capabilities through practical agent implementations. Currently featuring an **AI-powered GitHub PR Review Bot** that automatically analyzes pull requests and posts code review suggestions.

## 🚀 GitHub PR Review Bot

### Overview

The PR Review Bot is an intelligent code reviewer that uses Groq's LLM (Llama 3.1 8B) to automatically analyze GitHub pull requests. It fetches open PRs, examines code changes, and posts actionable review comments focusing on bugs, performance, security, and code quality.

### Features

- ✅ Automatic PR scanning - Monitor all open PRs in a repository
- ✅ AI-powered code analysis - Uses Groq's Llama 3.1 8B model for intelligent reviews
- ✅ Comprehensive review feedback - Covers:
  - Logical bugs and edge cases
  - Performance bottlenecks
  - Security risks
  - Code readability & maintainability
  - Naming conventions & design issues
- ✅ Direct GitHub integration - Posts review comments directly on PRs
- ✅ Easy configuration - Environment variable based setup

### Tech Stack

- **Python 3.x**
- **Groq API** - LLM for code analysis
- **GitHub API** - PR data retrieval & commenting
- **Jupyter Notebook** - Interactive execution


