# Pesiton AI Tree — RAG System

> A retrieval-augmented generation prototype for grounded B2B product discovery on the Pesiton Tree sourcing platform.

[![Python](https://img.shields.io/badge/Python-3.12-3776AB?logo=python&logoColor=white)](https://www.python.org/)
[![FastAPI](https://img.shields.io/badge/FastAPI-API-009688?logo=fastapi&logoColor=white)](https://fastapi.tiangolo.com/)
[![AWS Bedrock](https://img.shields.io/badge/AWS-Bedrock-FF9900?logo=amazonwebservices&logoColor=white)](https://aws.amazon.com/bedrock/)
[![MongoDB](https://img.shields.io/badge/MongoDB-Vector_Search-47A248?logo=mongodb&logoColor=white)](https://www.mongodb.com/products/platform/atlas-vector-search)

## Why this project exists

B2B buyers often search with incomplete or conversational requirements: a product type, target price, certification, quality level, or follow-up such as “What about wireless options?” AI Tree was designed to help buyers explore product and supplier information while keeping recommendations grounded in records available on the Tree platform.

This service demonstrates the core RAG flow:

1. Convert the buyer’s query into a semantic embedding.
2. Retrieve the most relevant product records from MongoDB.
3. Supply the retrieved context and conversation history to an LLM.
4. Return a structured answer with source records and relevance scores.

## Architecture

```mermaid
flowchart LR
    A["Buyer query"] --> B["FastAPI /query"]
    B --> C["Cohere Embed v4<br/>via AWS Bedrock"]
    C --> D["MongoDB Atlas<br/>Vector Search"]
    D --> E["Top-k product context"]
    E --> F["Qwen 3 235B<br/>via AWS Bedrock"]
    B --> F
    F --> G["Grounded answer<br/>with sources and scores"]
```

## Technology stack

| Layer | Technology |
| --- | --- |
| API | FastAPI, Uvicorn |
| Embeddings | Cohere Embed v4 through AWS Bedrock |
| Vector retrieval | MongoDB Atlas Vector Search |
| Generation model | Qwen 3 235B through AWS Bedrock |
| Structured output | Instructor and Pydantic |
| Database client | Motor asynchronous MongoDB driver |
| Packaging | Python 3.12, uv, Docker |

The pipeline is implemented directly in Python rather than through LangChain or LlamaIndex. This keeps the retrieval and response path explicit and easy to inspect.

## My contribution

My work on the wider Pesiton AI Tree initiative included:

- shaping the buyer-agent experience and its B2B sourcing use cases;
- defining the requirement that product and factory recommendations remain grounded in Tree platform data;
- helping design the AI Tree persona, clarification behavior, and response expectations;
- preparing and evaluating realistic buyer prompts and comparing results with general-purpose models;
- validating answer relevance, source grounding, and conversational follow-ups;
- coordinating product feedback and requirements with the implementation team.

This repository is a portfolio snapshot of a collaborative prototype and is shared to demonstrate the system design and working approach. It contains no production credentials, private datasets, or customer information.

## API example

### Request

```bash
curl -X POST "http://127.0.0.1:8000/query" \
  -H "Content-Type: application/json" \
  -d '{
    "query": "What about wireless options?",
    "type": "product",
    "top_k": 5,
    "chat_history": [
      {
        "role": "user",
        "content": "I need headphones with active noise cancellation under $100"
      },
      {
        "role": "assistant",
        "content": "I could not find a matching product in the retrieved records."
      }
    ]
  }'
```

### Response shape

```json
{
  "query": "What about wireless options?",
  "type": "product",
  "answer": "The retrieved context does not contain a matching wireless option.",
  "sources": [
    {
      "content": "Retrieved product description",
      "metadata": {
        "document_id": "example-id",
        "productName": "Example product",
        "modelNumber": "MODEL-001"
      },
      "score": 0.82
    }
  ]
}
```

## Run locally

### Prerequisites

- Python 3.12 or Docker
- AWS Bedrock access for the configured embedding and generation models
- MongoDB Atlas with a vector-search index

### Environment

Create a `.env` file in the project root:

```env
BEDROCK_KEY=your_bedrock_key
MONGODB_URL=your_mongodb_connection_string
MONGO_DB_NAME=pesiton
COLLECTION_NAME=products

EMBEDDING_MODEL_REGION=us-east-1
EMBEDDING_MODEL_ID=cohere.embed-v4:0

LLM_MODEL_REGION=us-east-2
LLM_MODEL_ID=qwen.qwen3-235b-a22b-2507-v1:0
```

Never commit the `.env` file. It is excluded by `.gitignore`.

### Docker

```bash
docker build -t pesiton-rag-system:v1 .
docker run --env-file .env -p 8000:8000 pesiton-rag-system:v1
```

Open the interactive API documentation at:

```text
http://127.0.0.1:8000/docs
```

## Retrieval details

- The query is embedded with `input_type: search_query`.
- MongoDB searches the `embedding` field through the `vector_index` index.
- Approximate nearest-neighbour search considers `top_k × 10` candidates.
- The API returns the selected records, metadata, and vector-search scores.
- Conversation history can be included to support follow-up questions.

## Repository structure

```text
src/
├── api/                         # FastAPI application and /query endpoint
├── pesiton_rag_system/
│   ├── database_service/        # MongoDB vector retrieval
│   ├── embedding_service/       # AWS Bedrock embedding client
│   ├── llm_service/             # AWS Bedrock generation client
│   ├── models/                  # Request, response and output models
│   ├── prompt_service/          # AI Tree persona and prompt policies
│   └── rag_pipeline/            # Retrieval and generation orchestration
└── test/                        # Pipeline integration example
```

## Prototype scope

This repository represents an early RAG service snapshot. Production hardening would include authentication, tenant-level access controls, stronger error handling, automated evaluation, observability, reranking, and comprehensive tests.
