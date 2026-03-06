# Worker 实时状态监控页面

一个简洁美观的 Worker 状态监控仪表板，实时显示所有 Worker 的工作状态。

## 功能特性

- 📊 **实时状态展示** - 显示所有 Worker 的当前状态
- 🔄 **自动刷新** - 每 30 秒自动更新数据
- 🎨 **卡片式布局** - 响应式设计，适配各种屏幕
- 🎯 **状态标识** - 颜色区分空闲/工作中/离线状态
- ⏰ **活动追踪** - 显示最后活动时间（相对时间格式）

## 显示信息

每个 Worker 卡片展示：
- Worker 名称
- 当前任务状态（空闲/工作中/离线）
- 技能列表
- 容器状态（运行中/已停止）
- 最后活动时间

## 使用方法

### 本地预览

```bash
python3 -m http.server 8000
# 或
npx serve .
```

访问 `http://localhost:8000`

### 部署到 GitHub Pages

1. 推送到 GitHub 仓库
2. 在仓库设置中启用 GitHub Pages
3. 选择 `main` 分支作为源
4. 访问 `https://<username>.github.io/<repo>/`

## 数据格式

```json
[
  {
    "name": "worker 名称",
    "status": "idle|working|offline",
    "currentTask": "当前任务描述",
    "skills": ["技能 1", "技能 2"],
    "containerStatus": "running|stopped",
    "lastActive": "ISO 8601 时间戳"
  }
]
```

## 技术栈

- 纯 HTML/CSS/JavaScript
- 无需构建工具
- 零依赖

## 许可证

MIT
