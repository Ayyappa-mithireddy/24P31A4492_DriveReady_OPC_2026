# Day 1 Task — Automobile AI Service Center Agent

## Overview
Automobile is an AI-powered automobile service center assistant built using Groq LLMs and LangChain. It helps customers with vehicle complaints, maintenance guidance, service booking queries, service status enquiries, and vehicle maintenance reminders.

The agent uses natural language processing to understand customer queries and provide helpful, professional responses tailored to automobile service needs.

## Objectives
- Understand how Large Language Models (LLMs) work through API integration.
- Build an AI assistant using LangChain and Groq.
- Design a system prompt for a domain-specific AI agent.
- Handle automobile customer queries using natural language.
- Implement basic prompt security testing using Prompt Guard.

## Technologies Used
- Python
- Google Colab
- LangChain Groq
- Groq API
- GPT-OSS 120B
- Llama Prompt Guard 2 (22M)

## Features
1. **Vehicle Complaint Assistance** — Understand vehicle problems and suggest appropriate next steps.
2. **Service Booking Assistance** — Collect customer details and service appointment requirements.
3. **Maintenance Guidance** — Provide general vehicle maintenance recommendations.
4. **Service Status Queries** — Handle service progress enquiries.
5. **Safety Assistance** — Identify potentially dangerous vehicle issues and recommend safe action.
6. **Service Reminders** — Help customers determine when maintenance may be due.
7. **Customer FAQ** — Answer common automobile service-related questions.
8. **Cost Queries** — Provide general guidance about maintenance costs without inventing exact prices.
9. **Prompt Guard Security Testing** — Test potentially malicious prompts using a security classification model.

## Implementation
The project retrieves a Groq API key stored in Google Colab Secrets under the name `Automobile`. The LangChain `ChatGroq` integration initializes the language model, and a system prompt defines the assistant's role, responsibilities, response style, and safety rules.

A reusable `ask()` function accepts customer questions and sends them to the model with the system instructions. Test cases demonstrate the assistant's capabilities across different automobile service scenarios.

## Security
The project includes Prompt Guard testing to examine malicious or instruction-override prompts. Safety instructions restrict unsupported repair claims, fabricated service records, unsafe driving advice, and unverified booking confirmations.

The API key is stored in Colab Secrets instead of being hardcoded into the notebook.

## Test Scenarios
- Vehicle brake complaint
- Service appointment request
- Routine maintenance recommendations
- Vehicle service status enquiry
- Engine overheating emergency
- Service reminder enquiry
- Service center FAQ
- Maintenance cost enquiry
- Prompt injection security test

## Expected Outcome
A functional AI automobile service assistant that can understand customer queries, generate helpful automobile-related responses, follow safety instructions, and demonstrate basic AI security testing.

## Future Improvements
- Integrate appointment booking APIs.
- Add a customer and vehicle database.
- Enable real-time repair status tracking.
- Connect WhatsApp Business.
- Automate maintenance reminders.
- Add voice-based customer interaction.
- Implement technician scheduling and service management.

## Conclusion
Automobile demonstrates the practical use of LLMs in customer service automation for the automotive industry. It showcases API-based AI integration, prompt engineering, domain-specific assistant development, and basic prompt security testing using Groq and LangChain.
