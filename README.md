
# AI-Powered Customer Feedback Analyzer

## Project Overview
An AI-powered customer feedback automation workflow built using n8n and OpenRouter.

The workflow analyzes customer feedback, identifies sentiment, generates personalized responses, and routes feedback to the appropriate support process.

## Workflow Features
- Customer feedback collection through an n8n form.
- AI-powered sentiment and feedback analysis.
- Rating-based routing using Switch.
- Personalized customer email responses.
- Internal customer support escalation emails.
- AI-generated improvement recommendations.
- Automated email classification and reply generation.

## Technologies Used
- n8n
- OpenRouter
- AI / LLM
- Gmail
- JavaScript
- Structured Output Parser

## Workflow Architecture
Customer Form → AI Agent → Sentiment Analysis → Rating-Based Routing → Gmail Notifications → Customer Response

## Setup
1. Import the workflow JSON into n8n.
2. Configure Gmail OAuth credentials.
3. Configure OpenRouter credentials.
4. Update the email placeholders.
5. Test the workflow using sample feedback.

## Security
No API keys, passwords, or OAuth tokens should be committed to this repository.

## Author
Abhiram Kumar

GitHub: https://github.com/AbhiramKumar
