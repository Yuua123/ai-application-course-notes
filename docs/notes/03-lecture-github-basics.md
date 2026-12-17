---
title: 第 03 课：学习 GitHub
module: 03
status: review
difficulty: 入门
estimated_time: 120 分钟
prerequisites:
  - 已完成第 02 课，能在本地用 AI 辅助写出可运行的页面
  - 本机已安装 Git 并配置 user.name 与 user.email
sources:
  - GitHub 文档《Hello World》
  - GitHub 文档《添加文件到仓库》
  - GitHub 文档《GitHub Flow》
  - GitHub 文档《什么是 GitHub Pages》
  - MkDocs Material 官方文档
created: 2026-12-17
updated: 2026-12-17
---

# 第 03 课：学习 GitHub

## 一句话总结

Git 在本地记录版本，GitHub 托管远程仓库并推动协作流程；理解"暂存 → 提交 → 推送"这条链路，再加上分支与 PR 的规则，就能让自己的笔记安全上线并持续更新。

## 学习目标

- 能区分工作区、暂存区、本地提交、远程仓库四个概念，并说明 `git add`、`git commit`、`git push` 各自改变了哪一层。
- 能完整描述 GitHub Flow：从 main 拉分支 → 提交 → 推送 → 开 PR → 审查 → 合并 → 删除分支。
- 能读懂本仓库的 `.github/workflows/pages.yml`，说清一次 push 之后站点是如何被构建与发布的。
- 能定位三类常见上线故障：构建因 `--strict` 警告失败、页面资源 404、`.gitignore` 漏配导致敏感文件被提交。

## 核心概念

### 概念一：Git 与 GitHub

- 定义：Git 是分布式版本控制系统，在本地记录每次提交的快照；GitHub 是托管 Git 仓库的网站，提供远程备份、协作与页面发布服务。
- 直觉理解：Git 是"存档系统"，GitHub 是"云端存档柜 + 协作平台"。没有 GitHub，Git 仍能正常工作。
- 适用边界：Git 管理的是文本与文件快照，不适合直接管理体积巨大的二进制文件（需要额外方案）。
- 常见误解：以为 commit 就等于上传。commit 只写本地，必须 push 才会出现在 GitHub 上。

### 概念二：四个层次

- 定义：
    - 工作区：正在编辑的文件。
    - 暂存区（index）：准备放进下一次提交的改动集合。
    - 本地提交（commit）：一次带说明的版本快照，保存在 `.git` 中。
    - 远程仓库（GitHub）：`origin` 指向的服务器仓库。
- 直觉理解：`git add` 把文件放进信封，`git commit` 封口并写标题，`git push` 把信封寄出去。
- 适用边界：`git add .` 会把当前目录所有改动一起暂存，容易混入不该提交的文件；需要时用 `git add <指定文件>` 精确控制。
- 常见误解：以为 `git add` 已经"保存"。真正的快照点是 commit。

### 概念三：分支与 main

- 定义：分支是一条独立的提交线。`main` 是默认主分支，通常要求始终保持可发布状态。
- 直觉理解：main 是"正式版"，功能分支是"草稿纸"，草稿改好再合回正式版。
- 适用边界：个人小仓库直接推 main 也能工作，但一旦涉及多人协作或自动部署，直接推 main 会失去审查与回滚的抓手。
- 常见误解：以为分支是复制了一份完整代码。分支只是指向某次提交的指针，创建成本极低。

### 概念四：Pull Request（PR）

- 定义：请求把某个分支的改动合并进目标分支的正式提案，附带差异对比、讨论与审查记录。
- 直觉理解：PR 是"请审查我的改动"的工单，而不是"上传文件"的按钮。
- 适用边界：PR 的价值在于审查与留痕；一个人自娱自乐的小改动可以省掉，但公开仓库建议保留。
- 常见误解：把 PR 当成合并本身。PR 只是提案，合并动作要另外确认。

### 概念五：GitHub Pages 与静态站点

