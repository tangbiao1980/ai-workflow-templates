# 接入 AI API 的通用方法

所有模板中的 AI 功能都需要配置 API Key。统一配置方法如下：

## 支持的 AI 服务

| 服务 | 接口地址 | 模型推荐 |
|------|---------|---------|
| OpenAI | https://api.openai.com/v1 | gpt-4o-mini |
| DeepSeek | https://api.deepseek.com/v1 | deepseek-chat |
| Claude | https://api.anthropic.com/v1 | claude-sonnet-4-6 |

## 通用配置

在 n8n / Make / Coze 中配置 HTTP 请求节点：

```
POST https://api.openai.com/v1/chat/completions
Authorization: Bearer sk-your-key-here
Content-Type: application/json

{
  "model": "gpt-4o-mini",
  "messages": [
    {"role": "system", "content": "你是AI助手"},
    {"role": "user", "content": "用户输入"}
  ],
  "temperature": 0.7
}
```

## 国内用户建议

使用 DeepSeek API（国内直连，价格更低）：
- 接口: https://api.deepseek.com/v1
- 模型: deepseek-chat
- 价格: ¥1/百万token
