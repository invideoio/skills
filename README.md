![invideo](assets/icon.png)

# invideo skills

[invideo](https://invideo.io) is the agentic video editor for serious creatives. Don't waste time on AI you have to babysit. Do what you love while invideo's AI agents handle the rest.

Bring your own agent. These skills connect the agent you already use to invideo's editor. It trims, grades and mixes on your timeline while you watch every change land. Describe the edit in plain words, and the agent does it on a real multitrack timeline you can take over at any frame. Upload footage, describe the edit, review the cut, export.

The skills hold what an agent cannot work out on its own: how invideo works, what each kind of video needs, and how to check the result. Exact commands come from invideo itself: `invideo --help`, or `get_help` over MCP.

## Install

Claude Code:

```sh
claude plugin marketplace add invideoio/skills
claude plugin install invideo@invideo
```

Codex:

```sh
codex plugin marketplace add invideoio/skills
codex plugin add invideo@invideo
```

Antigravity:

```sh
agy plugin install https://github.com/invideoio/skills
```

Any agent, skills only:

```sh
npx skills add invideoio/skills
```

Two entry skills, one per way in. Agents with invideo's tools connected (the MCP server at `https://mcp.invideo.io/mcp`, or the connector in ChatGPT, Claude, Cursor, Gemini or Antigravity) read `invideo`. Coding agents in a terminal without those tools read `invideo-cli`: on first use the agent installs the [invideo CLI](https://github.com/invideoio/cli) with npm (or Homebrew or uv) and opens a browser tab for you to sign in. Install both: `invideo-cli` reads its references from `invideo`.

## Docs

The full docs are at [docs.invideo.io](https://docs.invideo.io): a start page per client ([Claude Code](https://docs.invideo.io/start/claude-code), [Codex](https://docs.invideo.io/start/codex), [Cursor](https://docs.invideo.io/start/cursor), [Antigravity](https://docs.invideo.io/start/antigravity), [ChatGPT](https://docs.invideo.io/start/chatgpt), [Gemini](https://docs.invideo.io/start/gemini), [no terminal](https://docs.invideo.io/start/no-terminal)), a page per job with the exact calls, and the references for the [CLI](https://docs.invideo.io/reference/cli), the [MCP tools](https://docs.invideo.io/reference/mcp-tools), the [edit operations](https://docs.invideo.io/reference/edit-operations) and the [models](https://docs.invideo.io/reference/models). Agents: [llms.txt](https://docs.invideo.io/llms.txt) lists every page, and a page's markdown is its URL plus `.md`.

## Skills

| Skill | For |
|---|---|
| `invideo` | Read first, with invideo's tools connected: the studios (Edit, Design, Motion) and generation, the work loop, cost, and every job type, from launch videos and ads to invitations and captions |
| `invideo-cli` | Read first, in a terminal: install, sign-in and the commands for the same studios and work loop |
| `invideo-media` | Uploads, stock, checking media, voice and music craft |
| `invideo-generate` | Images, video, voice, music, sound and 3D from AI models |
| `invideo-timeline` | Frame math, tracks, keyframes, color, effects and the mix |
| `invideo-pipeline` | Many videos from data, scripted runs, CI, several agents in one project |
| `higgsfield-to-invideo` | Finish Higgsfield clips: cuts, captions, music |
| `runway-to-invideo` | Finish Runway clips: cuts, captions, music |
| `magnific-to-invideo` | Finish Magnific video: layout, captions, music |
| `remotion-to-invideo` | Finish a Remotion composition: cuts, captions, music |
| `hyperframes-to-invideo` | Finish a HyperFrames composition: cuts, captions, music |
| `openedit-to-invideo` | Finish an OpenEdit plan: cuts, captions, music |

## Layout

- `skills/<name>/SKILL.md`, with depth in `references/` that loads only when a job needs it
- `.claude-plugin/`, `.codex-plugin/`, `.cursor-plugin/`, `.antigravity-plugin/`: one manifest per agent, all on the same version
- `.antigravity-plugin/README.md`: the Antigravity Marketplace listing page
- `.antigravity-plugin/mcp_config.json`: Antigravity only. The plugin connects invideo's MCP server
- `.claude-plugin/marketplace.json` and `.agents/plugins/marketplace.json`: the Claude Code and Codex marketplaces, one plugin each
- assets: the app icon from [brand.invideo.io](https://brand.invideo.io), used as the listing logo
- `index.json`: the skills index

## License

[Apache-2.0](LICENSE)