- 定义：GitHub Pages 直接托管仓库中的静态文件（HTML/CSS/JS），支持两种来源：指定分支目录，或由 GitHub Actions 构建后发布的产物。
- 直觉理解：Pages 是一个只会发文件的服务器，它不懂 Markdown，所以要先构建成 HTML 再发布。
- 适用边界：只支持静态内容，没有后端逻辑；构建必须在 CI 中完成，不能指望服务器帮你执行命令。
- 常见误解：以为把 Markdown 推上去就能直接看。必须经过构建（本项目用 MkDocs）产出 `site/` 目录再上传。

## 原理讲解

**问题**：本地写好的笔记，怎么变成 https://yuua123.github.io/ai-application-course-notes/ 上可以点开的页面？

**直觉**：整条链路是"本地编辑 → 提交 → 推送 → CI 构建 → 部署产物"。每一步只关心一件事，出错时也只需在对应环节排查。

**方法**：

1. **本地提交（日常三步舞）**：

    ```bash
    git status                 # 先看清改了哪些文件
    git add docs/notes/        # 精确暂存本次改动
    git commit -m "docs: 新增第 01-04 课笔记"
    git push                   # 首次推送需要 -u 建立上游追踪
    ```

    提交信息要能让人不看代码就知道改了什么。`fix: 修正首页链接` 好过 `更新`。

2. **分支与 PR（多人协作或需要审查时）**：

    ```bash
    git switch main
    git pull origin main             # 先同步，避免基于旧代码开工
    git switch -c docs/lecture-notes  # 创建功能分支
    # 编辑并提交
    git push -u origin docs/lecture-notes
    ```

    推送后 GitHub 通常会提示 "Compare & pull request"，按提示创建 PR，写清"改了什么、为什么改"，审查通过后合并，并删除已合并的分支。若提示冲突，说明目标分支上同一位置也被改过，需要先在本地合并 main、手动解决冲突、再提交。

3. **CI 构建与发布（本仓库实例）**：仓库中的 `.github/workflows/pages.yml` 定义了完整流程：

    - 触发条件：push 到 `main`，或手动 `workflow_dispatch`。
    - 权限：`contents: read`、`pages: write`、`id-token: write`——缺 `pages: write` 或 `id-token: write` 会导致部署阶段被拒。
    - 并发控制：`group: pages`，`cancel-in-progress: false`，避免两次部署互相打断。
    - build 作业：`actions/checkout@v5` 取代码 → `actions/setup-python@v6`（Python 3.12，缓存依赖自 `requirements-docs.txt`）→ `pip install -r requirements-docs.txt` → `mkdocs build --strict` → `actions/upload-pages-artifact@v5` 上传 `site` 目录。
    - deploy 作业：依赖 build，`actions/deploy-pages@v5` 发布到 `github-pages` 环境。

4. **站点配置核对**：`mkdocs.yml` 中三项必须与仓库实际地址一致，否则会出现样式丢失或编辑链接指向错误：

    ```yaml
    site_url: https://Yuua123.github.io/ai-application-course-notes/
    repo_url: https://github.com/Yuua123/ai-application-course-notes
    edit_uri: edit/main/docs/
    ```

    `use_directory_urls: true` 表示页面会生成 `xx/index.html` 形式，访问路径不带 `.html`；这与站内相对链接写法直接相关。

**例子**：本次补充四篇笔记，完整动作是：在 `docs/notes/` 新建 4 个 `.md` → 修改 `mkdocs.yml` 的 nav 增加子项 → 修改 `docs/notes/index.md` 增加入口表 → 本地 `mkdocs build --strict` 自检 → `git add` 指定文件 → `commit` → `push` → 打开仓库 Actions 页面确认 build 与 deploy 两个作业均为绿色 → 访问线上地址确认四篇可打开。

**边界**：
- `--strict` 会把警告升级为错误。像"链接指向不存在的页面"这类问题会直接让构建失败，好处是能在上线前拦住断链。
- Pages 有构建与缓存延迟，push 成功后通常需要等待一小段时间才能看到更新，必要时强制刷新页面。
- 仓库 Settings → Pages 的 Source 必须选 "GitHub Actions"，否则即使 workflow 成功，站点也不会更新。

