# 🟡 Batch 02: Intermediate Core

> Tags, Graph View, Search, Templates, Core Plugins

---

## 📋 သင်ခန်းစာ အကြောင်းအရာ

ဒီ batch မှာ Obsidian ရဲ့ intermediate features များကို လေ့လာပါမည်:

1. [Tags System](#1-tags-system)
2. [Backlinks နှင့် Unlinked Mentions](#2-backlinks-နှင့်-unlinked-mentions)
3. [Graph View](#3-graph-view)
4. [Search နှင့် Quick Switcher](#4-search-နှင့်-quick-switcher)
5. [Templates](#5-templates)
6. [Core Plugins](#6-core-plugins)
7. [File Organization](#7-file-organization)

---

## 1. Tags System

**Tags** များသည် notes များကို categorize လုပ်ရန် အသုံးပြုပါသည်။

### Basic Tag

```markdown
#project
#knowledge-management
#todo
```

### Nested Tags

```markdown
#project/obsidian
#project/web-development
#reference/book/fiction
```

### Frontmatter Tags

```yaml
---
tags:
  - project
  - knowledge-management
  - important
---
```

### Tags Panel

- Right sidebar ရှိ Tags panel ဖြင့် tags များကို browse လုပ်နိုင်သည်
- Tag တစ်ခု click လျှင် ထို tag ပါသော notes အားလုံး ပြပေးသည်

---

## 2. Backlinks နှင့် Unlinked Mentions

### Backlinks

Note A က Note B ကို link လုပ်ထားပါက Note B ရဲ့ sidebar မှာ backlink အဖြစ် ပေါ်လာပါသည်။

```markdown
# Note A
ဒီ note ကနေ [[Note B]] ကို link လုပ်ထားတယ်။
```

Note B ရဲ့ sidebar → Backlinks section မှာ Note A ပေါ်လာပါမည်။

### Unlinked Mentions

Link မလုပ်ထားဘဲ note title ကို mention လုပ်ထားပါက "Unlinked mentions" အဖြစ် ပြပေးသည်။

```markdown
ဒီ note မှာ Note B ရဲ့ နာမည်ကို ထည့်ထားတယ်။
ဒါပေမယ့် [[]] မသုံးထားဘူး။
```

### Backlinks Inferred

Obsidian သည် note titles များကို automatically detect လုပ်ပြီး unlinked mentions အဖြစ် ပြပေးပါသည်။

---

## 3. Graph View

**Graph View** သည် သင့်ရဲ့ notes များရဲ့ relationships ကို interactive visual map အဖြစ် ပြပေးပါသည်။

### Global Graph

- Left sidebar ရှိ graph icon ကို click လုပ်ပါ
- Vault ထဲရှိ notes အားလုံးရဲ့ connections ကို ကြည့်ရှုနိုင်သည်

### Local Graph

- Note တစ်ခုဖွင့်ထားစဉ် `Ctrl/Cmd + G` ဖိပါ
- ထို note နှင့် ဆက်စပ်သော notes များကိုသာ ပြပေးသည်

### Graph Settings

- **Filters** — tags, folders, links ဖြင့် filter လုပ်နိုင်သည်
- **Display** — node size, color, arrow များ customize လုပ်နိုင်သည်
- **Groups** — tags သို့မဟုတ် folders အလိုက် group လုပ်နိုင်သည်

---

## 4. Search နှင့် Quick Switcher

### Search

- `Ctrl/Cmd + Shift + F` ဖြင့် global search ဖွင့်ပါ
- Full-text search, tag search, path search များ လုပ်နိုင်သည်
- Search operators များ အသုံးပြုနိုင်သည်:
  - `tag:#project` — tag ဖြင့် ရှာဖွေခြင်း
  - `path:Projects` — path ဖြင့် ရှာဖွေခြင်း
  - `file:README` — filename ဖြင့် ရှာဖွေခြင်း

### Quick Switcher

- `Ctrl/Cmd + O` ဖြင့် Quick Switcher ဖွင့်ပါ
- Note name ရိုက်ထည့်ရုံဖြင့် လျင်မြန်စွာ navigate လုပ်နိုင်သည်

---

## 5. Templates

**Templates** များသည် repeated note structures များအတွက် time-saving tool ဖြစ်ပါသည်။

### Template Folder သတ်မှတ်ခြင်း

Settings → Core plugins → Templates → Template folder location မှာ folder သတ်မှတ်ပါ။

### Template ဥပမာ

```markdown
---
tags: [daily]
date: {{date}}
time: {{time}}
---

# {{date}} Daily Note

## 📋 Tasks
- [ ] 

## 📝 Notes


## 💡 Ideas

```

### Template Insert

- `Ctrl/Cmd + T` ဖြင့် template ထည့်နိုင်သည်
- သို့မဟုတ် Command Palette → "Insert template"

---

## 6. Core Plugins

Obsidian မှာ built-in core plugins များ ပါဝင်ပါသည်:

### File Explorer
- Files နှင့် folders များကို browse လုပ်ခြင်း

### Search
- Full-text search functionality

### Graph View
- Visual knowledge graph

### Backlinks
- Bidirectional linking support

### Outline
- Note ရဲ့ headings များကို outline အဖြစ် ပြခြင်း

### Daily Notes
- နေ့စဉ် note အလိုအလျောက် ဖန်တီးပေးခြင်း

### Templates
- Note templates ထည့်သွင်းပေးခြင်း

### Canvas
- Infinite canvas for brainstorming

### Command Palette
- Commands များကို ရှာဖွေ run လုပ်ခြင်း

---

## 7. File Organization

### Folder Structure ဥပမာများ

#### By Type
```
Vault/
├── Notes/
├── Journals/
├── Projects/
├── References/
└── Attachments/
```

#### By Topic (PARA Method)
```
Vault/
├── Projects/      # Active projects
├── Areas/         # Ongoing responsibilities
├── Resources/     # Reference materials
└── Archives/      # Completed/inactive items
```

#### By Zettelkasten
```
Vault/
├── Fleeting/      # Quick capture notes
├── Literature/    # Book/article notes
├── Permanent/     # Evergreen notes
├── Projects/      # Project-specific
└── References/    # Source materials
```

---

## ✅ ဒီ Batch ကနေ ဘာတွေ သင်ယူခဲ့လဲ

- [x] Tags ဖြင့် notes များကို organize လုပ်နိုင်ခြင်း
- [x] Backlinks နှင့် unlinked mentions နားလည်ခြင်း
- [x] Graph View ဖြင့် knowledge connections ကြည့်ရှုနိုင်ခြင်း
- [x] Search နှင့် Quick Switcher အသုံးပြုနိုင်ခြင်း
- [x] Templates ဖြင့် note creation မြန်ဆန်စေခြင်း
- [x] Core plugins များကို သိရှိခြင်း

---

**⬅️ ယခင်:** [Beginner Foundations](../Batch-01-Beginner/README.md) | **➡️ နောက်ထပ်:** [Advanced Deep Dive](../Batch-03-Advanced/README.md)
