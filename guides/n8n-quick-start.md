# n8n 快速上手指南

## 什么是 n8n？

[n8n](https://n8n.io/) 是一个开源的工作流自动化工具，通过可视化拖拽的方式连接各种应用和服务，无需编写代码即可实现复杂的工作流。

## 安装方式

### 方式一：Docker 安装（推荐）

```bash
docker run -it --rm \
  --name n8n \
  -p 5678:5678 \
  -v ~/.n8n:/home/node/.n8n \
  n8nio/n8n
```

启动后访问 `http://localhost:5678` 即可。

### 方式二：npm 安装

```bash
npm install n8n -g
n8n start
```

## 导入工作流

1. 打开 n8n 后台（默认 http://localhost:5678）
2. 点击右上角 **「Workflows」** → **「Import from File」**
3. 选择 `templates/n8n/` 目录下的 JSON 文件
4. 导入后，配置各节点的 API Key 等参数
5. 点击 **「Save」** → **「Active」** 启用工作流

## 各工作流说明

### AI 内容生成器 (`ai-content-generator.json`)
- **功能**：输入主题，AI 自动生成完整文章
- **需要配置**：OpenAI API Key
- **触发器**：手动触发 / Webhook
- **适用场景**：自媒体批量内容生产

### 更多模板陆续更新中...

## 推荐学习资源

- [n8n 官方文档](https://docs.n8n.io/)
- [n8n 社区论坛](https://community.n8n.io/)
- [GitHub - n8n](https://github.com/n8n-io/n8n)

---

> 💡 需要定制工作流？来 [袋袋](https://profy.cn) 搜 **tangbiao1980** 找我！
