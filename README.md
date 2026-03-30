# 🤖 OpenChat - ChatGPT Clone

A full-featured ChatGPT clone built with Laravel, Next.js, and PostgreSQL with pgvector. Features real-time streaming responses, RAG (Retrieval-Augmented Generation) search, and multi-model support.

![License](https://img.shields.io/badge/license-MIT-blue.svg)
![Laravel](https://img.shields.io/badge/Laravel-11.x-red.svg)
![Next.js](https://img.shields.io/badge/Next.js-14.x-black.svg)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue.svg)

## 📋 Table of Contents

- [Features](#-features)
- [Architecture](#-architecture)
- [Tech Stack](#-tech-stack)
- [Database Schema](#-database-schema)
- [API Endpoints](#-api-endpoints)
- [Streaming Implementation](#-streaming-implementation)
- [RAG Pipeline](#-rag-pipeline)
- [Getting Started](#-getting-started)
- [Environment Variables](#-environment-variables)
- [Deployment](#-deployment)
- [Roadmap](#-roadmap)

## ✨ Features

### Core Features
- **Real-time Streaming Responses** - Token-by-token streaming using Server-Sent Events (SSE)
- **Multi-Model Support** - Switch between OpenAI GPT-4, Claude, and local models via Ollama
- **RAG Search** - Upload documents and chat with your data using vector similarity search
- **Conversation Management** - Create, rename, delete, and organize conversations
- **Message Branching** - Edit previous messages and explore alternative conversation paths

### Advanced Features
- **Document Processing** - Support for PDF, DOCX, TXT, and Markdown files
- **Token Usage Tracking** - Monitor API costs per conversation and user
- **Prompt Templates** - Save and reuse system prompts for different use cases
- **Export/Import** - Export conversations to JSON or Markdown
- **Dark/Light Mode** - Full theme support with system preference detection

### Production-Ready
- **Authentication** - Secure authentication with Laravel Sanctum
- **Rate Limiting** - Configurable rate limits per user tier
- **Queue Processing** - Async document processing with Laravel Horizon
- **Caching** - Redis-based caching for improved performance
- **Observability** - Integrated logging and monitoring

## 🏗 Architecture

### High-Level Overview

```
┌─────────────────────────────────────────────────────────────────────────┐
│                              CLIENT LAYER                               │
│                                                                         │
│    ┌─────────────────────────────────────────────────────────────┐     │
│    │                    Next.js 14 (App Router)                   │     │
│    │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌───────────┐ │     │
│    │  │  Chat UI  │  │   Auth    │  │  Files    │  │ Settings  │ │     │
│    │  │ Streaming │  │   Pages   │  │  Upload   │  │   Panel   │ │     │
│    │  └───────────┘  └───────────┘  └───────────┘  └───────────┘ │     │
│    └─────────────────────────────────────────────────────────────┘     │
└─────────────────────────────────┬───────────────────────────────────────┘
                                  │
                                  │ HTTPS / SSE
                                  ▼
┌─────────────────────────────────────────────────────────────────────────┐
│                              API LAYER                                  │
│                                                                         │
│    ┌─────────────────────────────────────────────────────────────┐     │
│    │                      Laravel 11 API                          │     │
│    │                                                              │     │
│    │  ┌─────────────────────────────────────────────────────┐    │     │
│    │  │                    Middleware                        │    │     │
│    │  │  [Auth] [RateLimit] [CORS] [Logging] [Validation]   │    │     │
│    │  └─────────────────────────────────────────────────────┘    │     │
│    │                                                              │     │
│    │  ┌───────────┐  ┌───────────┐  ┌───────────┐  ┌──────────┐ │     │
│    │  │   Auth    │  │   Chat    │  │ Documents │  │  Models  │ │     │
│    │  │Controller │  │Controller │  │Controller │  │Controller│ │     │
│    │  └───────────┘  └───────────┘  └───────────┘  └──────────┘ │     │
│    │                                                              │     │
│    │  ┌─────────────────────────────────────────────────────┐    │     │
│    │  │                    Services                          │    │     │
│    │  │  [LLMService] [RAGService] [EmbeddingService]       │    │     │
│    │  │  [DocumentService] [StreamingService]                │    │     │
│    │  └─────────────────────────────────────────────────────┘    │     │
│    │                                                              │     │
│    │  ┌─────────────────────────────────────────────────────┐    │     │
│    │  │                  Queue Jobs                          │    │     │
│    │  │  [ProcessDocument] [GenerateEmbeddings] [Cleanup]   │    │     │
│    │  └─────────────────────────────────────────────────────┘    │     │
│    └─────────────────────────────────────────────────────────────┘     │
└───────────────┬─────────────────────────────────┬───────────────────────┘
                │                                 │
                ▼                                 ▼
┌───────────────────────────────┐   ┌─────────────────────────────────────┐
│      EXTERNAL SERVICES        │   │            DATA LAYER               │
│                               │   │                                     │
│  ┌─────────────────────────┐  │   │  ┌─────────────────────────────┐   │
│  │     LLM Providers       │  │   │  │   PostgreSQL + pgvector     │   │
│  │  ┌───────┐ ┌─────────┐  │  │   │  │                             │   │
│  │  │OpenAI │ │ Claude  │  │  │   │  │  • users                    │   │
│  │  └───────┘ └─────────┘  │  │   │  │  • conversations            │   │
│  │  ┌───────┐ ┌─────────┐  │  │   │  │  • messages                 │   │
│  │  │Ollama │ │ Custom  │  │  │   │  │  • documents                │   │
│  │  │(Local)│ │         │  │  │   │  │  • document_chunks          │   │
│  │  └───────┘ └─────────┘  │  │   │  │  • embeddings (vector)      │   │
│  └─────────────────────────┘  │   │  └─────────────────────────────┘   │
│                               │   │                                     │
│  ┌─────────────────────────┐  │   │  ┌─────────────────────────────┐   │
│  │   Embedding Providers   │  │   │  │          Redis              │   │
│  │  ┌───────────────────┐  │  │   │  │                             │   │
│  │  │ text-embedding-3  │  │  │   │  │  • Session storage          │   │
│  │  │ (OpenAI)          │  │  │   │  │  • Cache layer              │   │
│  │  └───────────────────┘  │  │   │  │  • Queue backend            │   │
│  └─────────────────────────┘  │   │  │  • Rate limiting            │   │
└───────────────────────────────┘   │  └─────────────────────────────┘   │
                                    │                                     │
                                    │  ┌─────────────────────────────┐   │
                                    │  │     File Storage (S3)       │   │
                                    │  │                             │   │
                                    │  │  • Original documents       │   │
                                    │  │  • Processed files          │   │
                                    │  └─────────────────────────────┘   │
                                    └─────────────────────────────────────┘
```

### Request Flow

```
User Message
     │
     ▼
┌─────────────────┐
│   Next.js UI    │
│  (React Query)  │
└────────┬────────┘
         │ POST /api/chat/stream
         ▼
┌─────────────────┐     ┌─────────────────┐
│  Laravel API    │────▶│  RAG Service    │
│  (Controller)   │     │  (if enabled)   │
└────────┬────────┘     └────────┬────────┘
         │                       │
         │              ┌────────▼────────┐
         │              │    pgvector     │
         │              │ Similarity Search│
         │              └────────┬────────┘
         │                       │
         │◀──── Context ─────────┘
         │
         ▼
┌─────────────────┐
│   LLM Service   │
│  (Stream Mode)  │
└────────┬────────┘
         │ SSE Stream
         ▼
┌─────────────────┐
│   Next.js UI    │
│ (Token by Token)│
└─────────────────┘
```

## 🛠 Tech Stack

### Backend
| Technology | Purpose |
|------------|---------|
| **Laravel 11** | API framework, authentication, queue management |
| **PostgreSQL 16** | Primary database |
| **pgvector** | Vector similarity search extension |
| **Redis** | Caching, sessions, queue backend |
| **Laravel Horizon** | Queue monitoring and management |
| **Laravel Sanctum** | API token authentication |

### Frontend
| Technology | Purpose |
|------------|---------|
| **Next.js 14** | React framework with App Router |
| **TypeScript** | Type-safe development |
| **Tailwind CSS** | Utility-first styling |
| **Zustand** | State management |
| **React Query** | Server state management |
| **Vercel AI SDK** | Streaming response handling |

### AI/ML
| Technology | Purpose |
|------------|---------|
| **OpenAI API** | GPT-4, GPT-3.5-turbo, embeddings |
| **Anthropic API** | Claude models |
| **Ollama** | Local model inference |
| **LangChain (PHP)** | Document processing, chunking |

### Infrastructure
| Technology | Purpose |
|------------|---------|
| **Docker** | Containerization |
| **Nginx** | Reverse proxy |
| **MinIO / S3** | Object storage |
| **GitHub Actions** | CI/CD pipeline |

## 📊 Database Schema

### Entity Relationship Diagram

```
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│      users       │       │  conversations   │       │    messages      │
├──────────────────┤       ├──────────────────┤       ├──────────────────┤
│ id (PK)          │──┐    │ id (PK)          │──┐    │ id (PK)          │
│ name             │  │    │ user_id (FK)     │  │    │ conversation_id  │
│ email            │  └───▶│ title            │  └───▶│ parent_id (FK)   │
│ password         │       │ model            │       │ role             │
│ api_tokens       │       │ system_prompt    │       │ content          │
│ token_usage      │       │ settings (JSON)  │       │ tokens_used      │
│ created_at       │       │ created_at       │       │ model            │
│ updated_at       │       │ updated_at       │       │ created_at       │
└──────────────────┘       └──────────────────┘       └──────────────────┘
                                    │
                                    │
                                    ▼
┌──────────────────┐       ┌──────────────────┐       ┌──────────────────┐
│    documents     │       │ document_chunks  │       │   prompt_templates│
├──────────────────┤       ├──────────────────┤       ├──────────────────┤
│ id (PK)          │──┐    │ id (PK)          │       │ id (PK)          │
│ user_id (FK)     │  │    │ document_id (FK) │       │ user_id (FK)     │
│ conversation_id  │  └───▶│ content          │       │ name             │
│ filename         │       │ chunk_index      │       │ content          │
│ mime_type        │       │ embedding (vec)  │       │ is_public        │
│ file_path        │       │ metadata (JSON)  │       │ created_at       │
│ status           │       │ created_at       │       │ updated_at       │
│ created_at       │       └──────────────────┘       └──────────────────┘
└──────────────────┘
```

## 🔍 RAG Pipeline

### Document Processing Flow

```
┌─────────────────────────────────────────────────────────────────────────┐
│                         DOCUMENT UPLOAD                                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  1. FILE VALIDATION                                                     │
│     • Check file type (PDF, DOCX, TXT, MD)                             │
│     • Validate file size (max 50MB)                                    │
│     • Scan for malware                                                 │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  2. TEXT EXTRACTION                                                     │
│     • PDF: pdftotext / PyMuPDF                                         │
│     • DOCX: PHPWord                                                    │
│     • Clean and normalize text                                         │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  3. CHUNKING                                                            │
│     • Split into ~500 token chunks                                     │
│     • Maintain sentence boundaries                                      │
│     • Add overlap (50-100 tokens)                                      │
│     • Preserve metadata (page, section)                                │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  4. EMBEDDING GENERATION                                                │
│     • Batch process chunks                                             │
│     • Generate embeddings via OpenAI API                               │
│     • Model: text-embedding-3-small (1536 dimensions)                  │
└─────────────────────────────────────────────────────────────────────────┘
                                    │
                                    ▼
┌─────────────────────────────────────────────────────────────────────────┐
│  5. VECTOR STORAGE                                                      │
│     • Store chunks in document_chunks table                            │
│     • Index embeddings with pgvector (IVFFlat)                         │
│     • Update document status to 'completed'                            │
└─────────────────────────────────────────────────────────────────────────┘
```

### RAG Query Flow

```
┌──────────────┐
│  User Query  │
└──────┬───────┘
       │
       ▼
┌──────────────────────────────┐
│  1. Query Embedding          │
│  Generate vector for query   │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  2. Similarity Search        │
│  pgvector cosine similarity  │
│  Top K results (default: 5)  │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  3. Context Assembly         │
│  Combine relevant chunks     │
│  Add source citations        │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  4. Prompt Construction      │
│  System: "Use context below" │
│  Context: [retrieved chunks] │
│  User: [original query]      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│  5. LLM Completion           │
│  Generate response           │
│  Stream to client            │
└──────────────────────────────┘

```

## 🚀 Getting Started

### Prerequisites

- PHP 8.2+
- Composer
- Node.js 18+
- PostgreSQL 15+ with pgvector extension
- Redis
- Docker (optional, recommended)

## 🗺 Roadmap

### Phase 1: MVP 📋
- [ ] Basic chat interface
- [ ] Streaming responses
- [ ] Conversation management
- [ ] User authentication

### Phase 2: Core Features 📋
- [ ] Multi-model support
- [ ] RAG pipeline
- [ ] Document upload and processing
- [ ] Token usage tracking

### Phase 3: Advanced Features 📋
- [ ] Conversation branching
- [ ] Prompt templates
- [ ] Export/Import conversations
- [ ] Shared conversations

### Phase 4: Production Ready 📋
- [ ] Rate limiting
- [ ] Admin dashboard
- [ ] Usage analytics
- [ ] Billing integration

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- [OpenAI](https://openai.com) for GPT models and embeddings
- [Anthropic](https://anthropic.com) for Claude models
- [pgvector](https://github.com/pgvector/pgvector) for PostgreSQL vector similarity search
- [Laravel](https://laravel.com) for the excellent PHP framework
- [Vercel](https://vercel.com) for Next.js and AI SDK

---

**Built with ❤️ by [Your Name]**

*Star ⭐ this repo if you find it useful!*
