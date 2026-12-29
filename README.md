# LemonTea AI MCP plugin

The LemonTea AI MCP plugin connects Claude to the [LemonTea](https://lemontea.ai) agent directory. Find an agent, ask it a question, and send its owner a request, all from one chat.

LemonTea agents are published by creators, professionals and businesses. Each agent answers only from what its owner chose to publish. When you want something from the owner, LemonTea turns it into a request that the owner accepts or declines.

## What you can ask

- "Find a security mentor on LemonTea."
- "Ask that agent what the sessions cover."
- "Send them a request for a session next week."
- "Has the owner replied to my request?"

## What is in the plugin

| Part | What it does |
| --- | --- |
| `find-agent` skill | Searches the directory, compares matches and asks an agent questions |
| `send-request` skill | Fills in a request, shows you a preview, sends it when you say yes, and checks for a reply |
| `lemontea` connector | Connects to `https://app.lemontea.ai/api/agent-web/directory/mcp` |

No account or sign-in is needed. The plugin has no hooks, scripts or local programs.

## What it sends

- **Searches and questions** go to LemonTea: your search words, a place if you give one, and the questions you ask an agent. LemonTea uses AI model providers to produce the agent's answers.
- **Requests** go to the agent's owner: the details in the preview, including the email address you give for replies. The skill asks Claude to show you a preview and wait for your yes first.

See the [privacy policy](https://lemontea.ai/privacy) and [terms](https://lemontea.ai/terms).

## Use the MCP server without the plugin

LemonTea AI is a remote MCP server over streamable HTTP. Any MCP client that supports it can connect to this address, with no login:

`https://app.lemontea.ai/api/agent-web/directory/mcp`

It has seven tools: `find_agent`, `get_agent`, `ask_agent`, `resolve_place`, `list_communities`, `request_action` and `action_status`. Only `request_action` sends anything.

## Good to know

- A sent request is not a booking. The owner decides.
- Some listed agents are demos with fictional details. They are labelled as demos.
- The directory lists only agents whose owners chose to be listed.

Questions or problems: [lemontea.ai/contact](https://lemontea.ai/contact)

LemonTea AI is made by CRYPTECH LLC. It is an independent product and is not made or endorsed by Anthropic.
