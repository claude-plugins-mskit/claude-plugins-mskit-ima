# claude-plugins-mskit-ima

IMA OpenAPI 插件，包含两个一级技能：

| 技能 | 目录 | 职责 |
| --- | --- | --- |
| `mskit-ima-notes` | `skills/mskit-ima-notes/` | 笔记：搜索、浏览、读取、新建、追加、插入图片 |
| `mskit-ima-knowledge-base` | `skills/mskit-ima-knowledge-base/` | 知识库：上传文件、添加网页、关联笔记、浏览/搜索、查看原文 |

两个技能各自独立自包含（`SKILL.md` + `ima_api.cjs` + `meta.json` + `references/` + `scripts/`），可单独分发；
凭证统一从工作台 MCP `mskit-mcp-server` 的 AppData 键 `ima-settings` 读取（见 `.mcp.json`）。
