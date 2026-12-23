## Workflow Architecture

This project consists of two automated workflows:

### Workflow 1: Customer Feedback Management

1. Customer submits feedback through an n8n form.
2. AI analyzes the feedback and identifies customer sentiment based on the rating and comments.
3. **Positive feedback:** A personalized appreciation email is sent directly to the customer.
4. **Negative feedback:** The feedback is routed to the Customer Support Team.
5. The Customer Support Team receives an AI-generated feedback analysis, escalation details, and recommended improvement actions.
6. The customer receives an acknowledgment email with a personalized response.

### Workflow 2: Email Categorization and Automated Replies

1. Monitors incoming emails using Gmail Trigger.
2. AI classifies incoming emails into predefined categories.
3. Categories include:
   - Naukri Notifications
   - Recruiter / HR
   - Testing Mails
   - Other
4. Generates context-aware email replies based on the incoming email content.
5. Sends an appropriate automated reply.

**Email Integration Note:** I used my personal Gmail account to build and test the email automation. The email categories were defined based on the types of emails received in my mailbox, including job notifications, recruiter communications, testing emails, and other messages.

## Technologies Used

- n8n
- OpenRouter
- AI Agents / LLM
- Gmail API and Gmail Trigger
- JavaScript
- Structured Output Parser
- Switch and IF Nodes
