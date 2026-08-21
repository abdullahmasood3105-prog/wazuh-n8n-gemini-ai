# wazuh-n8n-gemini-ai
Deployment of Wazuh SIEM with endpoint monitoring and an automated n8n + Gemini AI pipeline for security alert analysis, threat intelligence enrichment, and recommended response.
# Week 6 Internship Assignment – Wazuh + n8n + Google Gemini

This was my Week 6 internship assignment, where I worked on connecting Wazuh-style security alerts with n8n and Google Gemini for AI-assisted alert analysis.

### What I did

- Created an n8n Webhook to receive security alerts.
- Sent a Wazuh-style login failure alert using PowerShell.
- Verified that the Webhook received the JSON alert correctly.
- Configured the Google Gemini API in n8n.
- Connected Google Gemini Chat Model with a Basic LLM Chain.
- Created an AI prompt to analyze security alerts.
- Asked the AI to explain what happened, the severity, possible cause, and recommended next steps.

### Purpose

The purpose of the task was to understand how security alerts can be connected with workflow automation and AI to assist with initial alert analysis.

### Tools Used

- Wazuh
- n8n
- Google Gemini
- Webhooks
- REST API
- JSON
- PowerShell

### Project Status

The Webhook and Gemini configuration were successfully completed. During final testing, I faced an input connection issue with the LLM Chain, so the complete end-to-end AI analysis is still being worked on.
