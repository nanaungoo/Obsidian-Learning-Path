# 🔴 Batch 03: Advanced Deep Dive

> Community Plugins, Dataview, Zettelkasten, Workflow Systems

---

## 📋 သင်ခန်းစာ အကြောင်းအရာ

ဒီ batch မှာ Obsidian ရဲ့ advanced features နှင့် workflows များကို လေ့လာပါမည်:

1. [Community Plugins](#1-community-plugins)
2. [Dataview Plugin](#2-dataview-plugin)
3. [Templater Plugin](#3-templater-plugin)
4. [Frontmatter & YAML](#4-frontmatter--yaml)
5. [Zettelkasten Method](#5-zettelkasten-method)
6. [Canvas Advanced](#6-canvas-advanced)
7. [Obsidian Sync & Publish](#7-obsidian-sync--publish)
8. [Advanced Workflows](#8-advanced-workflows)

---

## 1. Community Plugins

Community plugins များဖြင့် Obsidian ရဲ့ functionality ကို တိုးချဲ့နိုင်ပါသည်။

### Plugin Install လုပ်နည်း

1. Settings → Community plugins → Browse
2. Plugin နာမည် ရှာဖွေပါ
3. Install → Enable

### အကြံပြုထားသော Plugins များ

| Plugin | အသုံးပြုပုံ |
|:---|:---|
| **Dataview** | Dynamic queries နှင့် tables |
| **Templater** | Advanced templating system |
| **Calendar** | Daily notes calendar view |
| **Kanban** | Kanban board management |
| **Tasks** | Task management across vault |
| **Advanced Tables** | Markdown tables editing |
| **Excalidraw** | Drawing နှင့် diagramming |
| **Outliner** | List management enhancement |
| **Periodic Notes** | Daily/weekly/monthly notes |
| **Style Settings** | Theme customization |

---

## 2. Dataview Plugin

**Dataview** သည် Obsidian အတွက် dynamic query engine ဖြစ်ပါသည်။ Notes များထဲမှ data များကို query လုပ်ပြီး tables, lists, tasks, calendars များ ဖန်တီးနိုင်ပါသည်။

### Installation

Settings → Community plugins → Search "Dataview" → Install → Enable

### Basic Queries

#### Table Query

```dataview
TABLE file.ctime AS "Created", file.mtime AS "Modified"
FROM #project
SORT file.mtime DESC
```

#### List Query

```dataview
LIST
FROM #book
SORT file.name ASC
```

#### Task Query

```dataview
TASK
WHERE !completed
SORT file.mtime DESC
```

### Inline Queries

```markdown
There are `= length(this.file.tasks)` tasks in this note.
```

### DQL (Dataview Query Language)

```dataview
TABLE author, rating, status
FROM #book
WHERE rating >= 4
SORT rating DESC
LIMIT 10
```

### Dataview JS

```dataviewjs
dv.table(["File", "Tasks"], dv.pages("#project")
  .map(p => [p.file.link, p.file.tasks.length]))
```

---

## 3. Templater Plugin

**Templater** သည် Obsidian ရဲ့ built-in templates ထက် ပိုမို powerful templating system ဖြစ်ပါသည်။

### Installation

Settings → Community plugins → Search "Templater" → Install → Enable

### Template Syntax

```markdown
---
tags: [daily]
date: <% tp.date.now("YYYY-MM-DD") %>
time: <% tp.date.now("HH:mm") %>
---

# <% tp.date.now("YYYY-MM-DD") %> Daily Note

## Tasks
<% tp.file.cursor(1) %>

## Notes
<% tp.file.cursor(2) %>
```

### Built-in Functions

```markdown
<% tp.date.now("YYYY-MM-DD") %>      # Current date
<% tp.date.now("HH:mm") %>            # Current time
<% tp.file.title %>                    # File title
<% tp.file.cursor() %>                 # Cursor position
<% tp.system.prompt("Question") %>     # User input
<% tp.system.suggester(options) %>     # Selection list
```

### Auto Templates

- Folder အလိုက် template automatically apply လုပ်နိုင်သည်
- Templater settings → Folder templates မှာ သတ်မှတ်ပါ

---

## 4. Frontmatter & YAML

**Frontmatter** သည် note ရဲ့ metadata ကို သတ်မှတ်ပေးပါသည်။

### Basic Frontmatter

```yaml
---
title: My Note Title
tags: [project, important]
created: 2025-01-15
status: active
---
```

### Common Properties

```yaml
---
title: Note Title
aliases: [Alternative Name 1, Alternative Name 2]
tags: [tag1, tag2]
cssclass: custom-styling
created: 2025-01-15
updated: 2025-06-24
status: active/in-progress/done
priority: high/medium/low
---
```

### Properties Panel

Obsidian 1.4+ မှာ Properties panel ဖြင့် frontmatter ကို UI မှ edit လုပ်နိုင်ပါသည်။

---

## 5. Zettelkasten Method

**Zettelkasten** သည် personal knowledge management system တစ်ခုဖြစ်ပြီး Obsidian နှင့် အလွန်ကိုက်ညီပါသည်။

### Principles

1. **Atomic Notes** — Note တစ်ခုစီမှာ idea တစ်ခုတည်း
2. **Unique IDs** — Note တစ်ခုစီမှာ unique identifier
3. **Links** — Notes များကြား connections ဖန်တီးခြင်း
4. **No Hierarchy** — Folder hierarchy ထက် links ကို ဦးစားပေးခြင်း

### Implementation

#### Note Structure

```markdown
---
id: 20250115120000
tags: [zettelkasten, concept]
---

# Emergence

Emergence ဆိုတာ complex systems များမှာ simple rules များမှ unexpected patterns ပေါ်လာခြင်းဖြစ်ပါသည်။

## Related
- [[Systems Thinking]]
- [[Complexity Theory]]
- [[Self-Organization]]
```

#### MOC (Map of Content)

```markdown
---
tags: [MOC]
---

# Knowledge Management MOC

## Methods
- [[Zettelkasten Method]]
- [[PARA Method]]
- [[Building a Second Brain]]

## Tools
- [[Obsidian]]
- [[Notion]]
- [[Roam Research]]
```

---

## 6. Canvas Advanced

**Canvas** သည် Obsidian ရဲ့ infinite visual workspace ဖြစ်ပါသည်။

### Features

- 📝 Text cards
- 📄 Note embeds
- 🖼️ Image cards
- 🔗 Connections (arrows)
- 🎨 Color coding
- 📁 Grouping

### Use Cases

- Mind mapping
- Project planning
- Research organization
- Visual note-taking
- Concept diagrams

### Canvas Tips

1. `Ctrl/Cmd + N` — New card
2. `Ctrl/Cmd + Enter` — Edit selected card
3. Drag from card edge — Create connection
4. `Ctrl/Cmd + G` — Group selected cards

---

## 7. Obsidian Sync & Publish

### Obsidian Sync

- End-to-end encrypted sync
- Version history (1 year)
- Selective sync (choose which files to sync)
- Cross-device access
- Collaboration features

### Obsidian Publish

- Turn vault ကို website အဖြစ် publish လုပ်ခြင်း
- Custom domains
- Password protection
- SEO optimized
- Mobile-friendly

---

## 8. Advanced Workflows

### Daily Note Workflow

```markdown
---
tags: [daily]
date: {{date}}
---

# {{date}}

## 📋 Tasks
- [ ] Task 1
- [ ] Task 2

## 📝 Notes
Content here...

## 💡 Ideas
- Idea 1

## 🔗 Links
- Related: [[Weekly Review {{date:gggg}}-W{{date:ww}}]]
```

### Project Management

```markdown
---
tags: [project]
status: in-progress
deadline: 2025-12-31
---

# Project Name

## Overview
Project description...

## Tasks
- [x] Completed task
- [ ] Pending task

## Resources
- [[Related Note 1]]
- [[Related Note 2]]

## Log
- 2025-01-15: Started project
```

### Research Workflow

1. **Fleeting Notes** — Quick capture ideas
2. **Literature Notes** — Book/article summaries
3. **Permanent Notes** — Refined ideas
4. **MOC Notes** — Topic organization

---

## ✅ ဒီ Batch ကနေ ဘာတွေ သင်ယူခဲ့လဲ

- [x] Community plugins install နှင့် အသုံးပြုနိုင်ခြင်း
- [x] Dataview ဖြင့် dynamic queries ရေးနိုင်ခြင်း
- [x] Templater ဖြင့် advanced templates ဖန်တီးနိုင်ခြင်း
- [x] Frontmatter နှင့် YAML metadata နားလည်ခြင်း
- [x] Zettelkasten method ကို Obsidian မှာ implement လုပ်နိုင်ခြင်း
- [x] Canvas ကို advanced အသုံးပြုနိုင်ခြင်း
- [x] Sync နှင့် Publish features သိရှိခြင်း

---

**⬅️ ယခင်:** [Intermediate Core](../Batch-02-Intermediate/README.md)
