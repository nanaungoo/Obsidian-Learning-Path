# 🟢 Batch 01: Beginner Foundations

> Obsidian အခြေခံ — Vault, Markdown, Notes, Basic Linking

---

## 📋 သင်ခန်းစာ အကြောင်းအရာ

ဒီ batch မှာ Obsidian ရဲ့ အခြေခံ concepts များကို လေ့လာပါမည်:

1. [Obsidian Installation & Setup](#1-obsidian-installation--setup)
2. [Vault ဆိုတာ ဘာလဲ](#2-vault-ဆိုတာ-ဘာလဲ)
3. [Markdown Basics](#3-markdown-basics)
4. [Notes ဖန်တီးခြင်း](#4-notes-ဖန်တီးခြင်း)
5. [Internal Links (Wikilinks)](#5-internal-links-wikilinks)
6. [Basic Editing](#6-basic-editing)

---

## 1. Obsidian Installation & Setup

### Download နှင့် Install

1. [obsidian.md/download](https://obsidian.md/download) သို့ သွားပါ
2. သင့် Operating System (Windows, macOS, Linux) အတွက် download လုပ်ပါ
3. Install လုပ်ပြီး application ကို open လုပ်ပါ

### ပထမဆုံး Vault ဖန်တီးခြင်း

Obsidian ကို ပထမဆုံး ဖွင့်သောအခါ "Create new vault" ကို click လုပ်ပါ:

- **Vault name** — သင့် vault ရဲ့ နာမည် ထည့်ပါ
- **Location** — သင့် computer ပေါ်မှာ သိမ်းဆည်းလိုသော folder ရွေးပါ
- **Create** button ကို click လုပ်ပါ

---

## 2. Vault ဆိုတာ ဘာလဲ

**Vault** သည် Obsidian ရဲ့ အဓိက organizational unit ဖြစ်ပါသည်။ သင့်ရဲ့ notes, attachments, နှင့် settings အားလုံးကို သိမ်းဆည်းထားသော folder တစ်ခု ဖြစ်ပါသည်။

### Vault ရဲ့ လက္ခဏာများ

- 📁 သာမန် folder တစ်ခုဖြစ်ပြီး `.obsidian` hidden folder ပါဝင်သည်
- 📄 Notes များကို `.md` (Markdown) files အဖြစ် သိမ်းဆည်းသည်
- 🖼️ Images နှင့် attachments များကို folder ထဲမှာ သိမ်းဆည်းသည်
- ⚙️ `.obsidian` folder ထဲမှာ settings, themes, plugins data များ ပါဝင်သည်

### Vault Structure ဥပမာ

```
MyVault/
├── .obsidian/           # Settings (auto-generated)
├── Attachments/         # Images, PDFs, etc.
├── Daily Notes/         # Daily journal entries
├── Projects/            # Project-related notes
├── References/          # Reference materials
└── Templates/           # Note templates
```

---

## 3. Markdown Basics

Obsidian သည် **Markdown** ကို formatting language အဖြစ် အသုံးပြုပါသည်။

### Basic Formatting

```markdown
# Heading 1
## Heading 2
### Heading 3

**Bold text**
*Italic text*
~~Strikethrough~~

- Bullet list item
- Another item

1. Numbered list
2. Second item

> Blockquote

`inline code`

```
code block
```
```

### Links

```markdown
[Link text](https://example.com)
[Internal link](./path/to/note.md)
```

### Images

```markdown
![Alt text](image.png)
![Alt text](./Attachments/image.png)
```

---

## 4. Notes ဖန်တီးခြင်း

### နည်းလမ်း ၁: Left Sidebar

- ဘယ်ဘက် sidebar ရှိ "New note" icon ကို click လုပ်ပါ

### နည်းလမ်း ၂: Keyboard Shortcut

- `Ctrl/Cmd + N` ဖိပါ

### နည်းလမ်း ၃: Quick Switcher

- `Ctrl/Cmd + O` ဖိပြီး note name ရိုက်ထည့်ပါ

### Note Title

- Note ရဲ့ title သည် filename ဖြစ်ပါသည်
- Characters အထူးများကို ရှောင်ကြဉ်ပါ: `/ \ : * ? " < > |`

---

## 5. Internal Links (Wikilinks)

Obsidian ရဲ့ အဓိက feature တစ်ခုမှာ **Wikilinks** ဖြစ်ပါသည်။

### Basic Wikilink

```markdown
[[Note Title]]
```

ဒါက "Note Title" ဟု အမည်ရသော note သို့ link ဖန်တီးပေးပါသည်။

### Display Text ပြောင်းခြင်း

```markdown
[[Note Title|Custom Display Text]]
```

### Heading Link

```markdown
[[Note Title#Heading Name]]
```

### Block Reference

```markdown
[[Note Title#^block-id]]
```

---

## 6. Basic Editing

### Command Palette

- `Ctrl/Cmd + P` ဖြင့် Command Palette ကို ဖွင့်ပါ
- Commands များကို ရှာဖွေ run လုပ်နိုင်ပါသည်

### Edit Mode vs Reading Mode

- **Edit Mode** — Markdown source code ကို တိုက်ရိုက် ပြင်ဆင်နိုင်သည်
- **Reading Mode** — Formatted output ကို ကြည့်ရှုနိုင်သည်
- `Ctrl/Cmd + E` ဖြင့် toggle လုပ်နိုင်သည်

### File Explorer

- ဘယ်ဘက် sidebar ရှိ file explorer ဖြင့် files များကို browse လုပ်နိုင်သည်
- Folders များ ဖန်တီးပြီး notes များကို organize လုပ်နိုင်သည်

---

## ✅ ဒီ Batch ကနေ ဘာတွေ သင်ယူခဲ့လဲ

- [x] Obsidian ကို install နှင့် setup လုပ်နိုင်ခြင်း
- [x] Vault ဆိုတာ ဘာလဲ နားလည်ခြင်း
- [x] Markdown basics များ သိရှိခြင်း
- [x] Notes ဖန်တီးပြီး edit လုပ်နိုင်ခြင်း
- [x] Wikilinks ဖြင့် internal linking လုပ်နိုင်ခြင်း

---

**➡️ နောက်ထပ်:** [Intermediate Core](../Batch-02-Intermediate/README.md) သို့ ဆက်လက်လေ့လာပါ
