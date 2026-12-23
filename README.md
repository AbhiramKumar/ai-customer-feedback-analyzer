# AI-Powered Customer Feedback Analyzer & Email Automation

## Project Overview

An AI-powered automation solution built using n8n, OpenRouter, and Gmail to analyze customer feedback, identify sentiment, route feedback to the appropriate team, and automate email communication.

The project consists of two workflows.

## Workflow 1: Customer Feedback Management

Customers submit their feedback through an n8n form containing their details, interest, rating, and comments.

The AI Agent analyzes the feedback and a Switch node routes it based on the rating.

**Positive Feedback (Rating 4–5)**
- Identifies positive customer sentiment.
- Generates a personalized thank-you response.
- Sends the response directly to the customer.

**Negative Feedback (Rating 1–3)**
- Identifies negative customer sentiment.
- Analyzes the customer's complaint.
- Generates three relevant improvement recommendations.
- Determines the appropriate escalation.
- Sends a detailed investigation report to the Customer Support Team.
- Sends an acknowledgment and personalized response to the customer.

## Workflow 2: Gmail Email Classification & Automated Replies

This workflow monitors incoming emails from my personal Gmail account.

The AI Text Classifier categorizes emails into:

- Naukri Notifications
- Recruiter / HR
- Testing Mails
- Other

Based on the incoming email content, an AI Agent generates a contextual and personalized email reply.

The categories were designed around the types of emails received in my personal mailbox.

## Technologies Used

- n8n – Workflow automation
- OpenRouter – AI model integration
- AI Agents – Feedback analysis and reply generation
- Gmail API – Email communication
- Gmail Trigger – Incoming email monitoring
- JavaScript – Custom logic
- Structured Output Parser – Structured AI responses
- Switch Node – Rating-based routing

## Key Learning Outcomes

- Building multi-step AI automation workflows.
- Integrating LLMs with business processes.
- Implementing sentiment-based routing.
- Automating internal escalation communication.
- Creating contextual email classification and responses.
- Integrating Gmail with n8n.

## Security

Workflow exports are sanitized before publication. Credentials, tokens, and personal customer information must not be committed to the repository.