## 概念图

```mermaid
flowchart LR
    subgraph 本地
        A[工作区 编辑] -->|git add| B[暂存区]
        B -->|git commit| C[本地提交]
    end
    C -->|git push| D[GitHub 仓库 main]
    D -->|push 触发| E[Actions: build]
    E --> F["mkdocs build --strict"]
    F --> G[site 目录]
    G -->|upload-pages-artifact| H[Pages artifact]
    H -->|deploy-pages| I[线上站点]
    J[功能分支] -->|Pull Request| D
```

## 示例或伪代码

把"我要更新网站"这件事写成可复用的检查清单伪代码：

```text
任务：把本地笔记更新到线上站点

1. 同步
   git status                       # 确认当前分支与未提交改动
   git pull origin main

2. 编辑并自检
   修改 docs/ 下的 .md 与 mkdocs.yml
   mkdocs build --strict            # 必须 0 警告 0 错误

3. 提交（明确范围，不要 git add .）
   git add docs/notes/ mkdocs.yml
   git diff --cached                # 提交前复核即将入库的内容
   git commit -m "docs: 新增第 01-04 课笔记并更新导航"

4. 推送与验证
   git push
   打开 Actions 页面，等待 build 与 deploy 均成功
   访问线上地址，逐篇点开确认标题、侧边栏、站内链接正常

异常分支:
  构建失败 -> 看 Actions 日志中的 WARNING/ERROR 行 -> 修复后重新提交
  资源 404 -> 检查 site_url 与 use_directory_urls 是否匹配
  敏感文件被提交 -> 立即移除并轮换凭证，同时补 .gitignore
```

## 常见误区

- **误区一：`git commit` 之后就以为已经上传。** commit 只写本地仓库，必须在 push 之后才出现在 GitHub 上；CI 也只对远程仓库的 push 作出反应。
- **误区二：习惯性 `git add .`。** 这会把临时文件、构建产物、本地配置一起纳入提交。构建产物 `site/` 尤其不应该入库，它由 CI 生成。
- **误区三：把密钥或令牌写进仓库文件。** 一旦进入 Git 历史，即使后续删除该文件，旧提交中依然存在。正确做法是本地 `.env` + `.gitignore`，必要时立即在平台轮换密钥。
- **误区四：忽略 `mkdocs build --strict` 的警告。** 本地能预览、线上却构建失败，最常见的原因就是站内链接指向了不存在的页面。构建前先在本地跑一遍严格构建。

## 自测题

1. `git add`、`git commit`、`git push` 分别改变了哪一层？如果只做了前两步，同事在 GitHub 上能否看到你的改动？
2. 你的 push 已经成功，但线上站点仍是旧内容。请列出你会依次检查的三个位置。
3. 站内某篇笔记里写了 `[上一篇](../notes/01-lecture-intro-to-ai.md)`，本地构建报"未识别链接"。请说明原因和两种修法。

### 参考答案

1. `git add` 把工作区改动写入暂存区；`git commit` 把暂存区内容固化为本地提交快照；`git push` 把本地提交同步到远程仓库。只做前两步时，改动仅存在于本机 `.git` 中，同事在 GitHub 上看不到，Actions 也不会被触发。
2. ①仓库 Actions 页面：确认最新一次 workflow 的 build 与 deploy 是否都成功，失败时看日志中的报错行；②Settings → Pages：确认 Source 为 "GitHub Actions"，并确认最近一次部署记录；③浏览器侧：强制刷新或换无痕窗口，排除缓存；同时核对线上地址与 `site_url` 是否一致（大小写、尾斜杠）。
3. 原因是该相对路径在 mkdocs 的文档树中无法解析为已存在的页面——要么路径层级写错（笔记本身就在 `notes/` 目录内，`../notes/` 会跳出再跳回），要么目标文件尚未创建。修法一：既然引用目标与当前文件同在 `notes/` 目录，直接写同目录相对链接 `[上一篇](01-lecture-intro-to-ai.md)`；修法二：换用当前文件到目标文件的正确相对层级（例如从 `docs/notes/xx.md` 引用 `docs/labs/index.md` 应写 `../labs/index.md`），同时确认目标文件确实存在且已加入 `mkdocs.yml` 的 nav。

