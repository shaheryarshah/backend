# Deployment Guide for Book ChatBot Backend

This guide provides detailed instructions for deploying the Book ChatBot backend to Railway.

## Prerequisites

- A GitHub account
- A Railway account (https://railway.app)
- Your API keys ready:
  - OpenAI API key
  - Qdrant database URL and API key

## Deployment Steps

### Option 1: GitHub Integration (Recommended)

1. Push your code to a GitHub repository (if not already done)

2. Go to https://railway.app and sign in with your GitHub account

3. Click "New Project" and select "Deploy from GitHub repo"

4. Find and select your repository (e.g., `HackthoneI_Book_ChatBot`)

5. Railway will automatically detect your project and use the `Procfile` to deploy

6. After the project is created, go to the "Variables" tab and add the following environment variables:
   - `OPENAI_API_KEY` - Your OpenAI API key
   - `QDRANT_URL` - Your Qdrant database URL
   - `QDRANT_API_KEY` - Your Qdrant API key
   - `COLLECTION_NAME` - The name of your Qdrant collection

7. Click "Deploy Now" to trigger the initial deployment

8. Your backend will be deployed and accessible at a URL like:
   `https://your-project-name-production.up.railway.app`

### Option 2: Using Railway CLI

1. Install the Railway CLI:
   ```bash
   npm install -g @railway/cli
   ```

2. Login to Railway:
   ```bash
   railway login
   ```

3. Navigate to the backend directory:
   ```bash
   cd backend
   ```

4. Link your project:
   ```bash
   railway link
   ```
   Select your existing project or create a new one

5. Set the required environment variables:
   ```bash
   railway var set OPENAI_API_KEY=your_openai_api_key_here
   railway var set QDRANT_URL=your_qdrant_url_here
   railway var set QDRANT_API_KEY=your_qdrant_api_key_here
   railway var set COLLECTION_NAME=your_collection_name_here
   ```

6. Deploy your application:
   ```bash
   railway up
   ```

## Configuration Details

The backend is configured for Railway deployment with the following files:

- `Procfile` - Tells Railway to run `python api.py` as a web service
- `runtime.txt` - Specifies the Python version to use (3.11)
- `railway.toml` - Additional Railway configuration settings
- `example.env` - Example of required environment variables

The Flask application in `api.py` is configured to:
- Listen on all interfaces (`0.0.0.0`) 
- Use the PORT environment variable provided by Railway
- Connect to external services using the configured environment variables

## Verification Steps

After deployment:

1. Check the deployment logs in the Railway dashboard for any errors

2. Test the health endpoint:
   ```
   GET https://your-project-name-production.up.railway.app/health
   ```
   Should return: `{"status": "healthy"}`

3. Verify document count (if your vector store is populated):
   ```
   GET https://your-project-name-production.up.railway.app/documents/count
   ```

4. Test the chat functionality with a POST request to the `/chat` endpoint

## Common Issues and Troubleshooting

- **Application crashes**: Check logs in the Railway dashboard for error messages
- **Environment variables missing**: Ensure all required variables are set in the "Variables" tab
- **Connection errors**: Verify that your Qdrant URL and API key are correct
- **Build failures**: Check that all dependencies in requirements.txt are compatible with Railway's Python environment

## Environment Variables Required

The following environment variables must be set for the backend to work:

- `OPENAI_API_KEY` - Your OpenAI API key for LLM calls
- `QDRANT_URL` - The URL for your Qdrant vector database
- `QDRANT_API_KEY` - The API key for your Qdrant database
- `COLLECTION_NAME` - The name of the collection in Qdrant where documents are stored

## Scaling and Maintenance

- Railway automatically manages scaling based on traffic
- Monitor resource usage in the Railway dashboard
- Set up alerts for important metrics
- Regularly update dependencies in requirements.txt for security patches
- Back up your Qdrant database regularly

## Connecting Frontend

To connect your frontend to the deployed backend, update the API endpoints in your frontend configuration to use the Railway backend URL instead of localhost.