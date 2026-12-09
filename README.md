# 📝 Markdown & GitHub Flavored Markdown (GFM) Cheat Sheet

A visual, side-by-side guide to writing clean documentation on GitHub. Copy the syntax on the left to get the result on the right.

---

## 1. Headings

| Markdown Syntax | Rendered Output |
| :--- | :--- |
| `# Heading 1` | <h1>Heading 1</h1> |
| `## Heading 2` | <h2>Heading 2</h2> |
| `### Heading 3` | <h3>Heading 3</h3> |
| `#### Heading 4` | <h4>Heading 4</h4> |
| `##### Heading 5` | <h5>Heading 5</h5> |
| `###### Heading 6` | <h6>Heading 6</h6> |

---

## 2. Text Formatting

| Markdown Syntax | Rendered Output |
| :--- | :--- |
| `**Bold text**` or `__Bold text__` | **Bold text** |
| `*Italic text*` or `_Italic text_` | *Italic text* |
| `***Bold and italic***` | ***Bold and italic*** |
| `~~Strikethrough~~` | ~~Strikethrough~~ |
| `` `Inline code` `` | `Inline code` |
| `X<sup>2</sup>` *(Superscript)* | X<sup>2</sup> |
| `H<sub>2</sub>O` *(Subscript)* | H<sub>2</sub>O |
| `First line  ` *(2 trailing spaces)*<br>`Second line` | First line<br>Second line |
| `First line\` *(backslash)*<br>`Second line` | First line<br>Second line |

> **Note:** `X^2^`, `H~2~O`, and `==highlight==` are not supported in standard GitHub Markdown. Use `<sup>` and `<sub>` HTML tags instead.

---

## 3. Lists

| Type | Markdown Syntax | Rendered Output |
| :--- | :--- | :--- |
| **Ordered List** | <pre>1. First item<br>2. Second item<br>3. Third item</pre> | 1. First item<br>2. Second item<br>3. Third item |
| **Unordered List** | <pre>- Main item<br>  - Nested item<br>- Another item</pre> | <ul><li>Main item<ul><li>Nested item</li></ul></li><li>Another item</li></ul> |
| **Task List** | <pre>- [x] Completed task<br>- [ ] Pending task</pre> | ☑️ Completed task<br>⬜ Pending task |

---

## 4. Links & Images

| Type | Markdown Syntax | Rendered Output |
| :--- | :--- | :--- |
| **Auto Link** | `<https://github.com>` | <https://github.com> |
| **Named Link** | `[Visit GitHub](https://github.com)` | [Visit GitHub](https://github.com) |
| **Image** | `![GitHub Logo](https://github.githubassets.com/favicons/favicon.png)` | ![GitHub Logo](https://github.githubassets.com/favicons/favicon.png) |
| **Clickable Image** | `[![GitHub](https://github.githubassets.com/favicons/favicon.png)](https://github.com)` | [![GitHub](https://github.githubassets.com/favicons/favicon.png)](https://github.com) |

---
