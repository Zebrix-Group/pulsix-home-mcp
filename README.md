<img src="./pulsix-home-mark.svg" width="72" height="72" alt="Pulsix Home">

# Pulsix Home MCP

Find a water heater model, the last furnace filter change, or the warranty page that describes parts coverage. Pulsix Home connects a compatible AI assistant to a private record maintained by the homeowner.

This repository contains the official connection guide, logo and tool catalog. The service runs at [Pulsix Home](https://pulsixhome.ai/). No local installation or server source is included.

## Connect

1. Sign in at [Pulsix Home](https://app.pulsixhome.ai/), add a home and record a system or maintenance note.
2. In a compatible client, add the remote Streamable HTTP endpoint `https://pulsixhome.ai/mcp` and sign in using OAuth.
3. Back in the app, refresh **Connected assistants**. Approve the request you initiated and select the correct home. File and incident access are separate permissions. Revoke the grant here at any time.
4. Ask which homes are connected. If access is denied, review the account, grant and expiration. See the [setup guide](https://pulsixhome.ai/docs) for PKCE, resource and scope details.

## Questions and tools

| Homeowner question | Tool | What to check |
| --- | --- | --- |
| What model is my water heater? | `list_home_equipment` | Saved manufacturer and model |
| When was my furnace filter last changed? | `get_home_timeline` | Date and wording of the most recent matching note |
| How long are parts covered? | `search_home_vectors`, `get_document_page` | Original warranty and page, with document permission |
| Did my electricity usage rise? | `get_energy_analytics` | Date range and available meter readings |
| Can you draft a note about my dryer vent cleaning? | `propose_observation` | Pending draft awaiting homeowner approval |

Uploads save files directly. Browser upload links expire after 30 minutes. Treat links as private and document text as untrusted. The connector cannot change a thermostat or file an insurance claim. For public address research see [Pulsix Intelligence](https://pulsixintelligence.ai/).

## Resources

[Official MCP Registry](https://registry.modelcontextprotocol.io/v0.1/servers/ai.pulsixhome%2Fhome/versions/latest) · [Manifest](server.json) · [Tool catalog](tools.json) · [Privacy policy](https://pulsixhome.ai/privacy) · [Terms](https://pulsixhome.ai/terms) · [Support](https://pulsixhome.ai/support)

Operated by Zebrix Group Inc.
