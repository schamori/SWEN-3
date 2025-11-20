# SWEN-3 Paperless Document Management System

A comprehensive document management system with OCR capabilities, built with ASP.NET Core and microservices architecture.

## Overview

This project is a paperless document management system that allows users to upload, store, search, and manage documents with automatic OCR text extraction. The system is built using a microservices architecture with message queue-based asynchronous processing.

## Architecture

### Backend Services
- **WebApplicationSWEN3**: Main REST API built with ASP.NET Core
- **TesseractOcr**: OCR service for automatic text extraction from documents
- **FileStorageService**: Service for managing file storage operations
- **ElasticSearch**: Full-text search capabilities for documents
- **RabbitMQ**: Message queue for asynchronous processing
- **DAL (Data Access Layer)**: Database operations and entity management
- **BL (Business Logic)**: Core business logic and validation

### Frontend
- **paperlessWebUI**: Web-based user interface (HTML/CSS/JavaScript)

### Infrastructure
- **PostgreSQL**: Primary database for document metadata
- **MinIO**: S3-compatible object storage for document files
- **Elasticsearch**: Search engine for full-text document search
- **RabbitMQ**: Message broker for inter-service communication

## Prerequisites

- .NET SDK (version compatible with the project)
- Docker and Docker Compose
- Node.js and npm (for frontend development)

## Getting Started

### Using Docker Compose

The easiest way to run the entire system is using Docker Compose:

```bash
cd Docker
docker-compose up -d
```

This will start all services:
- **paperless-rest**: REST API (port 8081)
- **tesseract-ocr**: OCR service (port 8082)
- **paperless-webui**: Web UI (port 80)
- **paperless-postgres**: PostgreSQL database (port 5432)
- **rabbitmq**: RabbitMQ message broker (ports 5672, 15672)
- **minio**: MinIO object storage (ports 9000, 9090)
- **elastic_search**: Elasticsearch (ports 9200, 9300)

### Access Points

- Web UI: http://localhost
- REST API: http://localhost:8081
- OCR Service: http://localhost:8082
- RabbitMQ Management: http://localhost:15672 (user/password)
- MinIO Console: http://localhost:9090 (minioadmin/minioadmin)
- Elasticsearch: http://localhost:9200

### Development Setup

#### Backend

1. Open the solution in Visual Studio:
   ```bash
   dotnet restore
   dotnet build
   ```

2. Run the main application:
   ```bash
   cd WebApplicationSWEN3
   dotnet run
   ```

#### Frontend

1. Navigate to the frontend directory:
   ```bash
   cd paperlessWebUI
   npm install
   ```

## Project Structure

```
.
├── BL/                          # Business Logic layer
├── DAL/                         # Data Access Layer
├── DAL.Tests/                   # Unit tests for DAL
├── Docker/                      # Docker configuration
│   └── docker-compose.yml
├── DocumentTests/               # Document-related unit tests
├── DocumentIntegrationTests/    # Integration tests
├── ElasticSearch/              # Elasticsearch integration
├── FileStorageService/         # File storage service
├── paperlessWebUI/             # Frontend application
├── RabbitMq/                   # RabbitMQ integration
├── SharedResources/            # Shared resources and utilities
├── TesseractOcr/              # OCR service
└── WebApplicationSWEN3/        # Main REST API

```

## Features

- Document upload and storage
- Automatic OCR text extraction using Tesseract
- Full-text search capabilities
- RESTful API for document operations
- Microservices architecture with message queuing
- S3-compatible object storage
- PostgreSQL for metadata management

## Testing

Run all tests:
```bash
dotnet test
```

Run specific test projects:
```bash
dotnet test DocumentTests/
dotnet test DocumentIntegrationTests/
dotnet test DAL.Tests/
```

## Configuration

### Database Connection
PostgreSQL configuration in docker-compose.yml:
- User: mamo
- Password: T1P3m!hvQ9
- Database: documentsearch

### Message Queue
RabbitMQ configuration:
- User: user
- Password: password

### Object Storage
MinIO configuration:
- User: minioadmin
- Password: minioadmin

## API Documentation

API documentation is available via Swagger/OpenAPI when running the REST API service.

## Contributing

1. Create a feature branch
2. Make your changes
3. Run tests to ensure everything works
4. Submit a pull request

## License

[Specify your license here]
