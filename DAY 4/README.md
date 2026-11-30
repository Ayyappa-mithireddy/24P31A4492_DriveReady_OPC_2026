# Day 4 Task — Automobile Service Center AI Agent

## Project Overview
The Automobile Service Center AI Agent is an intelligent customer service assistant designed to automate automobile service-related interactions. It uses LangChain tools, the Groq API, structured data validation, and Google Sheets integration to provide service recommendations, calculate estimated costs, collect appointment details, and save customer service requests.

## Objectives
- Build a tool-using AI agent with LangChain.
- Integrate the Groq API with an LLM.
- Implement custom tools for automobile service operations.
- Calculate service costs programmatically.
- Recommend services based on vehicle complaints.
- Collect and validate structured customer information.
- Store service requests in Google Sheets.
- Inspect agent execution traces and tool calls.

## Technologies Used
- Python
- Google Colab
- LangChain
- LangChain-Groq
- Groq API
- GPT-OSS 120B
- Google Sheets
- Gspread
- Pydantic
- Google Authentication

## Features

### 1. LLM Integration
Uses ChatGroq with the GPT-OSS 120B model to understand customer queries and generate automobile service-related responses.

### 2. Service Cost Calculation
Implements a custom tool to calculate estimated costs for oil changes, general service, brake inspections, wheel alignment, battery checks, and AC service.

### 3. Service Recommendations
Analyzes vehicle complaints and suggests suitable service options based on symptoms such as braking noises, battery problems, AC issues, and maintenance needs.

### 4. Appointment Request Management
Collects customer details, vehicle information, complaints, service requirements, preferred appointment dates, and times.

### 5. Google Sheets Integration
Uses Google Sheets as a storage system to save customer service requests, including contact information, vehicle details, requested services, appointment preferences, and estimated costs.

### 6. Structured Data Validation
Uses Pydantic models to organize and validate customer service request information in a structured format.

### 7. Tool Calling
Implements LangChain tools that allow the AI agent to perform specific tasks such as cost calculation, service recommendations, and saving requests.

### 8. Conversation History
Maintains conversation history so the agent can understand follow-up queries and remember previously provided customer and vehicle details.

### 9. Edge Case Testing
Tests scenarios such as unsupported services, incomplete booking details, invalid quantities, and automobile service recommendations.

### 10. Agent Trace Analysis
Displays the full execution trace, including AI messages, tool calls, and tool responses, to understand how the agent processes requests.

### 11. Structured Information Extraction
Uses structured LLM output to extract customer details, vehicle information, complaints, requested services, contact numbers, and preferred appointment details from natural-language messages.

## Implementation
The project is implemented in Google Colab using Python. The Groq API key is securely accessed through Colab Secrets using the secret name `Automobile`.

LangChain's `@tool` decorator is used to create custom tools. Pydantic is used for structured validation, while Gspread and Google Authentication are used to connect to Google Sheets. The `create_agent` framework combines the LLM with the available tools, enabling it to select and execute tools based on customer requests.

## Expected Outcome
The agent can understand customer automobile complaints, recommend appropriate services, calculate estimated service costs, collect appointment information, and save service requests to Google Sheets. It also demonstrates tool calling, structured data extraction, and multi-step AI agent execution.

## Future Improvements
- Integrate a real appointment scheduling system.
- Add live service status tracking.
- Implement automatic service reminders.
- Integrate WhatsApp or SMS notifications.
- Connect vehicle service history and customer databases.
- Develop a web-based dashboard for service center staff.
- Add advanced vehicle diagnostic capabilities.

## Conclusion
This task demonstrates the development of a tool-enabled Automobile Service Center AI Agent using LangChain and Groq. By combining LLM reasoning with Python tools, structured validation, and Google Sheets integration, the system moves beyond simple conversation toward practical automation of automobile service center workflows.
