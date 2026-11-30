# Day 5 Task – Automobile Service Center AI Agent

## Overview
This project develops an AI-powered Automobile Service Center Assistant using Large Language Models (LLMs), Retrieval-Augmented Generation (RAG), ChromaDB, and LangChain agents. The assistant helps customers with vehicle maintenance FAQs, service recommendations, estimated service costs, and service request management.

## Objectives
- Implement Retrieval-Augmented Generation (RAG) using ChromaDB.
- Create an automobile service knowledge base.
- Retrieve relevant information based on customer queries.
- Implement conversation memory for maintaining context.
- Build an AI agent with multiple tools.
- Integrate Google Sheets for service request storage.
- Evaluate the agent using automated test cases.
- Analyze agent execution traces and tool calls.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- GPT-OSS-120B
- ChromaDB
- Google Sheets
- Gspread
- Pydantic
- LangGraph

## Features

### 1. LLM Integration
Integrated the Groq-hosted GPT-OSS-120B model to provide intelligent responses to automobile service inquiries.

### 2. Automobile FAQ Knowledge Base
Created a knowledge base containing information about:
- Oil changes
- General vehicle maintenance
- Brake inspections
- Wheel alignment
- Battery checks
- AC servicing
- Service costs
- Booking procedures
- Vehicle safety

### 3. Retrieval-Augmented Generation (RAG)
Implemented ChromaDB to store automobile service information and retrieve relevant FAQ documents based on customer queries.

### 4. Service Cost Calculator
Implemented a tool to calculate estimated automobile service costs based on service type and vehicle quantity.

### 5. Service Recommendation Tool
Developed a complaint-based recommendation tool to suggest suitable maintenance services based on common vehicle symptoms.

### 6. Conversation Memory
Implemented conversation memory using LangGraph's in-memory checkpointer, allowing the assistant to maintain context across messages within the same conversation thread.

### 7. Google Sheets Integration
Integrated Google Sheets using Gspread to store customer service requests, including customer details, vehicle information, complaints, requested services, preferred schedule, and estimated cost.

### 8. Service Request Management
Created a structured service request system using Pydantic validation to validate customer information before storing requests.

### 9. Agent Evaluation
Created automated test cases using a CSV file to evaluate responses to automobile service queries, cost calculations, service recommendations, and service-center FAQs.

### 10. Agent Execution Tracing
Analyzed agent execution messages to identify AI model calls, tool invocations, and the workflow followed to generate responses.

## Implementation
The Automobile Service Center AI Agent was implemented using LangChain and Groq. Automobile service FAQs were stored in ChromaDB, enabling semantic retrieval of relevant knowledge. The agent was equipped with tools for service cost calculations, complaint-based service recommendations, FAQ retrieval, and service request logging.

Conversation memory was implemented using LangGraph's in-memory checkpointing. Google Sheets was integrated to store customer service requests, and automated evaluation tests were used to assess the agent's behavior.

## Expected Outcome
The completed system provides an AI-powered automobile service assistant capable of answering service-related questions, retrieving relevant knowledge, recommending services, calculating estimated costs, maintaining conversational context, and saving customer service requests to Google Sheets.

## Future Improvements
- Integrate real-time appointment scheduling.
- Add live vehicle service status tracking.
- Implement automated service reminders.
- Integrate SMS and WhatsApp notifications.
- Develop a vehicle maintenance history database.
- Improve symptom-based recommendations.
- Build an automobile service management dashboard.
- Integrate advanced vehicle diagnostics.

## Conclusion
This task demonstrates the development of an AI agent with RAG, vector database retrieval, conversation memory, tool calling, structured data validation, Google Sheets integration, and evaluation capabilities. It extends the Automobile Service Center Assistant into a more knowledge-driven system capable of handling customer service workflows more efficiently.
