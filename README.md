# AI 应用课程学习笔记

这是一个用于系统记录人工智能应用课程的个人学习仓库。

当前仓库只包含学习框架、文档模板和网站配置，尚未添加正式课程内容。后续课程大纲、学习笔记、代码实验和项目记录将由仓库维护者逐步补充。

> 当前状态：内容建设中（0 篇正式笔记）

## 在线浏览

学习网站：[https://yuua123.github.io/ai-application-course-notes/](https://yuua123.github.io/ai-application-course-notes/)

## 内容入口

- [学习路线](docs/roadmap.md)
- [课程笔记](docs/notes/index.md)
- [代码实验](docs/labs/index.md)
- [项目记录](docs/projects/index.md)
- [参考资料](docs/resources/index.md)
- [写作规范](CONTENT_GUIDE.md)

## 目录结构

```text
ai-application-course-notes/
├── README.md
├── ROADMAP.md
├── CONTENT_GUIDE.md
├── mkdocs.yml
├── requirements-docs.txt
├── .github/workflows/pages.yml
├── docs/
│   ├── index.md
│   ├── roadmap.md
│   ├── notes/
│   ├── labs/
│   ├── projects/
│   └── resources/
└── templates/
    ├── lecture-note.md
    ├── lab-note.md
    ├── project-note.md
    ├── paper-note.md
    └── weekly-review.md
```

## 本地预览

需要 Python 3.10 或更高版本。

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements-docs.txt
mkdocs serve
```

浏览器打开终端显示的本地地址，默认通常为 `http://127.0.0.1:8000/`。

严格构建检查：

```powershell
mkdocs build --strict
```

## 添加内容

1. 从 `templates/` 中选择合适的模板。
2. 将模板复制到 `docs/notes/`、`docs/labs/` 或 `docs/projects/`。
3. 按 [写作规范](CONTENT_GUIDE.md) 填写 Front Matter 和正文。
4. 更新 `mkdocs.yml` 中的导航。
5. 在本地运行 `mkdocs build --strict` 检查链接和配置。

建议笔记文件名：

```text
课程笔记：01-lecture-topic.md
代码实验：01-lab-topic.md
项目记录：01-project-name.md
论文笔记：2026-12-07-paper-short-name.md
```

## GitHub Pages

GitHub Pages 已启用，发布来源为 **GitHub Actions**。每次推送到 `main` 分支后，工作流会自动执行严格构建并更新在线网站。

部署配置位于 `.github/workflows/pages.yml`。如果仓库迁移或改名，需要同步更新 `mkdocs.yml` 中的 `site_url`、`repo_url` 和 `edit_uri`。

## 资料来源与版权

- 引用课程、论文和技术文档时，应保留原始标题、作者或机构、链接和访问日期。
- 不要提交未经授权转载的完整课程资料、视频、图片或付费内容。
- 不提交 API Key、密码、个人隐私数据或真实服务器地址。
- 本仓库中的原创笔记和文档采用 [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/) 许可。
- 转载或改编时须注明来源、用于非商业目的，并以相同许可分享衍生内容。
- 第三方课程、论文、图片和代码仍归原作者所有，并遵循各自的许可条款。

完整许可文本见仓库根目录的 [LICENSE](LICENSE)。
