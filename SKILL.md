---
name: create-markdown-docs-skill
description: Create or revise a document as a Markdown file. Use only when the user explicitly asks to use this skill to generate a document. Never produce a Word document for this workflow.
---

# Markdown文档生成

## 触发条件

仅在用户明确要求使用本skill生成或修改文档时使用。不要因为用户泛泛提到文档或Markdown就自动触发。

## 工作流程

1. 根据用户提供的主题、材料和要求撰写文档。已有上下文足够时直接开始。缺少会明显影响成稿的关键信息时，先提出必要的澄清问题。
2. 每次生成文档前，都询问用户是否需要使用名为`lieflat-less-ai-tone`的skill来减少AI味。用户选择需要时，先确认当前agent客户端是否已安装并能调用该skill。若可用，按该skill的流程处理。若不可用，告知用户当前环境中未发现该skill，并询问是否要安装。提供项目地址： [https://github.com/larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) 。安装方式可能因agent客户端而异，不要假定用户电脑上的插件、安装位置或特定路径。用户确认不安装或不使用时，继续生成文档。若用户决定安装，说明需先按其客户端支持的方式完成安装，待skill可用后再继续调用。不要替用户假定选择，也不要未经确认自行安装。
3. 将文档保存为Markdown格式的`.md`文件。不得生成Word格式文件，包括`.doc`或`.docx`。如果用户没有指定保存位置，优先使用当前项目中合适的位置，并说明文件路径。
4. 完成后检查格式、标点和文风要求，再交付文件链接或路径。

## 文档要求

- 使用Markdown纯文本文件，文件扩展名为`.md`。不要把Word文件作为替代或附加产物。
- 数字与汉字相邻书写，字母与数字相邻书写，不在它们之间加入空格。例如写作`2026年`和`GPT4`，不要写作`2026 年`或`GPT 4`。保留必要的英文词间空格及其他正常排版空格。
- 避免使用中文分号`；`和英文分号`;`，优先拆分句子并使用句号。
- 尽量使用清楚、自然的普通段落。仅在有助于导航时使用简洁标题。减少有序和无序列表，只有在内容确实更适合逐项呈现时才使用。
- 避免装饰性Markdown标记，尤其避免不必要的反引号。必要时可以少量使用加粗、斜体或代码块，但不要让格式标记盖过正文。
- 使用与主题、读者和用途相符的语言和结构。不要为了填充篇幅重复同一观点。

## 交付前检查

- 确认产物是`.md`文件，而不是Word文件。
- 检查数字与汉字之间、字母与数字之间是否误加空格。
- 检查并改写中英文分号。
- 检查标题、列表和强调格式是否克制，并优先保留易读的普通段落。
- 确认已在本次文档生成前询问用户是否需要使用`lieflat-less-ai-tone`。若用户选择使用，确认当前环境是否已安装并可调用该skill。若不可用，提供项目地址并询问是否安装： [https://github.com/larashero3-dotcom/lieflat-less-ai-tone](https://github.com/larashero3-dotcom/lieflat-less-ai-tone) 。