# LLM-Powered Intelligent Query-Retrieval System

[![Python](https://img.shields.io/badge/python-3.12+-blue.svg)](https://www.python.org/downloads/)
[![FastAPI](https://img.shields.io/badge/FastAPI-0.116.1+-green.svg)](https://fastapi.tiangolo.com/)
[![License](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

A sophisticated Retrieval-Augmented Generation (RAG) system that intelligently processes documents and answers questions using state-of-the-art LLM technology. Built for the Bajaj HackRX hackathon, this system combines advanced document processing, vector embeddings, and AI-powered query answering.

## 🚀 Features

### Core Capabilities
- **🔍 Intelligent Document Processing**: Supports PDF documents with advanced text extraction and preprocessing
- **📚 Smart Text Chunking**: Adaptive segmentation that preserves context and definitions
- **🧠 Advanced Embeddings**: High-quality vector representations using FlagEmbedding models
- **⚡ Fast Vector Search**: Efficient similarity search with FAISS indexing
- **🤖 Enhanced Answer Generation**: Context-aware responses using Google's Generative AI
- **💾 Intelligent Caching**: Automatic document caching to prevent duplicate processing

### Technical Features
- **🔒 Security**: Bearer token authentication for API endpoints
- **📊 Health Monitoring**: Comprehensive health check endpoints
- **⏱️ Performance Tracking**: Detailed processing time metrics
- **🔄 Auto-restart**: Development mode with hot reloading
- **📝 API Documentation**: Interactive OpenAPI/Swagger documentation
- **🌐 CORS Support**: Cross-origin resource sharing enabled

## 🏗️ Architecture

The system follows a clean, modular architecture:

```
app/
├── api/          # FastAPI routes and endpoints
├── core/         # Configuration, security, and utilities
├── models/       # Pydantic request/response models
├── services/     # Business logic and AI services
└── utils/        # Helper functions and utilities
```

### Key Components

1. **RAG Coordinator**: Orchestrates the complete pipeline
2. **Document Processor**: Handles PDF processing and text extraction
3. **Text Chunker**: Intelligent document segmentation
4. **Embedding Manager**: Vector embedding generation
5. **Vector Store**: Efficient similarity search with FAISS
6. **Answer Generator**: LLM-powered response generation

## 🛠️ Installation

### Prerequisites
- Python 3.12 or higher
- Git

### Quick Start

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd bajaj_hackrx
   ```

2. **Set up virtual environment**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   # IMPORTANT: Add your GEMINI_API_KEY to the .env file
   ```

5. **Run the application**
   ```bash
   # Using the run script
   python run.py
   
   # Or using uvicorn directly
   uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
   ```

The API will be available at `http://localhost:8000`

## ⚙️ Configuration

Configure the application by editing the `.env` file:

```bash
# Application Configuration
APP_NAME="LLM-Powered Intelligent Query-Retrieval System"
VERSION="1.0.0"
DEBUG=true

# Server Configuration
HOST="0.0.0.0"
PORT=8000

# Security
BEARER_TOKEN="your-secure-token-here"

# AI Configuration
GEMINI_API_KEY="your-gemini-api-key-here"  # REQUIRED: Get from Google AI Studio

# Document Processing
MAX_FILE_SIZE=52428800  # 50MB in bytes
TEMP_DIR=""
SAVE_PARSED_TEXT=false
PARSED_TEXT_DIR="parsed_documents"

# Request Timeouts
DOWNLOAD_TIMEOUT=60
PROCESSING_TIMEOUT=300
```

> **⚠️ Important**: You must add your `GEMINI_API_KEY` to the `.env` file for the system to work. Get your API key from [Google AI Studio](https://aistudio.google.com/).

## 📚 API Documentation

### Interactive Documentation
- **Swagger UI**: `http://localhost:8000/docs`
- **ReDoc**: `http://localhost:8000/redoc`

### Main Endpoints

#### 1. Health Check
```http
GET /health
```
Returns system health status.

#### 2. Process Queries
```http
POST /hackrx/run
Authorization: Bearer your-token-here
Content-Type: application/json

{
  "documents": "https://example.com/document.pdf",
  "questions": [
    "What is the main topic of this document?",
    "Can you summarize the key findings?"
  ]
}
```

**Response:**
```json
{
  "answers": [
    "The main topic is...",
    "The key findings include..."
  ],
  "processing_time": 2.45,
  "document_id": "doc_20250801_143234_042f627c",
  "metadata": {
    "chunks_processed": 15,
    "questions_answered": 2,
    "cache_hit": false
  }
}
```

## 🔧 Development

### Project Structure
```
├── app/
│   ├── api/routes.py          # API endpoints
│   ├── core/
│   │   ├── config.py          # Configuration management
│   │   ├── security.py        # Authentication
│   │   └── directories.py     # Directory management
│   ├── models/requests.py     # Request/response models
│   ├── services/              # Core business logic
│   │   ├── rag_coordinator.py
│   │   ├── document_processor.py
│   │   ├── text_chunker.py
│   │   ├── embedding_manager.py
│   │   ├── vector_store.py
│   │   └── enhanced_answer_generator.py
│   └── utils/                 # Utility functions
├── documents/                 # Processed documents storage
├── vector_store/             # Vector embeddings storage
├── clauses/                  # Extracted clauses
└── requirements.txt          # Dependencies
```

### Running in Development Mode
```bash
# With auto-reload
python run.py

# Or using uvicorn directly
uvicorn app.main:app --reload --host 0.0.0.0 --port 8000
```

### Testing
```bash
# Run health check
curl http://localhost:8000/health

# Test with sample document
curl -X POST "http://localhost:8000/hackrx/run" \
  -H "Authorization: Bearer your-token-here" \
  -H "Content-Type: application/json" \
  -d '{
    "documents": "file:///path/to/your/document.pdf",
    "questions": ["What is this document about?"]
  }'
```

## 🔒 Security

- **Authentication**: Bearer token authentication for all protected endpoints
- **Input Validation**: Comprehensive request validation using Pydantic
- **File Security**: Safe file handling with size limits and type validation
- **CORS**: Configurable cross-origin resource sharing

## 📈 Performance

The system is optimized for performance:

- **Document Caching**: Automatic caching prevents reprocessing of identical documents
- **Vector Indexing**: FAISS-based efficient similarity search
- **Async Processing**: Non-blocking I/O operations
- **Chunking Strategy**: Intelligent text segmentation preserves context
- **Memory Management**: Efficient memory usage for large documents

### Typical Performance Metrics
- Document processing: 2-10 seconds (depending on size)
- Question answering: 1-3 seconds per question
- Vector search: <100ms for most queries

## 🛡️ Error Handling

The system provides comprehensive error handling:

- **Validation Errors**: Clear messages for invalid inputs
- **Processing Errors**: Graceful handling of document processing failures
- **Timeout Management**: Configurable timeouts for external requests
- **Health Monitoring**: Automatic health checks and status reporting

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## 🙏 Acknowledgments

- Built for Bajaj HackRX hackathon
- Powered by Google's Generative AI
- Uses FlagEmbedding for high-quality embeddings
- Built with FastAPI for high-performance APIs
- Vector search powered by FAISS

## 📞 Support

For support and questions:
- Create an issue in the repository
- Check the [documentation](http://localhost:8000/docs) when running locally
- Review the health endpoint for system status

---

**Made with ❤️ for Bajaj HackRX**
