# 文学点检锤 · Literary Tap Hammer

> 敲一敲，听声音，判断里面有没有裂纹。

**文学点检锤**（Literary Tap Hammer）是一套给小说做文学评点的判据与流程，也是一份可以直接给 AI agent 使用的 skill。

- **四层判据**：技术层 / 内容层 / 语言层 / 价值层
- **三遍阅读法**：共情读 → 法证读 → 合并
- **六步流程**：冻结直觉 → 描述 → 对撞 → 判据 → 力度 → 压缩
- **力度三档**：致命 / 病灶 / 偏好
- **评分机制（可选）**：九项 0–10 分

## 文件

| 文件 | 说明 |
|---|---|
| [文学点检锤-v1.0.0（公开版）.md](文学点检锤-v1.0.0（公开版）.md) | 规范正文（v1.0.0） |
| [SKILL.md](SKILL.md) | 同一份正文 + frontmatter，可直接给 DeepSeek Harness 当 skill 用 |
| [v1.0.0 定稿存档](https://github.com/Boxang2003/literary-tap-hammer/releases/tag/v1.0.0) | GitHub Release |

## 怎么用

### 当 skill 用（DeepSeek Harness）

下载 `SKILL.md`，放到：

```
~/.dsh/skills/wenxue-dianjianchui/SKILL.md
```

然后在对话里输入 `/wenxue-dianjianchui`，或直接说「用文学点检锤评一下这篇」。

### 直接给 AI 用

把 [文学点检锤-v1.0.0（公开版）.md](文学点检锤-v1.0.0（公开版）.md) 全文发给模型，让它照此评稿。

### 自己用

按正文：第 2 节（三遍阅读法）→ 第 3 节（六步流程）→ 第 4–7 节（四层判据）→ 第 8 节（力度）→ 第 11 节（压缩输出）。

## 说明

- 这是作者自用的一把尺子，示例取自作者本人的作品；不是文学真理，也不是唯一标准。
- 判据可以被讨论、被反驳、被改写。**分歧是探针，不是错误。**
- 本仓库不含：作者的底层推导笔记、被拿来做例子的作品原文、第三方文章全文。
- 许可：未附 LICENSE，默认保留所有权利；欢迎阅读、引用并注明出处。

---

**关键词**：文学点检锤、Literary Tap Hammer、文学评点、小说评点、文学批评、写作自审、AI skill、DeepSeek Harness、skill、literary criticism、Chinese fiction、writing checklist
