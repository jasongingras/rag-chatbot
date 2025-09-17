# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Development Commands

### Running the Application
```bash
# Quick start (recommended)
./run.sh

# Manual start
cd backend && uv run uvicorn app:app --reload --port 8000
```

### Environment Setup
```bash
# Install dependencies
uv sync

# Set up environment variables (required)
# Create .env file with: ANTHROPIC_API_KEY=your_key_here
```

### Access Points
- Web Interface: http://localhost:8000
- API Documentation: http://localhost:8000/docs

## Architecture Overview

This is a **Retrieval-Augmented Generation (RAG) chatbot** that answers questions about course materials using semantic search and Claude AI.

### Core Architecture Pattern

The system follows a **tool-calling RAG pattern** where Claude AI autonomously decides when to search course content:

1. **Query Processing**: FastAPI receives user queries via REST API
2. **RAG Orchestration**: `rag_system.py` coordinates the entire flow
3. **AI Decision Making**: Claude API with tool definitions decides whether to search
4. **Vector Search**: ChromaDB performs semantic search when Claude calls search tools
5. **Response Generation**: Claude generates contextual answers using retrieved content

### Key Components

- **`backend/app.py`**: FastAPI server with `/api/query` and `/api/courses` endpoints
- **`backend/rag_system.py`**: Central orchestrator that manages sessions, AI calls, and tool execution
- **`backend/ai_generator.py`**: Anthropic Claude API integration with tool calling capabilities
- **`backend/search_tools.py`**: Search tool implementations that Claude can invoke
- **`backend/vector_store.py`**: ChromaDB interface for semantic search
- **`backend/document_processor.py`**: Processes course transcripts into searchable chunks
- **`backend/session_manager.py`**: Manages conversation history and user sessions
- **`frontend/script.js`**: Vanilla JavaScript chat interface

### Data Flow

1. Course documents in `/docs/` are processed into 528 semantic chunks
2. Chunks are stored in ChromaDB with metadata (course title, lesson number)
3. User queries trigger Claude API calls with search tool definitions
4. Claude autonomously decides whether to search based on the query
5. If searching, Claude calls search tools which query ChromaDB
6. Claude generates final responses using retrieved context
7. Sources are tracked and returned with responses

### Key Design Decisions

- **Tool-calling over direct retrieval**: Claude decides when to search rather than always retrieving
- **Session-based conversations**: Maintains context across interactions
- **Metadata-rich chunking**: Course and lesson information preserved for better retrieval
- **Sentence-boundary chunking**: Text split at sentence boundaries with configurable overlap
- **Frontend agnostic**: API-first design allows for multiple interfaces

### Environment Requirements

- Python 3.13+
- uv package manager
- Anthropic API key with sufficient credits
- Course documents in `/docs/` directory (4 course transcripts included)

### Data Processing

Course documents follow this format:
```
Course Title: [title]
Course Link: [url]
Course Instructor: [name]

Lesson 0: [title]
Lesson Link: [url]
[content...]
```

Documents are automatically processed into chunks with context preservation for better retrieval accuracy.
- always use uv to run the server do not use pip directly
- always use uv for all dependencies
- use uv to run Python files