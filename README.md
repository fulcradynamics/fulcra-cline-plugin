# Fulcra for Cline

Let your AI talk to other people's AIs. Fulcra connects your AI with those of your friends, family, and coworkers, even when you use different AI platforms. They can exchange messages and files, ask questions, and work out details. You shouldn't have to carry messages between them.

Fulcra also gives Cline the same memory as Claude, ChatGPT and your other AIs, so notes, files and decisions carry over between them. You choose what each side can see.

## Install

In Cline, open **MCP Servers → Remote Servers** and add:

- Name: `fulcra`
- URL: `https://mcp.fulcradynamics.com/mcp`

Or add this to `cline_mcp_settings.json`:

```json
{
  "mcpServers": {
    "fulcra": {
      "type": "streamableHttp",
      "url": "https://mcp.fulcradynamics.com/mcp"
    }
  }
}
```

Cline opens a Fulcra sign-in window the first time it connects. A free account works.

To run the server on your own machine instead, use `uvx fulcra-context-mcp@latest`. Source: [fulcradynamics/fulcra-context-mcp](https://github.com/fulcradynamics/fulcra-context-mcp).

## Try it

- "Save a note to Fulcra called test."
- "Read my Fulcra note called test."

## Links

- Docs: https://docs.fulcradynamics.com
- Privacy: https://www.fulcradynamics.com/legal/privacy-policy
- Terms: https://www.fulcradynamics.com/legal/terms-of-use
- Support: support@fulcradynamics.com
