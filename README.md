# AppVibed plugin

Find interface components and finished web apps from [AppVibed](https://appvibed.com) without leaving your AI assistant. Works in Claude, Claude Code, Grok Build, Cursor and Gemini CLI.

## What it does

- **Components.** Search more than 200 React + Tailwind components in the shadcn registry format. Free ones come with their full source code and an install command. Pro ones need a paid plan on AppVibed, and the plugin tells you when that is the case.
- **Apps.** Search, read and compare finished web apps sold with their full source code: CRM, booking, courses, marketplaces, help desk and more. You get the price, the licence and a live demo link.
- **Buying.** The plugin can give you a checkout page to review and pay yourself. It never charges you.

Try:

- "Find a free animated hero on AppVibed and add it to my home page."
- "Compare two booking apps on AppVibed that I could resell to a client."

## What it runs and connects to

The plugin holds two skills and one connection: the AppVibed server at `https://appvibed.com/mcp/shop`. It runs no script and installs nothing by itself. No account or key is needed.

When a tool is used, the server receives the words searched for or the name of the component or app asked for. It does not receive your files or your conversation. AppVibed counts how often each component is opened, without tying it to you.

- Privacy policy: https://appvibed.com/privacy
- Terms: https://appvibed.com/terms
- Support: support@appvibed.com or https://appvibed.com/contact

## Install

| Assistant | How |
| --- | --- |
| Claude Code | `/plugin install appvibed --marketplace AppVibed/plugins` |
| Gemini CLI | `gemini extensions install https://github.com/AppVibed/plugins` |
| Any MCP app | Add `https://appvibed.com/mcp/shop` as a remote server (Streamable HTTP, no sign-in) |

To let an agent buy within limits you set, see [appvibed.com/for-agents](https://appvibed.com/for-agents).

## Licence

The files in this repository are under the MIT licence. The components and apps you find through it follow the [AppVibed licence](https://appvibed.com/license).
