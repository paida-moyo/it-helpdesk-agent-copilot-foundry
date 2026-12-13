# Architecture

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

## Copilot Studio

The agent handles the conversation. Four system topics are customised (Greeting, Goodbye, Fallback, Escalate), and a routing topic branches on the user's intent.

The **Password Reset** topic validates the employee ID with the pattern `CT\d{5}`, escalates after three failed attempts and asks for confirmation.

The **Ask IT Question via Foundry** topic sends `Activity.Text` as `question` to FoundryFlow and receives `answer`.

![Topic calling the flow](../assets/copilot-topic.png)

## Power Automate

**FoundryFlow** takes the question, sets the access token, calls the Foundry responses endpoint with HTTP POST, reads the JSON reply and returns the answer.

**SubmitITTicket** writes tickets to Dataverse. It checks a Request Key column first so the same request does not create two rows.

## Azure AI Foundry

The agent runs GPT-4o with the instructions in this repository, File Search over the IT FAQ, and an OpenAPI tool. A content safety policy filters queries, and Foundry's evaluation tools are used to check the agent.

## Lookup service

A FastAPI service exposes `/tickets/{ticket_number}`, `/software/{software_name}`, `/employees/id-format` and `/health`.

## What I learned from debugging the flows

- A silent BadGateway or NoResponse often traces back to a BadRequest on one specific step.
- Dataverse filter expressions need internal column names, not display names.
- List Rows returns an array, which can create an unwanted loop. `first()` and `empty()` in Compose actions avoid it.
- Check which branch of a condition holds the action you meant.
