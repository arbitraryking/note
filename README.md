# 术语笔记库

由 Pi 的 `glossary` 插件自动维护的技术概念笔记。每个概念一个 `.md` 文件，frontmatter 存元数据（term / aliases / category / related），正文压缩为：

- 一句话定义
- 何时用
- 别混淆
- 最小示例

## 结构

- 每个概念一个文件：`<term>.md`
- 手动补充的笔记也放这里，保持 frontmatter 里 `term:` 字段，插件才能识别去重
