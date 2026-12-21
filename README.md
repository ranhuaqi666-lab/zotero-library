# Zotero 文献库同步 · 铝钢激光熔钎焊

本仓库是本地 Zotero 文献库（"My Library"，分类：铝钢激光熔钎焊）的 GitHub 镜像，只同步**元数据与研究笔记**，不含 PDF 附件（附件保留在本机 Zotero storage 中）。

## 内容

| 文件 | 说明 |
| --- | --- |
| `library.bib` | 完整 BibTeX 导出（101 条），含摘要、关键词（tags）以及 `annote` 字段中的详细研究笔记（焊接方法 / 主要结论 / 缺点 / 创新点） |
| `references.md` | APA 格式参考文献清单，便于在 GitHub 上直接浏览 |
| `sync-state.json` | 同步状态记录，用于下次增量同步 |

## 统计

- 条目总数：**101**（期刊论文 97 · 预印本/其他 2 · 学位论文 1 · 会议论文 1）
- 主题：铝/钢异种金属激光熔钎焊、界面金属间化合物（IMC）调控、高熵合金中间层、汽车轻量化连接技术等

## 同步方式

由 DeepSeek Harness（DSH）通过 Zotero MCP + git 生成与推送。
下次需要同步时，在 DSH 对话中说：**"同步 Zotero 文献到 GitHub"**，会按 `sync-state.json` 里的时间做增量更新并推送。

- 首次同步：2026-12-21
