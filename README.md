# IT Helpdesk Agent with Copilot Studio and Azure AI Foundry

A first-line IT helpdesk assistant for the employees of Contoso, a fictional manufacturer, built as a capstone project.

![Architecture diagram](assets/architecture.png)

## What I built

Employees ask the same IT questions again and again: WiFi, passwords, software installs, the status of a ticket. I wanted them to get an answer in a chat, and to be handed to a person when the assistant can't help.

I first built the assistant in Microsoft Copilot Studio. I then added an agent in Azure AI Foundry behind it, so that I could see how each answer was produced and evaluate it. A question typed in Copilot Studio goes through a Power Automate flow to the Foundry agent, and the answer comes back to the same chat.

## How it works

1. An employee types a question to the Copilot Studio agent.
2. Password reset requests go to the **Password Reset** topic, which checks the employee ID and records a ticket in Dataverse through Power Automate.
3. IT questions go to the **Ask IT Question via Foundry** topic, which passes the message text to **FoundryFlow**.
4. **FoundryFlow** sends an HTTP POST with a bearer token to the Foundry project's responses endpoint.
5. The Foundry agent (GPT-4o) searches the IT FAQ with File Search. For ticket status, software approval and employee ID format it has an OpenAPI tool that calls a small FastAPI service.
6. The flow returns the answer to Copilot Studio.

```mermaid
flowchart TD
    E[Employee asks a question] --> C[Copilot Studio agent]
    C -->|reset request| PT[Password Reset topic]
    PT --> PF[Password reset flow]
    PF --> DV[(Dataverse IT Tickets)]
    C -->|IT question| T[Ask IT Question via Foundry topic]
    T --> FF[FoundryFlow in Power Automate]
    FF -->|HTTP POST with bearer token| A[Foundry agent, GPT-4o]
    A --> FS[File Search over IT FAQ]
    A --> API[OpenAPI tool to FastAPI service]
    A -->|answer| FF
    FF --> C
```

## Key benefits

- Employees can ask in one chat instead of searching an FAQ document.
- The agent is instructed to answer from the IT FAQ and to say so when it can't find an answer.
- Its instructions tell it to protect other employees' data and to send HR, legal and health questions to the right team.
- Foundry traces show which tools ran for a response.

## Tech stack

| Part | Tool |
| --- | --- |
| Chat and topics | Microsoft Copilot Studio |
| Orchestration | Power Automate |
| Agent and model | Azure AI Foundry, GPT-4o |
| Knowledge | File Search over an IT FAQ |
| Live lookups | OpenAPI tool, FastAPI, ngrok (run from Google Colab) |
| Ticket storage | Dataverse |

## Setup

This repository documents the build. It does not contain an importable solution export, so you rebuild it by hand.

1. Create the agent in Azure AI Foundry and paste in [agent-instructions.md](agent-instructions.md).
2. Add your own IT FAQ to File Search.
3. Connect your own lookup API as an OpenAPI tool.
4. Build the Power Automate flow that calls the agent.
5. Create the Copilot Studio topics and test.

Details are in [docs/setup.md](docs/setup.md) and [docs/credentials.md](docs/credentials.md).

## Example

Question: "My WiFi won't connect, please help."

![Agent answer in the Foundry trace view](assets/agent-answer.png)

The lookup service returns demo data like this for a ticket (more in [sample-data](sample-data/)):

```json
{"ticket_number": "IT-1042", "status": "in_progress", "assigned_to": "Network Operations"}
```

The earlier Copilot Studio version, showing a cited answer and a handover to a person:

![Cited answer](assets/studio-cited-answer.png)
![Escalation](assets/studio-escalation.png)

## Customizing it

Change the agent's scope, tone and rules in the instructions. Swap the FAQ file to change what it knows. Point the OpenAPI tool at a real ticketing system to replace the demo data.

## Limitations

- This is a demo. The lookup service runs on a temporary ngrok address with made-up records and no authentication.
- The access token is created with the Azure CLI and expires after about an hour. A live version needs a service principal or managed identity.
- The instructions say to answer only from the FAQ and to cite the section. The Foundry setup also had Web search switched on, and the example answer above has no section citation, so neither rule should be relied on without fixing and testing.
- The flow passes only the latest message, so I have not shown that follow-up questions keep their context.
- Employee ID formats differ between the two parts of the build (CT and five digits in the password reset topic, E and four digits in the lookup service).

## Conclusion

The biggest thing Foundry added for me was proof: I could trace an answer and measure it, not just read a confident reply. It also took noticeably longer, and every extra layer was one more thing that could fail. For a short, stable FAQ I would keep Copilot Studio on its own. Next I would build a company directory lookup using the same OpenAPI pattern.

## Author

Paidamoyo, Clarity Desk
[Your Upwork or LinkedIn link]
