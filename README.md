
# AI Email Autoresponder

![n8n](https://img.shields.io/badge/n8n-Workflow%20Automation-EA4B71)
![Google Gemini](https://img.shields.io/badge/Google-Gemini-4285F4)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6-F7DF1E)
![Gmail](https://img.shields.io/badge/Gmail-API-EA4335)
![Google Drive](https://img.shields.io/badge/Google-Drive-34A853)

## Project Overview

An AI-powered email automation system built with n8n, Google Gemini, Gmail, Google Drive, and JavaScript.

The workflow automatically processes incoming emails, retrieves a PDF knowledge base from Google Drive, extracts its content, and uses an AI language model to generate contextual email responses.

The project demonstrates the integration of large language models, document processing, cloud services, and automated communication within a unified workflow.

## Key Features

- Automated incoming email detection using Gmail.
- PDF knowledge base retrieval from Google Drive.
- PDF text extraction and processing.
- JavaScript-based data preparation.
- Contextual response generation using Google Gemini.
- Automated replies to incoming email messages.
- Configurable knowledge base and AI prompts.
- Self-hosted or cloud-based n8n deployment.

## System Architecture

```mermaid
flowchart TD
    A[Gmail Trigger] --> B[Google Drive - Download PDF]
    B --> C[Extract PDF Text]
    C --> D[JavaScript Processing]
    D --> E[Google Gemini]
    E --> F[Gmail - Reply to Email]
```

## Project Demonstration

### 1. Workflow Architecture

The workflow connects email monitoring, document retrieval, PDF processing, AI response generation, and automated email delivery.

<img width="880" alt="n8n Workflow Architecture" src="https://github.com/user-attachments/assets/f5c1f811-8c7c-45f2-a354-8f24ef5d16b6" />

### 2. Email Automation Demonstration

The following screenshot illustrates the project's email automation demonstration.

<img width="1302" alt="Email Automation Demonstration" src="https://github.com/user-attachments/assets/fc673815-7eda-469e-a3be-37f0085336af" />

## Technical Stack

| Technology | Purpose |
|---|---|
| n8n | Workflow orchestration |
| Google Gemini | AI response generation |
| Gmail API | Email monitoring and replies |
| Google Drive API | Knowledge base retrieval |
| JavaScript | Data preparation and processing |
| PDF Processing | Knowledge base text extraction |
| OAuth 2.0 | Google service authentication |

## Workflow Logic

1. Detect an incoming email using the Gmail Trigger.
2. Download the configured PDF knowledge base from Google Drive.
3. Extract the textual content of the PDF document.
4. Process the extracted information using JavaScript.
5. Generate a contextual response using Google Gemini.
6. Send the generated reply through Gmail.

## Repository Structure

    ai-email-autoresponder/
    ├── workflows/
    │   └── email-autoresponder.json
    ├── assets/
    │   └── workflow.png
    ├── .gitignore
    └── README.md

## Installation and Configuration

### Prerequisites

- An n8n instance.
- A Google account with Gmail and Google Drive access.
- Google Gemini API credentials.
- A PDF knowledge base stored in Google Drive.
- Configured Google service credentials.

### Setup

1. Download the workflow JSON from the workflows directory.
2. Import the JSON file into n8n.
3. Configure Gmail credentials.
4. Configure Google Drive credentials.
5. Configure Google Gemini credentials.
6. Select the PDF knowledge base in the Google Drive node.
7. Review and customize the AI prompt.
8. Test the workflow using a controlled email account.
9. Activate the workflow after validating its responses.

## Potential Applications

- Customer support automation.
- University admissions inquiries.
- Frequently asked questions.
- Product and service information.
- Internal organizational knowledge assistance.
- Business email automation.

## Future Improvements

- Human escalation for unanswered inquiries.
- Confidence-based response validation.
- Multiple-document knowledge bases.
- Vector database integration and semantic retrieval.
- Email classification and priority routing.
- Duplicate response prevention.
- Human approval before sending sensitive replies.
- Monitoring and error-handling workflows.

## Security Considerations

- Store API keys and credentials securely within n8n.
- Never commit authentication tokens or private documents.
- Restrict access to connected Google services.
- Treat incoming emails as untrusted input.
- Validate AI-generated responses before production deployment.

## Project Status

Functional automation prototype demonstrating AI-assisted email responses using a PDF knowledge base.

## Author

**Yaser Raslan**

Mechatronics Engineer | AI Automation | Workflow Development

- GitHub: https://github.com/yasoking
- LinkedIn: https://www.linkedin.com/in/yaso-raslan-b913b6255/
