# Multilingual Voice & Text Telegram Bot (n8n + Qdrant)

A Telegram assistant that understands voice and text, searches my own
documents using a Qdrant vector database (RAG), and replies in the same
format: voice for voice, text for text.

## Features
- Voice and text input on Telegram
- Speech-to-text and text-to-speech with ElevenLabs
- Google Gemini AI Agent with conversation memory
- Knowledge base search with Qdrant

## Tech Stack
n8n, Telegram Bot API, ElevenLabs, Google Gemini, Qdrant

## Workflow Overview
![Main Workflow](images/workflow-screenshot.png)

![Workflow Part 2](images/workflow-screenshot2.png)

## Setup
1. Import both JSON files from `/workflows` into n8n
2. Create credentials: Telegram, Gemini, ElevenLabs, Qdrant
3. Replace placeholders (`<YOUR_BOT_TOKEN>`, `<YOUR_QDRANT_URL>`)
4. Run the ingestion workflow once to load your documents
5. Activate the main workflow

## What I Learned
- Field names are case-sensitive
- Tool descriptions decide whether the agent uses a tool
- Use the same embedding model for storing and searching
