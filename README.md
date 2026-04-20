# LeadFlow

Automation system for processing and routing leads.

## Stack
- n8n
- Telegram API
- CRM integration
- HTML form

## Run

cd infra
docker-compose up

## Flow

Frontend → Webhook → n8n → CRM + Telegram + Storage
