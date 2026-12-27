---
# 必填字段
title: '文章标题'
description: '一两句话的简介，显示在文章列表和分享卡片上。'
pubDate: 'December 27 2026'
category: '指南'                  # 只能填：随笔 / 学习记录 / 指南
tags: ['Agent', 'Agent评测']      # 1~3 个，只能填：Agent / Agent评测

# 可选字段（不需要就整行删掉）
# updatedDate: 'December 28 2026'
# heroImage: '/covers/chapters.svg'
# isDraft: false                  # true 时只在本地预览可见，构建时不发布
---

第一段是导语，会显示在文章列表的摘要中。把最重要的结论放在这里。

## 章节一：这样写会出现在右侧目录

每个 `##` 标题会自动生成一个编号章节，并出现在文章右侧的「章节目录」里。正文支持标准 Markdown 语法：

- 无序列表，支持 **粗体**、*斜体*、`行内代码` 和 [链接](https://docs.astro.build)
- 有序列表的第二项
- 任务列表也可以：- [x] 已完成

1. 第一步
2. 第二步

> 引用块适合放摘录、提示或旁注。

| 列一 | 列二 | 列三 |
| --- | --- | --- |
| 内容 | 内容 | 内容 |

代码块可以给文件名、高亮行号和语言标签：

```ts title="示例.ts" {2} showLineNumbers
function greet(name: string): string {
  return `你好，${name}`;
}
```

行内公式 $a^2 + b^2 = c^2$，以及独立成块的公式：

$$
E = mc^2
$$

图片（文件放在 `public/` 下，路径以 `/` 开头）：

![封面图示例](/covers/chapters.svg)

### 子标题

`###` 及更深的标题不会参与章节编号，适合放细小分区。

---

## 章节二：保存与检查

- 保存后本地开发服务器会自动刷新页面
- 运行 `vitest run`（或 `pnpm test`）检查分类、标签是否符合 `src/config/site.ts` 中的登记
- 运行 `astro build`（或 `pnpm build`）生成 `dist/` 静态站点

> 新增分类或标签时，必须先登记到 `src/config/site.ts` 的 `ARCHIVE_THEMES` / `ALLOWED_TAGS`，否则测试会报错。
