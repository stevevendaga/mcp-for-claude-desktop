# MCP for Claude Desktop

A workflow automation system that integrates various tools and services to provide intelligent task execution through Claude AI.

## Features

- **Google Calendar Integration**: Create calendar events automatically
- **Email Management**: Send emails via Gmail service  
- **Google Sheets Access**: Retrieve data from spreadsheets
- **Vector Database Search**: Query Pinecone vector store for information retrieval
- **AI-Powered Embeddings**: OpenAI embeddings for semantic search capabilities
- **MCP Server Trigger**: Main entry point for workflow execution

## Architecture

The system consists of interconnected components that work together:

- **Trigger Node**: Initiates the workflow based on external events
- **Tool Nodes**: Individual service integrations (calendar, email, sheets)
- **AI Components**: Vector store and embedding processors for intelligent responses
- **Connection Layer**: Orchestrates data flow between components

## Setup Requirements

- Google Calendar OAuth2 credentials
- Gmail OAuth2 credentials  
- Google Sheets OAuth2 credentials
- Pinecone API key
- OpenAI API key
- Spreadsheet access permissions

## Usage

The workflow is triggered by external events and routes to appropriate tools based on the requested action. Each tool receives parameters from the AI system and executes the corresponding function.

## Connection Flow

- Trigger node connects to all tool nodes as AI tools
- Pinecone vector store connects to OpenAI embeddings
- All operations are coordinated through the central trigger
