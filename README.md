# AI-Powered Customer Support Using RAG

This repository contains a sanitized n8n workflow export and project documentation.

## Files
- `AI-Customer-Support-RAG-Workflow-SANITIZED.json` — n8n workflow with credential references, live webhook identifiers, instance identifiers, and account-specific resource values removed or replaced with placeholders.
- `RAG-Documentation-SANITIZED.docx` — project report with student/advisor names, student IDs, institution and host-organization identifiers redacted.

## Workflow overview
The workflow ingests documents from Google Drive, processes them, stores embeddings in a Pinecone vector store, and uses an AI agent with retrieval to answer chat questions.

## Setup notes
The workflow is a reference export and is not ready to run immediately. Reconnect your own Google Drive, Pinecone, and OpenAI credentials in n8n. Replace `YOUR_GOOGLE_DRIVE_FOLDER_ID` and `YOUR_PINECONE_INDEX` with resources you control, then test before activation.

## Security
Never commit API keys, passwords, OAuth tokens, private webhook URLs, customer data, or confidential documents. Review the sanitized files before publishing.

## My Contribution

I was responsible for the complete technical implementation of the project. I independently designed, developed, integrated, and tested the entire n8n workflow, from document ingestion and processing to embedding generation, Pinecone vector storage, information retrieval, and AI-powered response generation.

## Technical Architecture

The workflow follows these main stages:

1. **Document ingestion:** Retrieve PDF documentation from Google Drive.
2. **Document processing:** Extract and prepare document content.
3. **Embedding generation:** Convert document content into vector embeddings.
4. **Vector storage:** Store embeddings in Pinecone.
5. **Query processing:** Receive customer questions through the chat interface or webhook.
6. **Information retrieval:** Retrieve relevant document content using semantic search.
7. **Response generation:** Pass retrieved information to an AI agent to generate context-aware answers.

## Key Technical Concepts

- Retrieval-Augmented Generation (RAG)
- Text Embeddings
- Vector Databases
- Semantic Search
- AI Agents
- Workflow Automation
- Webhook Integration
