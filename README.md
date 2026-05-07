# 🎮 像素风机甲对战游戏

一款复古像素风格的双人机甲对战小游戏！

## 🎯 在线游玩

**GitHub Pages 地址**: `https://[你的用户名].github.io/[仓库名]/`

## 🕹️ 操作说明

### 玩家1 (红色暴风)
| 按键 | 动作 |
|------|------|
| W | 跳跃 |
| A/D | 左右移动 |
| S | 下蹲 |
| 空格 | 攻击 |
| Q | 特殊技能 |

### 玩家2 (蓝色雷霆)
| 按键 | 动作 |
|------|------|
| ↑ | 跳跃 |
| ←/→ | 左右移动 |
| ↓ | 下蹲 |
| Enter | 攻击 |
| P | 特殊技能 |

## 🚀 部署到 GitHub Pages

### 步骤 1: 创建 GitHub 仓库

1. 访问 [GitHub](https://github.com/new)
2. 创建新仓库（如 `pixel-mecha-battle`）
3. **不要**勾选 "Add a README file"

### 步骤 2: 推送代码

```bash
# 添加远程仓库
git remote add origin https://github.com/[你的用户名]/pixel-mecha-battle.git

# 推送到 GitHub
git push -u origin master
```

### 步骤 3: 启用 GitHub Pages

1. 进入仓库的 **Settings** → **Pages**
2. Source 选择 **GitHub Actions**
3. 等待自动部署完成

### 步骤 4: 访问游戏

部署完成后访问：
```
https://[你的用户名].github.io/pixel-mecha-battle/
```

## 📦 项目结构

```
├── index.html          # 游戏主文件
├── .github/workflows/  # 自动部署配置
│   └── deploy.yml
├── .nojekyll          # 禁用 Jekyll 处理
├── .gitignore         # Git 忽略文件
├── DEPLOY.md          # 详细部署指南
└── README.md          # 项目说明
```

## 🎨 特性

- ✅ 纯静态 HTML，无需后端
- ✅ 复古 16 位像素风格
- ✅ 双人本地对战
- ✅ 流畅的动画效果
- ✅ 粒子特效系统

## 📄 许可证

MIT License
