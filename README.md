# Book ChatBot Backend

This is the backend for the Book ChatBot application, built with Flask and uses RAG (Retrieval Augmented Generation) to answer questions about books.

## Features

- RESTful API endpoints for conversational AI
- Integration with OpenAI for generating responses
- Vector storage with Qdrant for document retrieval
- Embedding services for semantic search
- Health check and document counting endpoints

## Endpoints

- `POST /chat` - Main endpoint for chatting with the bot
- `GET /health` - Health check endpoint
- `GET /documents/count` - Get count of documents in the vector store

## Environment Variables

The application requires the following environment variables:

- `OPENAI_API_KEY` - Your OpenAI API key
- `QDRANT_URL` - URL for your Qdrant vector database
- `QDRANT_API_KEY` - API key for your Qdrant database
- `COLLECTION_NAME` - Name of the collection in Qdrant

To set these up locally:
1. Copy `example.env` to `.env`: `cp example.env .env`
2. Fill in your actual values in the `.env` file

## Deployment

This application is configured for deployment on Railway.

## Local Development

1. Install dependencies: `pip install -r requirements.txt`
2. Copy example.env to .env and fill in your values
3. Run the app: `python api.py`

The app will be available at `http://localhost:5000`