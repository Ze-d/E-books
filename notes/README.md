# notes — 读书讨论笔记

按书组织的 Markdown 笔记。粒度：**每本书一个文件**，文件名 = 书名。

| 书 | 分类目录 | 笔记 |
|---|---|---|
| 掌控习惯（Atomic Habits） | `5-Economics-and-Efficiency/` | [掌控习惯.md](掌控习惯.md) — 第 1 章「复利」类比的模型批判 |
| 掌控习惯（Atomic Habits） | `5-Economics-and-Efficiency/` | [掌控习惯-第2章-身份认同的实证支撑.md](掌控习惯-第2章-身份认同的实证支撑.md) — 第 2 章「身份认同」的理论与实证补充 |

## 命名约定

- 文件名用中文书名，与仓库中书籍文件名保持一致，便于检索。
- 每篇笔记开头带 YAML frontmatter：`title` / `author` / `book_file`（工作区内路径）/ `discussion_date` / `tags`。
- 外部事实引用走文末 `## Sources` 区块，编号与来源一一对应；书内引文标注章节号。
- 未定论、待查证的内容统一放在文末「待验证的问题」清单。

## 同一本书的多篇笔记

一本书记多个专题时，文件名加章节前缀（如 `掌控习惯-第2章-*.md`），并通过 frontmatter 的 `parent_note` 字段互链，便于在 Obsidian 中用 `[[掌控习惯]]` 跳转到主笔记。

