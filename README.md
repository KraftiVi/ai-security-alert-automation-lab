# AI Security Alert Automation Lab

A hands-on security automation lab that uses **n8n**, **Ollama**, and **Discord webhooks** to simulate a lightweight SOC alert workflow.

The workflow ingests a security alert, sends it to a locally hosted AI model for analysis, formats the response into structured fields, and delivers a real-time notification to Discord.

> This project is a homelab proof-of-concept. It is not intended to be a production-grade SOC/SOAR deployment.

---

## Project Overview

```text
Security Alert Payload → n8n Webhook → Ollama AI Analysis → Report Formatter → Discord Alert
```

This lab demonstrates how security teams can use automation to reduce repetitive alert triage tasks and turn raw alert data into readable analyst notifications.

---

## Tools Used

- **Ubuntu Server VM** — lab host
- **Docker / Docker Compose** — containerized services
- **n8n** — workflow automation engine
- **Ollama** — local AI model hosting
- **TinyLlama / Qwen2.5 0.5B** — lightweight local LLM models
- **Discord Webhook** — alert notification channel
- **PowerShell / cURL** — alert simulation and testing

---

## Workflow

![Workflow Overview](screenshots/01-workflow-overview.png)

### 1. Alert Ingestion

The workflow starts with a webhook that receives a simulated security alert in JSON format.

![Webhook Input](screenshots/02-webhook-input.png)

Example test payload:

```json
{
  "rule": {
    "level": 10,
    "description": "SSH brute force"
  },
  "agent": {
    "name": "server1"
  },
  "data": {
    "srcip": "45.33.32.156"
  }
}
```

### 2. AI Analysis

n8n sends the alert details to a local Ollama model through an HTTP Request node.

![AI Request and Output](screenshots/03-ai-request-output.png)

Example Ollama request body:

```json
{
  "model": "tinyllama",
  "prompt": "SOC alert: failed SSH logins from 45.33.32.156. Give severity and action.",
  "stream": false
}
```

### 3. Report Formatting

The AI response is parsed into structured fields such as severity, action, and summary.

![Report Formatter](screenshots/04-report-formatter.png)

Example extracted fields:

```text
severity: critical
action: investigate and lock down SSH access
summary: full AI-generated analysis
```

### 4. Discord Alerting

The final formatted message is sent to Discord using a webhook.

![Discord Alert](screenshots/05-discord-alert.png)

---

## Example Output

```text
🚨 AI Security Alert

Severity: critical

Summary: Failed SSH login attempts from suspicious IP address 45.33.32.156.

Action: Investigate source IP, review SSH logs, and restrict unauthorized access.
```

---

## Setup Notes

### n8n Docker Compose

```yaml
version: "3"

services:
  n8n:
    image: n8nio/n8n:latest
    container_name: n8n
    ports:
      - "0.0.0.0:5678:5678"
    environment:
      N8N_SECURE_COOKIE: "false"
      N8N_HOST: 0.0.0.0
      N8N_PORT: 5678
      N8N_PROTOCOL: http
    volumes:
      - n8n_data:/home/node/.n8n
    restart: unless-stopped

volumes:
  n8n_data:
```

### Ollama Docker Container

```bash
sudo docker run -d \
  --name ollama \
  -p 11434:11434 \
  -v ollama:/root/.ollama \
  ollama/ollama
```

Pull a lightweight model:

```bash
sudo docker exec -it ollama ollama pull tinyllama
```

Connect Ollama to the n8n Docker network:

```bash
sudo docker network connect n8n_default ollama
```

---

## Test Command

Use this PowerShell command to simulate an incoming alert:

```powershell
curl -Method POST http://192.168.56.103:5678/webhook-test/security-alert `
-ContentType "application/json" `
-Body '{"rule":{"level":10,"description":"SSH brute force"},"agent":{"name":"server1"},"data":{"srcip":"45.33.32.156"}}'
```

For an activated production workflow, use:

```text
/webhook/security-alert
```

For testing inside the n8n editor, use:

```text
/webhook-test/security-alert
```

---

## What I Learned

- How to deploy n8n with Docker
- How to connect Docker containers over a shared bridge network
- How to call a local LLM through the Ollama API
- How to ingest JSON alert data with a webhook
- How to format AI output into structured alert fields
- How to send automated notifications to Discord
- How local AI performance depends on CPU, RAM, model size, and prompt length

---

## Limitations

This is a homelab proof-of-concept, not production best practice.

Current limitations:

- Uses simulated alerts instead of a live SIEM event source
- Discord is used for lab alerting instead of enterprise ticketing or SOAR tools
- No authentication or token validation on the webhook
- No queue/retry handling if n8n or Ollama is offline
- AI output is useful for summarization but should not be used as the final source of truth for severity decisions

---

## Future Improvements

- Integrate Wazuh alerts as a live SIEM source
- Add VirusTotal or AbuseIPDB IP reputation enrichment
- Add conditional routing based on alert severity
- Add webhook authentication or shared secret validation
- Add ticket creation through Jira, ServiceNow, or GitHub Issues
- Add automated IP blocking as a controlled active response step

---

## Resume Bullet

> Built an AI-powered security automation workflow using n8n, Ollama, and Discord webhooks to ingest simulated SOC alerts, generate local AI-assisted threat analysis, format structured output, and deliver real-time notifications.
