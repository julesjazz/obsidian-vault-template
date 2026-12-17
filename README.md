---
aliases:
index:
created: 2026-12-15 12:30
modified: 2026-12-16 10:00
type:
context:
tags: []
---

> This is my opinionated baseline Obsidian setup. It is refined from a lot of practice and intended to maximize creating and linking notes while keeping an eye on security and sticking to content as user-created flat files. I would advise keeping plugin use to a minimum. And when importing files, review each file and put any bulk imports into a dedicated directory in root or within `/vault`. For sync, I would advise either the premium E2E encrypted obsidian sync or a secure private git repo with the git plugin.

%% agent generated %%
# Vault template setup
Settings, plugins, and folder layout only. No notes are included.

## 1. Open the vault
- Copy this folder to where you keep your vaults and rename it if you like.
- Optional: delete `.obsidian/workspace.json` (saved tab layout only).
- Obsidian → **Open folder as vault** → pick this folder.

## 2. Turn on community plugins
- When prompted, choose **Trust author and enable plugins**. If you miss the prompt, go to Settings → Community plugins → **Turn on community plugins**.
- Plugin code is not included, only their settings. Go to Settings → Community plugins → **Browse** and install each one: Templater, Linter, Calendar, Excalidraw, Natural Language Dates, Paste URL into selection, Advanced Tables, Tag Wrangler, Mermaid Tools, Easy Symbols, HTML Reader. Each turns on after install and picks up this template's settings.
- Credits and source links: `.claude/CREDITS.md`.

## 3. Turn on Templater for new notes (each computer)
This setting is saved per device, not in the vault, so it has to be turned on for every new computer.
- Settings → Templater → **Trigger Templater on new file creation** → on.
- Without it, new notes won't get the header from `assets/templates/tplt_header.md`.

## 4. Linter: check before importing existing notes
Linter fills `created` and `modified` from the **file system**. Copying or syncing notes to a new computer resets those file dates, so the first time an imported note is edited, its `created` date is overwritten.
- To keep dates already in your notes: Settings → Linter → YAML → YAML Timestamp → set **Date Created Source of Truth** to `frontmatter` before you import.
- Linter skips `assets` and `drawings`.

## 5. Optional
- **Font:** code uses CaskaydiaCove Nerd Font Mono and falls back to Menlo. On a Mac: `brew install --cask font-caskaydia-cove-nerd-font`.
- **Sync:** the core Sync plugin is on. It needs your own Obsidian Sync account, or you can switch it off.
- **Excalidraw:** shows release notes the first time it opens. AI features need your own API key.

# Layout
```sh
/assets       # templates, attachments, vault-wide settings
/documents    # imported PDFs and external docs
/drawings     # Excalidraw and canvas drawings
/journal      # daily notes
/MOCs         # maps of content
/vault        # processed notes
/z            # new notes land here first
Recents.base  # recently modified notes view
```

# Note header
```yaml
aliases:   # alternate titles
index:     # unix timestamp, unique note id
created:   # set on creation
modified:  # updated by Linter
type:      # optional sorting
context:   # optional sub-sorting
tags: []
```

# Tags
Folders show where a note is in processing (`z` → `vault`). Tags are how you find notes by topic, regardless of folder. Build your own tag set as you go: it becomes your navigation system.
- **Keep tags few and broad**, e.g. `linux`, `networking`, `python`. Too many tags get as hard to browse as no tags.
- **Two tags on one note are fine** when it spans topics, e.g. a network troubleshooting note tagged `linux` and `networking`.
- **Nest tags to subdivide a broad tag**, e.g. `linux/kernel` and `linux/storage`. The tag pane shows them as a tree you can expand.
- **Tags can also group notes for a purpose**, e.g. a tag for a project or for notes you're setting aside for now.
- **Put tags in the header** (`tags: [linux, networking]`) so they stay in one place and work in Bases and search.
- **Rename or merge tags freely.** Right-click a tag in the tag pane and use Tag Wrangler to rename it across all notes, so tags can change as your system grows.

## Browsing
- **Tag pane** (right sidebar): every tag with a note count. Click one to search for it.
- **MOCs** (`/MOCs`): jump pages of links for a topic. Start with an MOC per broad tag and fill it in as notes pile up.
- **Bases**: filter tables by `tags`, `type`, or `context`. `Recents.base` is an example to copy. Use `type` and `context` for sorting that doesn't need to be a tag.

# Calendar Plugin
The calendar opens as a tab in the right sidebar, next to backlinks and the outline, so it's easy to miss:
![[Pasted image 20261215122748.png]]
Drag the calendar icon to the bottom of the left sidebar, below the file list, to keep it visible:
![[Pasted image 20261215122805.png]]

# CSS snippets
Snippets in `.obsidian/snippets/` restyle the default theme, as examples of what CSS can change. Turn each on or off in Settings → Appearance → CSS snippets, edit them, or add your own.
- `heading-colors`: Dracula-style heading colors and sizes.
- `bold-color`: green bold text.
- `blockquote-header-color`: accent border and light background on blockquotes.
- `line-width`: wider default line width (900px). Change it for one note with `cssclasses: narrow`, `wide`, or `full` in the header.
- `pdf-export`: black headings and bold text in exported PDFs. Off by default.
