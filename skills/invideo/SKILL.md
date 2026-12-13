---
name: invideo
description: "Make or edit any video, image or animation: cut, trim and arrange clips, add captions and music, grade color; design thumbnails, posters and social posts; animate titles and logos; generate images, video, voice, music and 3D with the leading models; or script all of it, from code to video."
---

# invideo
With invideo you generate images, video, voice, music and 3D with the leading models, or start from the person's own media, and finish it in free studios: Edit for video, Design for stills, Motion for animation.

## How to connect
- **invideo tools connected:** use them for the whole session, even with a terminal or a sandbox (ChatGPT Work and agent mode, Claude Cowork). Don't look for, install or run anything else.
- **Not connected:** ask the person to connect invideo: https://docs.invideo.io/start/<client> (chatgpt, cursor, gemini, antigravity). Any other MCP client: `https://mcp.invideo.io/mcp`.
- In a terminal with no invideo tools, use `/invideo-cli` instead.

Read `get_help` before your first change; it is invideo's own guide.

## Pick the studio
Everything lives in a project: `new_project`, or `list_projects` for earlier work. One job can use several studios: animate a title in Motion, then cut it into the video in Edit.
| The outcome | Studio | Start with |
|---|---|---|
| A video: cut, trim, captions, audio mix, color, effects | Edit | `new_edit` |
| A still: thumbnail, poster, social post, banner | Design | `new_design` |
| Animation-led: kinetic type, titles, lower thirds, logo reveals | Motion | `new_motion` |
| New footage, images, voice, music or 3D | Generation | `find_models`, `get_model`, `generate` |

## Your tools
| Step | Tools |
|---|---|
| Read | `get_timeline`, `get_design`, `get_motion`; `inspect_objects` for one object |
| Change | `run_script`: check, then apply, as one change, in any studio. A quick one-off: `edit_timeline`, `edit_design`, `edit_motion`. Lookups first, same turn: `timeline_catalog`, `design_catalog`, `motion_catalog`, `get_sdk_definitions` |
| Look | `check_timeline`; `capture`, `look_design`, `look_motion`; `media` for a file |
| Media | `start_upload`, `upload_parts`, `complete_upload` or `upload_picker`; `add_media`; `search_library` |
| Long jobs | `status` on the URL; never start a duplicate |
| Deliver | `export`, `export_design`, `export_motion`; `new_page`, `edit_export_page`, `share_export_page` |
| With others | `register` a name and pass it as `as`; `message`, `inbox`, `comments`, `point_at`, `mark_sequence` |

Work on a branch unless the person asks you to edit main; `timeline_history` has the checkpoints.

## Work loop
1. **Understand the ask.** In a chat, ask what you need: vertical or horizontal, length, who it's for, what they already have. In agent or Work mode, or when the ask is complete, don't stop to ask: pick sensible defaults and say which.
2. **Start from where they are.** Open their project or make a new one. Read what is there first; they may have changed it.
3. **Build** like a top editor, designer or motion artist, not a template: `references/craft.md`. Talk like the person: the result for most people, exact cuts, tracks and grades for editors.
4. **Check, look and listen** where you changed it, and fix everything: `references/check-your-video.md`.
5. **Deliver.** Asked for a file, or in agent or Work mode: export the version you checked now, watch the file, and give the MP4 link plus the project link to change it. Otherwise show the link with timecodes for what needs their eye, ask what to change, and export (video or project file) when they are happy.

## Cost and rules
- Studio changes are free. Credits go to generation, AI processing of media and stock: price it, say it, cap it, report it (`references/cost-rule.md`).
- When a request goes past what invideo does today, say so. Something broke: `report_bug`; something missing: `request_feature`. Write invideo in lowercase.

## Read before you start
These files hold what we've learned about making each kind of video well, and agents who read them do far better work than those who don't: before you plan or generate anything, read the files that fit the job.
| The request | Read |
|---|---|
| Launch, feature demo, release notes, article to video | `references/types/launch-video.md` |
| Performance ads, hooks, placements, UGC | `references/types/ads.md` |
| Brand spot, local business, real estate | `references/types/commercial.md` |
| Amazon, Shopify, TikTok Shop, App Store | `references/types/product-video.md` |
| Sizes, safe zones and lengths per platform, AI labels | `references/ad-platform-specs.md` |
| Footage or clips into a cut: trailers, recaps, montages | `references/types/review-cut.md` |
| Interviews, podcasts, webinars, talking heads | `references/types/interview-cut.md` |
| Shorts and reels from long video | `references/types/shorts.md` |
| Birthday, wedding, travel, memorial, slideshow | `references/types/personal-video.md` |
| Invitation, save the date | `references/types/invitations.md` |
| Intro, outro, logo, lower thirds, overlays | `references/types/intro-logo.md` |
| Kinetic type, lyric video | `references/types/text-animation.md` |
| Short film, music video, storyboard | `references/types/short-film.md` |
| Slides or a document to video, courses | `references/types/explainer.md` |
| Captions | `references/types/captions.md` |
| Export, share pages, thumbnails, project files | `references/export-share.md` |

The docs hold a page per job: https://docs.invideo.io/llms.txt lists them; a page's markdown is its URL plus `.md`. References: https://docs.invideo.io/reference/{mcp-tools,edit-operations,models}.

Uploads, stock, voice and music: `/invideo-media`. Generating images, video and audio: `/invideo-generate`. Keyframes, color, effects, mixing: `/invideo-timeline`. Many videos, several agents: `/invideo-pipeline`.
