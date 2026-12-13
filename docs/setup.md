# Setup

1. In Azure AI Foundry, create a project and deploy GPT-4o.
2. Create an agent and paste in the text from `agent-instructions.md`.
3. Add File Search and upload your IT FAQ. The original FAQ is not included here.
4. Leave Web search off so answers come from the FAQ.
5. Run a lookup API with the four routes in `architecture.md` and give it a public HTTPS address. The original service code is not included here.
6. Add it to the agent as a custom OpenAPI tool.
7. In Power Automate, create FoundryFlow with a `question` input and an `answer` output. Add an HTTP POST to `https://YOUR-RESOURCE.services.ai.azure.com/api/projects/YOUR-PROJECT/openai/v1/responses` with the headers `Content-Type: application/json` and `Authorization: Bearer YOUR_ACCESS_TOKEN`.
8. In Copilot Studio, create the topic "Ask IT Question via Foundry" and call the flow with the user's message.
9. Add the Password Reset topic and the Dataverse IT Tickets table if you want ticket logging.
10. Test with a WiFi question, a ticket number such as IT-1042 and a software name, then check the traces.

## Troubleshooting

- 401 from the HTTP step: the access token has expired, so create a new one.
- Tool calls fail: the ngrok address changed or the notebook stopped, so update the OpenAPI schema.
- Flow ends with no response: open the run history and look for the first failed step.