## 动手练习

**目标**：完整走通一次"本地修改 → PR → 自动构建 → 线上可见"的闭环。

**步骤**：
1. 克隆仓库到本地，`git log --oneline -5` 查看最近提交，确认当前分支为 `main`。
2. 从 `main` 创建分支 `docs/practice-update`。
3. 在 `docs/notes/index.md` 中新增一行你自己的学习备忘（例如"本周计划完成第 01 课练习"），并写一条清晰的提交信息。
4. 推送分支并在 GitHub 上创建 PR，在描述中写清改了什么、为什么改。
5. 合并 PR，观察 Actions 运行结果，等部署完成后访问线上站点确认内容已更新。
6. 删除已合并的分支，回到 `main` 执行 `git pull`。

**完成标准**：PR 页面上能看到差异对比；Actions 中 build 与 deploy 两个作业均成功；线上站点出现你新增的内容。

**验证方法**：在线上页面按 Ctrl+F 搜索你写的那句话。若线上没有而本地有，回到"自测题 2"的三步排查法定位问题。

!!! note "关于 .gitignore"
    本仓库应忽略构建输出（`site/`）、本地环境文件（`.env`、`.venv/`）与编辑器配置。若发现某个应当忽略的文件已进入提交，先把它加入 `.gitignore`，再用 `git rm --cached <文件>` 停止跟踪（该操作只影响索引，不删除本地文件）。

## 我的理解

- **个人解释**：GitHub 的学习曲线不在命令数量，而在"层次感"——只要分清工作区、暂存区、提交、远程四层，绝大多数"我改了但没生效"的困惑都能自解。（这是我的理解。）
- **已验证结论**：本仓库的发布确实由 Actions 完成，`pages.yml` 中的 build 与 deploy 两个作业、`mkdocs build --strict` 命令、`upload-pages-artifact` 的 `path: site`，均可从工作流文件直接读到。
- **待验证推测**：把"本地先跑 strict 构建"固化为提交前习惯，能显著减少线上构建失败次数。这条属于经验判断，尚未统计失败率变化，标记为待验证。

## 开放问题

- 个人笔记仓库是否需要坚持走 PR 流程？审查成本与留痕收益之间如何权衡？
- 当内容规模增长到需要多人协作时，`main` 的"始终可发布"如何在内容型仓库中落地（例如草稿与发布稿如何分离）？
- 静态站点把构建完全交给 CI 之后，本地与线上环境差异还可能出现在哪些环节？

## 参考资料

- GitHub 文档，《Hello World》，<https://docs.github.com/zh/get-started/using-github/hello-world>（仓库、分支、PR、合并的标准流程，核对日期：2026-12-17）
- GitHub 文档，《添加文件到仓库》，<https://docs.github.com/zh/repositories/working-with-files/managing-files/adding-a-file-to-a-repository>（`git add` / `commit` / `push` 的官方示例，核对日期：2026-12-17）
- GitHub 文档，《GitHub Flow》，<https://docs.github.com/zh/get-started/using-github/github-flow>（分支与 PR 协作模型，核对日期：2026-12-17）
- GitHub 文档，《什么是 GitHub Pages》，<https://docs.github.com/zh/pages/getting-started-with-github-pages/what-is-github-pages>（Pages 的来源类型与限制，核对日期：2026-12-17）
- MkDocs Material 官方文档，<https://squidfunk.github.io/mkdocs-material/>（主题特性、导航与扩展配置，核对日期：2026-12-17）

## 更新记录

| 日期 | 修改内容 |
| --- | --- |
| 2026-12-17 | 创建笔记：完成 Git/GitHub 概念、GitHub Flow、Pages 自动发布机制与本仓库工作流解析 |
