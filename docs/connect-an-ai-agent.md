# Make AI video from Claude Code or Codex on your own GPU

Last updated: 2026-12-30

Gearwa Local AI includes an MCP server. Once it is connected, you can ask Claude Code or Codex for "a 20-second café ad" and the agent plans the shots, makes them on your graphics card, looks at the results and fixes the weak ones.

The app and the connection are free. Your agent's own plan still applies.

## Connect it

1. Install [Gearwa Local AI](https://ai.gearwa.com/en/) and open it once.
2. Go to **Settings → Connect an AI agent**.
3. Press **Connect** next to your agent. The app writes the MCP settings for you.
4. Restart the agent if it was already open.
5. Ask for something: "Make a five-second video of a red panda eating an apple."

For an agent that isn't listed, use **Copy settings for other agents** and paste the result into its MCP settings.

## Agents it can set up

Claude Code, the Claude desktop app, Codex, VS Code (Copilot), Copilot CLI, Zed, Cline, OpenCode, Antigravity, Grok Build, Devin Desktop, Kiro, Qwen Code, Goose, LM Studio, Jan, Hermes Agent and OpenClaw.

## What the agent can do

| Task | Tools it uses |
| --- | --- |
| See what this PC can run | `status`, `list_models`, `estimate` |
| Make video and images | `generate`, `continue_video`, `make_storyboard` |
| Check its own work | `view_result`, `describe_result`, `check_continuity` |
| Add sound | `speak`, `make_sound`, `add_subtitles`, `dub_video` |
| Finish | `upscale`, `join_clips`, `assemble_project`, `export_edit_file` |

The server is named `gearwa-localai`. It runs on your PC over standard input and output. If the app is closed, the server opens it.

## Questions

### Does this work in Claude or ChatGPT on the web?

Not yet. The connection is for apps running on the same PC as Gearwa Local AI.

### Do I need an API key?

No. Models on your PC need no key.

### Can the agent install it for me?

Yes, with your approval. Give it this address: https://github.com/gearwa/gearwa-local-ai/blob/main/docs/install-with-an-ai-agent.md
