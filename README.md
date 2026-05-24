# Prompt Engineer Pro

一个专业的 AI 提示词生成器，支持多种大模型 API。

## 🌟 功能特点

- ✅ **多模型支持** - OpenAI, Claude, Gemini, DeepSeek, 硅基流动
- ✅ **图片上传** - 拖拽上传，多文件支持
- ✅ **对话历史** - 支持添加对话上下文
- ✅ **风格预设** - 写实、动漫、电影、艺术、抽象
- ✅ **API 配置** - 灵活管理多个 API 配置
- ✅ **历史记录** - 自动保存，快速加载
- ✅ **本地存储** - 无服务器，数据隐私安全

## 🚀 一键部署

### 方案 1：GitHub Pages (推荐)

1. 把代码推送到 GitHub 仓库
2. 进入仓库的 **Settings** → **Pages**
3. 在 "Build and deployment" 中，选择 `main` 分支
4. 点击保存，几分钟后即可访问

### 方案 2：Vercel 一键部署

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fyour-username%2Fprompt-engineer-pro)

### 方案 3：Netlify

[![Deploy to Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/your-username/prompt-engineer-pro)

### 方案 4：Cloudflare Pages

1. 登录 [Cloudflare Pages](https://pages.cloudflare.com/)
2. 点击 "Create a project"
3. 选择 "Upload assets"
4. 上传 `index.html` 文件

### 方案 5：本地部署

```bash
# 使用 Python
python3 -m http.server 8080

# 使用 Node.js
node server.js
```

## 📖 使用说明

1. **配置 API** - 点击右上角 "API 设置"
2. **添加模型** - 输入你的 API Key 和配置
3. **选择模型** - 在主页面选择要用的大模型
4. **输入内容** - 描述、上传图片、添加对话
5. **生成提示词** - 点击 "生成提示词" 按钮

## 📁 文件结构

- `index.html` - 主应用文件
- `server.js` - Node.js 本地服务器
- `README.md` - 说明文档

## 🎨 技术栈

- 纯 HTML5 / CSS3 / JavaScript
- 无框架依赖
- 本地存储 (localStorage)
- 响应式设计

## ⚠️ 注意事项

- API Key 仅保存在浏览器本地
- 建议使用私密/无痕模式在公共设备上
- 请妥善保管你的 API Key

## 📄 许可证

MIT License
