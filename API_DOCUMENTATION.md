# EnclaveMD API Documentation

This document provides a comprehensive overview of the APIs available in the EnclaveMD platform. The system is built using a microservices architecture, with all external traffic routed through a central API Gateway.

## Table of Contents
1. [Base URL & Gateway](#base-url--gateway)
2. [Authentication](#authentication)
3. [Auth Service API](#auth-service-api)
4. [Document Service API](#document-service-api)
5. [Agent Service API](#agent-service-api)
6. [Redaction Service API](#redaction-service-api)
7. [GraphQL API](#graphql-api)
8. [Storage API (MinIO)](#storage-api-minio)
9. [Internal gRPC API](#internal-grpc-api)

---

## Base URL & Gateway

All APIs are accessible through the API Gateway.

- **Base URL**: `http://localhost:8080` (Development)
- **API Prefix**: `/api`

### Service Routing
| Service | Gateway Path | Internal Port |
|---------|--------------|---------------|
| Auth Service | `/api/auth/*` | 3001 |
| Document Service | `/api/documents/*` | 3002 |
| Redaction Service | `/api/redaction/*` | 3005 |
| Agent Service | `/api/agent/*` | 3006 |
| GraphQL Gateway | `/graphql` | 3004 |
| MinIO Storage | `/medical-documents/*` | 9000 |

---

## Authentication

EnclaveMD uses JWT (JSON Web Tokens) for authentication. 

- **Header**: `Authorization: Bearer <your_jwt_token>`
- **Token Contents**: `userId`, `email`
- **Expiration**: 7 days

Most endpoints (except `/login` and `/register`) require a valid JWT token.

---

## Auth Service API

Handles user registration, authentication, and profile management.

### Register
`POST /api/auth/register`

Create a new user account.
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword",
    "fullName": "John Doe"
  }
  ```
- **Response**: `201 Created`
  ```json
  {
    "message": "User registered successfully",
    "user": {
      "id": 1,
      "email": "user@example.com",
      "fullName": "John Doe"
    },
    "token": "eyJhbGci..."
  }
  ```

### Login
`POST /api/auth/login`

Authenticate and receive a JWT token.
- **Body**:
  ```json
  {
    "email": "user@example.com",
    "password": "securepassword"
  }
  ```
- **Response**: `200 OK`
  ```json
  {
    "message": "Login successful",
    "user": {
      "id": 1,
      "email": "user@example.com",
      "fullName": "John Doe"
    },
    "token": "eyJhbGci..."
  }
  ```

### Verify Token
`POST /api/auth/verify`

Validate a JWT token. Used internally by other services.
- **Header**: `Authorization: Bearer <token>`
- **Response**: `200 OK`
  ```json
  {
    "valid": true,
    "user": {
      "id": 1,
      "email": "user@example.com",
      "fullName": "John Doe"
    }
  }
  ```

### Get Profile
`GET /api/auth/profile`

Retrieve the authenticated user's profile.
- **Header**: `Authorization: Bearer <token>`
- **Response**: `200 OK`
  ```json
  {
    "id": 1,
    "email": "user@example.com",
    "fullName": "John Doe",
    "createdAt": "2023-10-27T10:00:00Z"
  }
  ```

---

## Document Service API

Manages medical document lifecycle, uploads, and metadata.

### Initialize Upload
`POST /api/documents/init-upload`

Request a presigned URL for direct upload to storage.
- **Body**:
  ```json
  {
    "filename": "report.pdf",
    "fileSize": 1024576,
    "mimeType": "application/pdf"
  }
  ```
- **Response**: `200 OK`
  ```json
  {
    "documentId": 123,
    "uploadUrl": "http://minio:9000/medical-documents/...",
    "storageKey": "user_1/..."
  }
  ```

### Direct Upload
`POST /api/documents/upload`

Upload a file directly through the Document Service.
- **Body**: `multipart/form-data` with `file` field.
- **Response**: `200 OK`
  ```json
  {
    "message": "File uploaded successfully",
    "documentId": 123
  }
  ```

### Complete Upload
`POST /api/documents/complete`

Notify the service that the upload to S3 is finished. Triggers PII processing.
- **Body**:
  ```json
  {
    "documentId": 123
  }
  ```
- **Response**: `200 OK`
  ```json
  {
    "message": "Upload completed, processing started",
    "documentId": 123
  }
  ```

### List Documents
`GET /api/documents`

List all documents belonging to the authenticated user.
- **Response**: `200 OK`
  ```json
  [
    {
      "id": 123,
      "filename": "report.pdf",
      "fileSize": 1024576,
      "mimeType": "application/pdf",
      "status": "ready",
      "createdAt": "2023-10-27T10:00:00Z",
      "updatedAt": "2023-10-27T10:05:00Z"
    }
  ]
  ```

### Get Document Details
`GET /api/documents/{id}`

Retrieve metadata and status for a specific document.
- **Response**: `200 OK` (Same object as in List Documents)

### Download Document
`GET /api/documents/{id}/download`

Download the document file directly.
- **Response**: `200 OK` (File stream with `Content-Disposition: attachment`)

### Delete Document
`DELETE /api/documents/{id}`

Permanently delete a document and its associated metadata.
- **Response**: `200 OK`
  ```json
  {
    "message": "Document deleted successfully"
  }
  ```

---

## Agent Service API

AI-powered document querying and summarization (RAG).

### Query Documents
`POST /api/agent/query`

Ask natural language questions about uploaded documents.
- **Body**:
  ```json
  {
    "question": "What are the patient's symptoms?",
    "documentIds": ["1", "2"] (Optional)
  }
  ```
- **Response**:
  ```json
  {
    "answer": "The patient reports...",
    "sources": [...],
    "redactedQuery": "..."
  }
  ```

### Summarize Documents
`POST /api/agent/summarize`

Generate AI-powered summaries for specified documents.
- **Body**:
  ```json
  {
    "documentIds": [123]
  }
  ```
- **Response**: `200 OK`
  ```json
  {
    "summaries": [
      {
        "documentId": 123,
        "filename": "report.pdf",
        "summary": "This document contains...",
        "textLength": 1500
      }
    ],
    "processingTime": 1.2
  }
  ```

---

## Redaction Service API

Privacy-focused PII detection and redaction.

### Redact Documents
`POST /api/redaction/redact`

Detect and redact PII from specific documents.
- **Body**:
  ```json
  {
    "documentIds": [123, 124]
  }
  ```
- **Response**:
  ```json
  {
    "redactedDocuments": [
      {
        "documentId": 123,
        "filename": "report.pdf",
        "redactedContent": "Patient [PERSON_1]...",
        "piiEntities": [...],
        "piiCount": 5
      }
    ],
    "totalPIIFound": 5,
    "processingTime": 0.45
  }
  ```

### PII Detection Test
`GET /api/redaction/pii-detection/test`

A demonstration endpoint that runs PII detection on a sample medical report.
- **Response**: `200 OK` with detailed detection results including mappings and entities.

---

## GraphQL API

The GraphQL Gateway provides a unified entry point for aggregating data from all EnclaveMD microservices. It is accessible at `http://localhost:8080/graphql`.

### Key Features
- **Unified Schema**: Single interface for Auth, Document, Redaction, and Agent services.
- **Subscriptions**: Real-time updates via WebSockets for document status and audit logs.
- **Selective Fetching**: Request only the fields you need.

### Main Types

#### Document
```graphql
type Document {
  id: ID!
  filename: String!
  fileSize: Int!
  mimeType: String!
  status: DocumentStatus! # uploading, processing, ready, error
  createdAt: DateTime!
  metadata: DocumentMetadata
}
```

#### QueryResponse (AI Query)
```graphql
type QueryResponse {
  answer: String!
  sourcesCount: Int!
  redactedQuery: String!
}
```

### Example Operations

#### Query: Get My Documents with Metadata
```graphql
query GetMyDocuments {
  documents {
    id
    filename
    status
    metadata {
      piiCount
      anonymizedSummary
    }
  }
}
```

#### Mutation: AI Query
```graphql
mutation AskAI($question: String!) {
  queryDocuments(input: {
    question: $question
  }) {
    answer
    sourcesCount
  }
}
```

#### Subscription: Watch Document Progress
```graphql
subscription OnDocumentStatusChanged($userId: ID!) {
  documentStatusChanged(userId: $userId) {
    id
    status
  }
}
```

---

## Storage API (MinIO)

Direct access to object storage for uploads/downloads via presigned URLs.

- **URL Pattern**: `http://localhost:8080/medical-documents/<bucket>/<object_path>`
- **Authentication**: Handled via query parameters in presigned URLs.

---

## Internal gRPC API

Used for high-performance service-to-service communication within the TEE.

### Redaction Service (gRPC)
- **Method**: `RedactDocument`
- **Request**: `RedactRequest` (documents, user context)
- **Response**: `RedactResponse` (redacted text, entity counts)

---

## Health & Monitoring

All services expose health and metrics endpoints. The API Gateway also provides a unified health check.

### API Gateway Health
- `GET /health`: Returns `200 OK` if the gateway is running.
  ```json
  {"status":"healthy","service":"api-gateway"}
  ```

### Service Health Checks
- `GET /api/auth/health`
- `GET /api/documents/health`
- `GET /api/redaction/health`
- `GET /api/agent/health`

### Prometheus Metrics
Each service exposes metrics at `/metrics` (relative to its base path):
- `GET /api/auth/metrics`
- `GET /api/documents/metrics`
- `GET /api/redaction/metrics`
- `GET /api/agent/metrics`
- `GET /graphql/metrics` (Note: internal only, gateway doesn't proxy this yet)

