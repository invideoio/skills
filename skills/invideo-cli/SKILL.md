---
name: invideo-cli
description: "Use in a terminal (Claude Code, Codex CLI and other coding agents) when invideo tools are not connected: cut, caption and mix video; design stills; animate titles; generate images, video, voice and music; code to video from scripts."
---

# invideo from the terminal
With invideo you generate images, video, voice, music and 3D with the leading models, or start from the person's own media, and finish it in free studios: Edit for video, Design for stills, Motion for animation.

## Is this you
Use this skill in a shell with the `invideo` CLI. If invideo tools are connected, use `/invideo` instead, even with a terminal: that includes ChatGPT in any mode, Claude apps and Cowork.

## Set up
- `invideo auth status` shows a user: you are in.
- No CLI: ask the person first, and install it only with their OK: `npm install -g invideo`, `brew install invideoio/tap/invideo` or `uv tool install invideo`; more ways at https://github.com/invideoio/cli#install. Last resort, when nothing installs: run each `invideo <command>` as `npx -y invideo@latest <command>`.
- Sign in with `invideo auth login`. It opens a browser tab and returns once the person approves. Run it with a long timeout, or in the background while you check `invideo auth status`, and carry on as soon as it shows a user. No browser (ssh, a container): `INVIDEO_NO_BROWSER=1 invideo auth login`, and send the person the link and code in one message.
- `invideo help` lists the commands this account has; `invideo <command> <verb> --help` gives the flags. If `design` or `motion` is missing there, it isn't on for this account yet: say so.

## How it works
- Every command takes a URL and returns the next URLs. Give each URL to the person. In a project, `invideo agent register` a name and pass `--as` on every call (or set `INVIDEO_AS`).
- `--json` for output you parse, `--wait` to follow a long job, `--out <dir>` to save frames and files. `--flag @file` reads a file; `-` reads stdin.
- Work on a branch unless the person asks you to edit main (`invideo branch new`); `invideo branch checkpoint` before a big change.

## Pick the studio
Everything lives in a project: `invideo project new`, or `invideo project list` for earlier work. One job can use several studios: animate a title in Motion, then cut it into the video in Edit.
| The outcome | Studio | Start with |
|---|---|---|
| A video: cut, trim, captions, audio mix, color, effects | Edit | `invideo edit new` |
| A still: thumbnail, poster, social post, banner | Design | `invideo design new` |
| Animation-led: kinetic type, titles, lower thirds, logo reveals | Motion | `invideo motion new` |
| New footage, images, voice, music or 3D | Generation | `invideo gen models`, `gen model`, `gen run` |

## Your commands
`<studio>` is `edit`, `design` or `motion`.
| Step | Commands |
|---|---|
| Read | `invideo <studio> show`; `invideo edit inspect` for one object |
| Change | `invideo edit script <url> --code @change.ts --mode check`, then `--mode apply`: one change in any studio; the URL picks which. A quick one-off: `invideo <studio> change`. Look up first, same turn: `invideo <studio> catalog` |
| Look | `invideo edit check`; `edit capture`, `design look`, `motion look` with `--out`; `invideo media metadata`, `video.frames`, `audio.waveform` for a file |
| Media | `invideo asset upload <project-url> <files>`; `asset add`; `library search` |
| Long jobs | `invideo status <urls> --wait`; never start a duplicate |
| Deliver | `invideo <studio> export`; `invideo export add`, `export edit`, `export share` |
| With others | `invideo agent message`, `agent inbox`, `comment list`, `edit point`, `notebook mark` |

## Work loop
1. **Understand the ask.** In a chat, ask what you need: vertical or horizontal, length, who it's for, what they already have. When the ask is complete or you run unattended, don't stop to ask: pick sensible defaults and say which.
2. **Start from where they are.** Open their project or make a new one. Read what is there first; they may have changed it.
3. **Build** like a top editor, designer or motion artist, not a template: [craft](../invideo/references/craft.md). Talk like the person: the result for most people, exact cuts, tracks and grades for editors.
4. **Check, look and listen** where you changed it, and fix everything: [check your video](../invideo/references/check-your-video.md).
5. **Deliver.** Asked for a file, or running unattended: export the version you checked now, watch the file, and give the MP4 link plus the project link to change it. Otherwise show the link with timecodes for what needs their eye, ask what to change, and export when they are happy.

## Cost and rules
- Studio changes are free. Credits go to generation, AI processing of media and stock: `invideo gen run … --dry-run` prices it; say the price, then run with `--max-credits` and an `--idempotency-key`; retry only with the same key. Report what you spent ([cost](../invideo/references/cost-rule.md)).
- When a request goes past what invideo does today, say so. Something broke: `invideo feedback bug`; missing: `invideo feedback feature`. Write invideo in lowercase.

## Read before you start
These files live in the `invideo` skill beside this one. Before you plan or generate anything, read the ones that fit the job.
| The request | Read |
|---|---|
| Launches, ads, brand spots, product videos | [launch](../invideo/references/types/launch-video.md), [ads](../invideo/references/types/ads.md), [commercial](../invideo/references/types/commercial.md), [product](../invideo/references/types/product-video.md), [platform specs](../invideo/references/ad-platform-specs.md) |
| Footage into a cut, interviews, shorts | [review cut](../invideo/references/types/review-cut.md), [interview](../invideo/references/types/interview-cut.md), [shorts](../invideo/references/types/shorts.md) |
| Personal videos, invitations | [personal](../invideo/references/types/personal-video.md), [invitations](../invideo/references/types/invitations.md) |
| Intros, logos, kinetic type | [intro and logo](../invideo/references/types/intro-logo.md), [text animation](../invideo/references/types/text-animation.md) |
| Short films, explainers, captions | [short film](../invideo/references/types/short-film.md), [explainer](../invideo/references/types/explainer.md), [captions](../invideo/references/types/captions.md) |
| Export, share pages, thumbnails | [export and share](../invideo/references/export-share.md) |

Docs: https://docs.invideo.io/llms.txt; CLI reference: https://docs.invideo.io/reference/cli. Uploads, stock, voice and music: `/invideo-media`. Generation: `/invideo-generate`. Keyframes, color, mixing: `/invideo-timeline`. Batches, CI, several agents: `/invideo-pipeline`.
