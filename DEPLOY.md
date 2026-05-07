# 像素风机甲对战游戏 - 部署指南

## 项目概述

一款复古像素风格的双人机甲对战小游戏，使用纯HTML5 Canvas实现，无需后端依赖。

## 快速启动

### 本地开发

```bash
# 启动本地开发服务器
npm start
# 或
npm run serve

# 访问 http://localhost:8080
```

### 运行测试

```bash
npm test
```

## 部署方式

### 静态文件部署（推荐）

由于游戏是纯静态HTML文件，只需将 `index.html` 部署到任意静态文件托管服务即可：

#### 选项1: Vercel
```bash
# 安装 Vercel CLI
npm install -g vercel

# 部署
vercel
```

#### 选项2: Netlify
```bash
# 安装 Netlify CLI
npm install -g netlify-cli

# 部署
netlify deploy --prod
```

#### 选项3: GitHub Pages
1. 将项目推送到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
3. 选择 `main` 分支的根目录

#### 选项4: 传统服务器
直接将 `index.html` 文件上传到任何支持静态文件的Web服务器（如 Nginx, Apache）。

### Docker 部署

```bash
# 创建 Dockerfile
cat > Dockerfile << 'EOF'
FROM nginx:alpine
COPY index.html /usr/share/nginx/html/
EXPOSE 80
EOF

# 构建镜像
docker build -t pixel-mecha-battle .

# 运行容器
docker run -p 8080:80 pixel-mecha-battle
```

## 技术栈

- **渲染**: HTML5 Canvas 2D
- **样式**: CSS3
- **交互**: Vanilla JavaScript
- **字体**: Press Start 2P (Google Fonts)

## 文件结构

```
/workspace/
├── index.html          # 游戏主文件（包含所有HTML/CSS/JS）
├── package.json        # 项目配置
├── game.test.ts        # 测试文件
└── .trae/documents/    # 设计文档
    ├── PRD-pixel-mecha-battle.md
    └── Technical-Architecture-pixel-mecha-battle.md
```

## 游戏操作

### 玩家1 (红色暴风)
- W: 跳跃
- A: 向左移动
- D: 向右移动
- S: 下蹲
- 空格: 攻击
- Q: 特殊技能

### 玩家2 (蓝色雷霆)
- ↑: 跳跃
- ←: 向左移动
- →: 向右移动
- ↓: 下蹲
- Enter: 攻击
- P: 特殊技能

## 浏览器兼容性

- ✅ Chrome/Chromium 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Edge 90+

## 许可证

MIT License
