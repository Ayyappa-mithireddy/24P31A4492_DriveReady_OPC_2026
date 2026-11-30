# Day 6 Task – Automobile Service Center AI Agent

## Overview
The Day 6 task focuses on building an intelligent Automobile Service Center AI Agent using LangGraph. The system classifies user queries based on intent and routes them to the appropriate agent for handling FAQs, automobile service requests, or general conversation.

## Objectives
- Implement intent classification using an LLM.
- Build a multi-agent workflow using LangGraph.
- Implement conditional routing based on user intent.
- Integrate Retrieval-Augmented Generation (RAG) for automobile FAQs.
- Create tools for service cost estimation and service recommendations.
- Integrate Google Sheets for service request logging.
- Handle normal, tricky, and out-of-scope queries.

## Technologies Used
- Python
- Google Colab
- Groq API
- `openai/gpt-oss-120b`
- LangChain
- LangGraph
- ChromaDB
- Pydantic
- Google Sheets API
- RAG (Retrieval-Augmented Generation)

## Features

### 1. Intent Classification
The LLM classifies user queries into three categories:

- **Service:** Vehicle problems, service costs, maintenance, recommendations, or service requests.
- **FAQ:** General automobile service information, maintenance questions, and frequently asked questions.
- **Other:** Greetings, casual conversations, and unrelated queries.

### 2. Conditional Routing
LangGraph routes each user message based on the classified intent to the appropriate processing node.

- FAQ → FAQ Agent
- Service → Service Agent
- Other → Greeting or fallback response

### 3. Automobile FAQ Knowledge Base
ChromaDB stores automobile-related FAQ information and retrieves relevant content using semantic search.

Topics include:
- Automobile service center information
- Oil changes and general maintenance
- Brake inspections
- Wheel alignment
- Battery checks
- AC service
- Service costs
- Safety recommendations
- Service request limitations

### 4. Service Cost Estimation
The agent uses a tool to calculate estimated automobile service costs based on service type and quantity.

| Service | Estimated Cost |
|---|---:|
| Oil Change | ₹1,500 |
| General Service | ₹3,000 |
| Brake Inspection | ₹500 |
| Wheel Alignment | ₹1,000 |
| Battery Check | ₹300 |
| AC Service | ₹2,000 |

*These costs are illustrative estimates.*

### 5. Service Recommendation
The AI recommends automobile services based on the symptoms or complaints provided by the user.

Examples:
- Brake grinding → Brake Inspection
- Vehicle vibration → Wheel Alignment
- Weak battery → Battery Check
- AC cooling issues → AC Service

### 6. Google Sheets Integration
Service requests can be stored in Google Sheets with the following information:

- Customer name
- Vehicle details
- Complaint
- Requested service
- Quantity
- Contact number
- Preferred date
- Preferred time
- Estimated cost

Saving a request does not automatically confirm an appointment.

### 7. Multi-Agent Architecture
The system contains specialized agents:

- **FAQ Agent:** Answers questions using FAQ retrieval and available tools.
- **Service Agent:** Handles vehicle complaints, recommendations, cost estimation, and service requests.
- **Other Node:** Handles greetings and general fallback responses.

### 8. Testing and Evaluation
The workflow is tested using:

- Normal FAQ questions
- Service-related complaints
- Cost inquiries
- Greetings and general queries
- Tricky questions
- Safety-related situations
- Out-of-scope queries

The system displays the detected intent and the corresponding agent response for each test case.

## Implementation Workflow

1. Initialize the Groq LLM.
2. Connect Google Sheets for service request storage.
3. Define automobile service prices and recommendation mappings.
4. Create service tools using LangChain.
5. Create a structured service request model using Pydantic.
6. Store FAQ knowledge in ChromaDB.
7. Implement FAQ retrieval using RAG.
8. Create specialized FAQ and Service agents.
9. Classify user intent.
10. Build a LangGraph workflow with conditional routing.
11. Visualize the workflow.
12. Run test cases and interactive conversations.

## Expected Outcome
A functional Automobile Service Center AI Agent capable of classifying user queries, routing them to specialized agents, retrieving FAQ information, recommending services, estimating costs, and saving customer service requests to Google Sheets.

## Future Improvements
- Real appointment booking and confirmation
- Live vehicle service status tracking
- Integration with automobile service databases
- Improved intent classification
- Better symptom detection
- More advanced RAG retrieval
- Web interface for customers
- Automated reminders and notifications

## Conclusion
The Day 6 task demonstrates the implementation of an intent-based AI agent workflow using LangGraph. By combining LLM-powered classification, conditional routing, RAG, specialized agents, service tools, and Google Sheets integration, the system provides a modular foundation for an intelligent automobile service assistant.
