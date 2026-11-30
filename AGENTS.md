# AGENTS.md · Reading Shelf 协作与设计规范

本文件定义了 **Reading Shelf** 读书系统的工程约束、视觉规范与内容生产标准。凡是向本仓库新增书目、修改样式或维护书架索引，均应严格遵循本规范。

---

## 1. 技术约束（硬性要求）

- **零依赖、零构建**：仅使用纯 HTML5、CSS3、原生 JavaScript 与内联 SVG。禁止引入 `package.json`、前端框架、打包器或外部 CDN 字体/脚本（确保离线与 GitHub Pages 均可稳定秒开）。
- **编码与格式**：所有文件使用 `UTF-8`，HTML 根节点声明 `lang="zh-CN"`，统一使用 **2 空格缩进**，CSS 类名使用 `kebab-case`。
- **相对路径**：所有站内跳转与资源引用必须使用相对路径（如 `./assets/style.css`、`./concepts.html`、`../index.html`），确保仓库部署在子路径（`username.github.io/reading-shelf/`）时不会断链。
- **保留 `.nojekyll`**：禁止删除根目录的 `.nojekyll` 文件。

---

## 2. 新增一本书的标准流程

当用户提出「新增《书名》」时，按以下 5 步完成交付：

1. **创建书籍目录**
   - 在根目录以简洁的中文书名（或主题名）建立文件夹，例如 `正义论/`、`控制论/`。
   - 目录结构以 `_template/` 为蓝本，标准包含 4～6 个页面：
     ```text
     <书名>/
     ├── assets/
     │   └── style.css    # 复制 _template/assets/style.css 并修改主题色变量
     ├── index.html       # 总览：问题意识、SVG 全局结构图、阅读路径、页面导航
     ├── concepts.html    # 核心概念：3~6 个概念块（带锚点）+ 至少 1 个原生 JS 交互实验
     ├── reading.html     # 分章精读：分章卡片 + <details> 自测题 + 术语对照表
     └── notes.html       # 脉络与案例：时间线/思想史对话 + 现实案例 + 批评视角 + 个人总评
     ```
   - 如大部头著作需要拆细，可增设 `history.html`（历史与人物）或 `cases.html`（案例库），并在该书所有页面的顶部导航 `.nav-links` 中保持链接一致。

2. **分配专属主题色**
   - 在 `<书名>/assets/style.css` 的 `:root` 中修改 `--accent` 和 `--accent-soft`（透明度建议 `0.08`），确保每本书的书脊色与页内强调色统一。
   - 推荐低饱和度出版物色盘（按需选用，避免相邻书目撞色）：
     - 普鲁士蓝：`#2b4c9b`（哲学/政治）
     - 陶土红：`#a63a2b`（历史/法学）
     - 森林绿：`#2d6a4f`（科学/生态）
     - 琥珀赭：`#b4651d`（经济/商业）
     - 黛紫：`#5b3f8c`（文学/心理）
     - 墨青：`#1d6f72`（技术/方法论）

3. **内容质量底线**
   - **拒绝纯摘抄**：每一页都应围绕「作者反驳了什么、建立了什么、边界在哪里」组织。
   - **必须有图解**：`index.html` 或 `concepts.html` 至少包含 1 张手绘风格的内联 SVG 概念图/结构图。
   - **必须有交互**：`concepts.html` 至少包含 1 个原生 JS 交互小实验（滑块调参、情景推演或决策模拟），让抽象理论可感知。
   - **必须有自测**：`reading.html` 每章卡片底部附 `<details class="self-test">` 自测题与参考思路，文末附原书术语与日常语境的对照表。

4. **在根书架注册卡片**
   - 在根目录 `index.html` 的 `#shelfGrid` 中（占位卡 `data-placeholder="true"` 之前）追加一张 `<a class="book-card">`。
   - 必填属性：
     - `href="./<书名>/index.html"`
     - `style="--spine: <专属主题色>;"`
     - `data-category`：必须使用以下固定分类之一：`伦理学`、`政治学`、`经济学`、`刑法`、`科技与法律`（如确需新增分类，须同步在根目录 `index.html` 的 `#filterPills` 中添加对应按钮）。
     - `data-keywords`：补充作者名、英文原名、核心概念词，方便书架搜索框即时命中。
   - 同时更新占位卡中的编号（如 `BOOK 01` → `BOOK 02`）。

5. **同步更新 `README.md`**
   - 在 `README.md` 的「书单目录」表格中追加新书条目。

---

## 3. Git 提交规范

使用 Conventional Commits 风格，提交信息使用简体中文：

- 新增书籍：`feat(book): 新增《正义论》书站`
- 优化书架：`feat(shelf): 优化书架检索与分类筛选`
- 修正内容：`fix(正义论): 修正第三章差异原则表述`
- 样式调整：`style: 微调卡片阴影与移动端边距`
