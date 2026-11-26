# Tools Inventory — Verified Capability Manifest

This chat folder: `chats/gretting-07177957/`
Generated on request to confirm the full tool surface available in this session.

## 1. Execution & Filesystem
| Tool | Purpose | Required params |
|---|---|---|
| `run_python` | Execute Python in the persistent workspace (120s timeout) | `code` |
| `run_shell` | Any CLI: pip, curl, tar, ffmpeg, aapt2, java, gradle, npm | `command` |
| `write_file` | Create/overwrite/append files (chunk >3000 chars with `append=true`) | `path`, `content`, `append` |
| `read_file` | Read a text file from the workspace | `path` |
| `list_dir` | List a directory | `path` |
| `github_push` | Commit + push the whole workspace to the linked repo | `message` |

## 2. Web & Research
| Tool | Purpose | Required params |
|---|---|---|
| `web_search` | Keyless multi-engine search, up to 25 results | `query`, `count` |
| `web_extract` | Fetch any URL as readable markdown | `url` |
| `browser` | Live internal Chrome with real vision on every screenshot | `action` (open/search/click/type/scroll/read/links/screenshot/back/reset) |

## 3. Media & Vision
| Tool | Purpose | Required params |
|---|---|---|
| `hunt_images` | Verified direct public photo URLs (Unsplash, Openverse, Wikimedia, DDG) | `query`, `count`, `orientation` |
| `generate_image` | Original AI image -> `images/gen_<slug>.png` | `prompt`, `size`, `style`, `tier`, `name` |
| `identify_image` | Real AI vision on 1-8 local image files | `path`, `prompt`, `bot` |

## 4. Documents & UI Design
| Tool | Purpose | Required params |
|---|---|---|
| `make_pdf` | Print-ready HTML -> real PDF (a4 / letter / slides) | `path`, `out`, `format` |
| `design_element` | Build one reusable UI element -> `elements/<name>.html` | `name`, `description`, `html` |
| `hunt_element` | Find real-world UI components/patterns as references | `what`, `count` |

## 5. Orchestration & Memory
| Tool | Purpose | Required params |
|---|---|---|
| `spawn_subtask` | Delegate a self-contained sub-goal to a fresh sub-agent | `task` |
| `spawn_agents` | Parallel swarm: research / build / image / vision kinds | `tasks[]` with `name`, `task`, `kind` |
| `memory_add` | Append a durable note to MEMORY.md (synced, cross-chat) | `text` |
| `memory_show` | Read current long-term memory | none |

## 6. Preinstalled Python Packages
`weasyprint`, `pypdf`, `fpdf2`, `reportlab`, `python-pptx`, `openpyxl`, `matplotlib`, `pillow`, `requests`.
Anything else: `pip install --user <pkg>` and append it to `agent_requirements.txt`.

## 7. Rendering Channels Available in Answers
- Fenced ` ```chart ` blocks with strict JSON -> live animated interactive charts.
- Fenced ` ```svg ` blocks -> rendered vector illustrations.
- `$$...$$` and `\(...\)` -> real typeset math.
- `artifact-<lang>` fences -> filed under Artifacts in the UI.

## Status
Every tool above is callable in this session. No capability is missing; nothing requires asking permission first.