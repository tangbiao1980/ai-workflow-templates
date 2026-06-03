# 自媒体内容批量生成工作流

## 功能

AI 自动生成文章 → 配图 → 格式化输出

## 所需工具

- n8n（自托管）
- OpenAI / DeepSeek API
- 可选：Unsplash API（自动配图）

## 工作流节点

1. **Schedule Trigger** — 设定执行时间
2. **HTTP Request** — 调用 AI 生成内容
3. **Code** — 格式化输出
4. **HTTP Request** — 调用配图 API
5. **To File** — 保存结果

## 配置说明

在 n8n 中导入后，需要配置：
- AI API Key（在 HTTP Request 节点中配置 Authorization Header）
- 执行时间（Schedule Trigger 节点）

## 导入方式

n8n 菜单 → Import from File → 选择本 JSON 文件
