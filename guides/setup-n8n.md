# n8n 搭建与配置指南

## 什么是 n8n？

n8n 是一个开源的工作流自动化工具。你可以通过拖拽节点来搭建自动化流程，无需写代码。

## 部署方式

### 方式一：Docker 部署（推荐）

```bash
docker run -d --name n8n \
  -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  -e N8N_SECURE_COOKIE=false \
  n8nio/n8n
```

访问 `http://localhost:5678` 即可使用。

### 方式二：Docker Compose

```yaml
version: '3.8'
services:
  n8n:
    image: n8nio/n8n
    ports:
      - "5678:5678"
    volumes:
      - n8n_data:/home/node/.n8n
    environment:
      - N8N_SECURE_COOKIE=false
volumes:
  n8n_data:
```

## 导入工作流

1. 打开 n8n 管理界面
2. 点击菜单 → Import from File
3. 选择本仓库 `templates/n8n/` 目录下的 JSON 文件
4. 导入成功后配置你的 API Key

## 配置 AI API

在 n8n 中添加 HTTP Request 节点，接入 OpenAI / DeepSeek / Claude 等 API。

详细配置见 [connect-ai-api.md](connect-ai-api.md)
