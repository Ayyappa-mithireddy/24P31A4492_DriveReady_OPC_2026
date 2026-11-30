# Day 2 Task — Automobile Service Center AI Agent

## Project Overview
The Automobile Service Center AI Agent is a conversational AI assistant designed to help customers with automobile-related service queries. It provides information about vehicle maintenance, service costs, customer complaints, and appointment-related assistance using a Large Language Model (LLM).

The agent uses the Groq API with the OpenAI SDK to generate intelligent responses and Python functions to manage service-related information.

## Objectives
- Build an AI-powered automobile service assistant.
- Integrate an LLM using the Groq API.
- Use system prompts to define the agent's role and behavior.
- Handle automobile service cost calculations using Python.
- Process service information using dictionaries and JSON.
- Implement decorators for function logging.
- Maintain conversation history and short-term memory.
- Handle API errors gracefully.

## Technologies Used
- Python
- Google Colab
- Groq API
- OpenAI SDK
- GPT-OSS 120B
- JSON
- Python Functions and Decorators

## Features

### 1. Basic LLM Interaction
Connects to the Groq API and generates responses for automobile-related customer queries.

### 2. System Prompt
Defines the AI's role as an Automobile Service Center Assistant, including its responsibilities, response style, and safety guidelines.

### 3. Automobile Service Management
Maintains service details and estimated prices using Python dictionaries, including:
- Oil Change
- General Service
- Brake Inspection
- Wheel Alignment
- Battery Check
- AC Service

### 4. Service Cost Calculation
Calculates estimated service costs based on the selected service and quantity.

### 5. JSON Data Processing
Converts automobile service and customer request data between Python dictionaries and JSON format.

### 6. Function Decorators
Uses a custom decorator to log function calls and their results, helping monitor service cost calculations.

### 7. Conversation Memory
Maintains recent conversation history so the AI can understand follow-up questions and provide context-aware responses.

### 8. Error Handling
Handles API rate limits, connection errors, and unexpected exceptions to improve reliability.

### 9. Interactive Chat
Provides a continuous conversational interface where customers can ask automobile service questions and exit the session using commands such as `bye`, `exit`, or `quit`.

## Implementation
The project is implemented in Google Colab using Python. The Groq API key is securely accessed through Colab Secrets using the secret name `Automobile`.

The OpenAI SDK is configured with Groq's API endpoint, and the `openai/gpt-oss-120b` model is used for generating responses. Python functions handle service price calculations, while JSON is used for structured data processing. A decorator is implemented for logging, and conversation history is maintained to support short-term memory.

## Expected Outcome
The agent can interact with customers in natural language, answer automobile maintenance questions, provide service price estimates, process service-related data, and maintain context throughout a conversation.

## Future Improvements
- Integrate a real appointment booking system.
- Connect to a database for customer and vehicle records.
- Implement real-time service status tracking.
- Add automated service reminders.
- Integrate WhatsApp or SMS notifications.
- Develop a web-based customer interface.

## Conclusion
This task demonstrates the integration of Large Language Models with Python to build an interactive Automobile Service Center AI Agent. It combines prompt engineering, API integration, structured data handling, function-based calculations, decorators, memory, and error handling to create a foundation for a smarter automobile service management system.
