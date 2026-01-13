# Solace Agent Mesh Demo 🚀

This repository demonstrates a **Multi-Agent Orchestration System** built on a **Solace PubSub+ Event Mesh**.

## Key Architecture Features
* **Asynchronous Communication:** Agents interact via a decoupled event-driven architecture using Solace.
* **Orchestration:** Features a central Orchestrator Agent that plans and delegates tasks to specialized tools.
* **Resiliency:** Built to handle disconnected states and high-throughput event streaming.

## Technical Stack
* **Broker:** Solace PubSub+ (WebSockets/TLS)
* **Intelligence:** OpenAI GPT-4o
* **Framework:** Solace AI Connector / Agent Mesh

## Getting Started
1. Clone the repo.
2. Install dependencies: `pip install -r requirements.txt`
3. Configure your keys: `cp .env.template .env` (Add your Solace & OpenAI credentials).
4. Run the application: `sam run`
