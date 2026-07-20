# AI Capstone — Frontend AI Engineering

A capstone project focused on designing and building modern web interfaces for AI-powered experiences — from API integration and streaming responses to polished, accessible user interactions.

## Overview

This repository documents the development of a frontend application that connects users to AI capabilities through a responsive, production-minded interface. The emphasis is on **frontend AI engineering**: orchestrating model APIs, managing real-time UI state, and delivering a clear, trustworthy experience around generative and assistive features.

## Objectives

- Build a client-side application that integrates with AI/LLM services
- Implement streaming, loading, and error states for asynchronous AI workflows
- Design intuitive UX patterns for prompts, responses, and user feedback
- Apply clean architecture, readable code, and maintainable project structure

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Runtime | Node.js |
| Language | JavaScript |
| Version Control | Git |
| Tooling | Cursor |

> Additional frontend libraries and AI SDKs will be documented here as the project evolves.

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) 18+ (LTS recommended)
- npm (included with Node.js)
- Git

### Installation

```bash
git clone <repository-url>
cd ai-capstone
npm install
```

### Environment Variables

Create a `.env` file in the project root for API keys and configuration. Never commit secrets to version control.

```env
# Example — update with your provider and keys
AI_API_KEY=your_api_key_here
```

### Development

```bash
npm run dev
```

Open the local development URL shown in your terminal (commonly `http://localhost:5173` or `http://localhost:3000`, depending on your setup).

### Production Build

```bash
npm run build
npm run preview   # if supported by your framework
```

## Project Structure

```
ai-capstone/
├── README.md
├── CLAUDE.md          # Project conventions and coding guidelines
├── .gitignore
├── src/               # Application source code
│   ├── components/    # Reusable UI components
│   ├── hooks/         # Custom React/hooks for AI state & streaming
│   ├── services/      # API clients and AI integration logic
│   └── utils/         # Shared helpers
├── public/            # Static assets
└── tests/             # Unit and integration tests
```

## Development Guidelines

- Follow [Conventional Commits](https://www.conventionalcommits.org/) for commit messages
- Keep functions focused and code readable
- Document meaningful architectural or behavioral changes
- See [CLAUDE.md](./CLAUDE.md) for full project conventions

## License

This project is developed for educational purposes as part of an AI Capstone course.
