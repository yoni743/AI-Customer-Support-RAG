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
