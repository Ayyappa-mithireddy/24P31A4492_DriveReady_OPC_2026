# Day 3 Task — Automobile Service Center AI Agent

## Project Overview
The Automobile Service Center AI Agent is an AI-powered conversational assistant designed to help customers with vehicle maintenance, service complaints, estimated service costs, and appointment-related queries. It uses LangChain and the Groq API to generate responses, maintain conversation context, and evaluate the AI's performance using automated test cases.

## Objectives
- Integrate Large Language Models using LangChain and Groq.
- Create reusable prompt templates.
- Maintain conversation history and memory.
- Generate automated test cases using CSV files.
- Evaluate AI responses using keyword-based testing.
- Implement a LangChain agent.
- Compare LLM responses at different temperature settings.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- GPT-OSS 120B
- CSV
- ChatPromptTemplate
- StrOutputParser

## Features

### 1. LLM Integration
Connects to the Groq API using ChatGroq and the GPT-OSS 120B model to answer automobile-related questions.

### 2. Prompt Engineering
Uses a system prompt to define the assistant's role, capabilities, response format, and safety rules.

### 3. Conversation Memory
Stores previous user and AI messages to help the assistant remember vehicle details and customer requirements during the conversation.

### 4. Automobile Service Assistance
Provides support for vehicle complaints, maintenance tips, service recommendations, estimated prices, booking inquiries, and service status questions.

### 5. Automated Test Generation
Creates a `tests.csv` file containing automobile-related questions and expected keywords for evaluating AI responses.

### 6. Response Evaluation
Runs multiple test cases, compares AI-generated responses against expected keywords, and displays PASS or FAIL results with an overall pass percentage.

### 7. LangChain Agent
Creates an agent using LangChain's `create_agent` framework to handle automobile service queries.

### 8. Temperature Comparison
Tests the model with different temperature settings (0.3 and 1.0) to observe differences in response creativity and consistency.

## Implementation
The project is implemented in Google Colab using Python. The Groq API key is accessed through Colab Secrets using the secret name `Automobile`.

LangChain's `ChatPromptTemplate` and `MessagesPlaceholder` are used to construct prompts with conversation history. `StrOutputParser` converts the model response into readable text. A testing framework loads test cases from a CSV file and evaluates the generated answers. The agent is created using `create_agent`, and multiple temperature settings are used to compare model behavior.

## Expected Outcome
The agent can answer automobile service queries, retain conversational context, provide maintenance recommendations and cost estimates, and undergo automated testing. It also demonstrates how LLM chains and agent frameworks can be used to build AI-powered customer support systems.

## Future Improvements
- Connect a real appointment booking system.
- Integrate customer and vehicle databases.
- Implement real-time service status tracking.
- Add automated service reminders.
- Integrate SMS or WhatsApp notifications.
- Add real tools to the LangChain agent.
- Improve automated evaluation beyond keyword matching.
- Develop a web-based interface for customers.

## Conclusion
This task demonstrates the development of an automobile service assistant using LangChain, Groq, prompt engineering, conversation memory, automated testing, and agent architecture. It provides a foundation for building a smarter automobile service center system capable of automating customer interactions and improving service assistance.
