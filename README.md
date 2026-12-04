# Lamy的书架 · Reading Shelf

一套**零依赖、零构建**的纯静态读书笔记书站系统，直接托管于 GitHub Pages。

- **设计理念**：每一个文件夹是一座独立的微型书站，包含总览、核心概念（SVG 图解 + 原生 JS 交互实验）、分章精读与延伸笔记。
- **技术栈**：纯 HTML5 + CSS3 + 原生 JavaScript + 内联 SVG。

## 目录结构

```text
reading-shelf/
├── index.html          # 书架首页（支持分类筛选与关键词检索）
├── .nojekyll           # 禁用 Jekyll，确保中文目录与资源原样发布
├── AGENTS.md           # AI 协作与书站设计规范（新增书籍的标准说明书）
├── README.md           # 仓库说明与书单索引
└── _template/          # 通用 4 页书站蓝本
    ├── assets/
    │   └── style.css   # 书站共用样式（基于 CSS 变量）
    ├── index.html      # 总览与阅读路径
    ├── concepts.html   # 核心概念、SVG 图解与交互实验
    ├── reading.html    # 分章精读、术语对照表与自测题
    └── notes.html      # 历史脉络、案例与个人书评
```

## 书单目录

| 编号 | 书名 | 分类 | 状态 | 入口 |
| :--- | :--- | :--- | :--- | :--- |
| `10` | 伦理学与生活（总论） | 伦理学 | 已完成 | [`伦理学与生活/`](./伦理学与生活/index.html) |
| `09` | 乡土中国 | 政治学 | 已完成 | [`乡土中国/`](./乡土中国/index.html) |
| `08` | 群体性孤独 | 科技与法律 | 已完成 | [`群体性孤独/`](./群体性孤独/index.html) |
| `07` | 论美国的民主 | 政治学 | 已完成 | [`论美国的民主/`](./论美国的民主/index.html) |
| `06` | 设计自由 | 政治学 | 已完成 | [`设计自由/`](./设计自由/index.html) |
| `05` | 控制论与科学方法论 | 政治学 | 已完成 | [`控制论与科学方法论/`](./控制论与科学方法论/index.html) |
| `04` | 法益初论 | 刑法 | 已完成 | [`法益初论/`](./法益初论/index.html) |
| `03` | 算法霸权 | 科技与法律 | 已完成 | [`算法霸权/`](./算法霸权/index.html) |
| `02` | 代码 2.0 | 科技与法律 | 已完成 | [`代码2.0/`](./代码2.0/index.html) |
| `01` | 正义论 | 伦理学 | 已完成 | [`正义论/`](./正义论/index.html) |
| `00` | 通用书站模板 | 示例模板 | 已完成 | [`_template/`](./_template/index.html) |

## 本地预览

在仓库根目录启动任意静态文件服务器即可预览（推荐使用 Python 内置服务器）：

```bash
python -m http.server 8000
```

然后在浏览器访问：`http://localhost:8000`

## 发布到 GitHub Pages

1. 在 GitHub 新建一个公开仓库（例如 `reading-shelf`）。
2. 在本地初始化并推送代码：
   ```bash
   git init
   git add .
   git commit -m "feat: 初始化个人读书书架与通用书站模板"
   git branch -M main
   git remote add origin https://github.com/<你的用户名>/reading-shelf.git
   git push -u origin main
   ```
3. 打开 GitHub 仓库的 **Settings → Pages**：
   - **Source** 选择 `Deploy from a branch`
   - **Branch** 选择 `main` / `/ (root)`，点击 **Save**
4. 等待约 1 分钟，即可通过 `https://<你的用户名>.github.io/reading-shelf/` 访问。
