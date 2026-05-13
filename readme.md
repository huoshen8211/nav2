# HEBCA 网址导航

一个可以将浏览器收藏夹转换为精美导航网站的工具，支持共享网站导航，例如展示公司业务系统。

## ✨ 功能特点

- 📁 自动解析浏览器收藏夹文件
- 🔍 实时搜索功能
- 🎨 美观的 UI 设计
- 📱 响应式布局
- ⌨️ 侧边栏导航
- 🔄 平滑滚动
- 👤 支持隐藏"个人"目录下的内容

## 🚀 部署到 GitHub Pages

### 方法一：直接部署（推荐）

1. **在 GitHub 上创建仓库**
   - 登录 GitHub，点击右上角的 `+` → `New repository`
   - 填写仓库名称（例如：`my-bookmarks-nav`）
   - 选择 `Public` 或 `Private`（Private 仓库也可以使用 GitHub Pages）
   - 点击 `Create repository`

2. **上传项目文件**
   - 将本项目的所有文件上传到仓库
   - 确保包含：`index.html`、`styles.css`、`favorites.html`、`flag-cn.png`

3. **启用 GitHub Pages**
   - 进入仓库的 `Settings`
   - 左侧菜单找到 `Pages`
   - 在 `Build and deployment` 下：
     - `Source` 选择 `Deploy from a branch`
     - `Branch` 选择 `main` 或 `master` 分支，文件夹选择 `/ (root)`
   - 点击 `Save`
   - 等待几分钟，您的网站就会在 `https://<你的用户名>.github.io/<仓库名>/` 上线！

### 方法二：使用 GitHub Desktop

1. 下载安装 [GitHub Desktop](https://desktop.github.com/)
2. 将项目文件夹添加到 GitHub Desktop
3. 提交并推送到 GitHub
4. 按照方法一的步骤 3 启用 GitHub Pages

## 💻 本地使用

1. **导出浏览器收藏夹**
   - 打开 Edge/Chrome 浏览器
   - 进入收藏夹管理
   - 导出收藏夹为 HTML 文件
   - 将文件重命名为 `favorites.html`

2. **放置文件**
   - 将 `favorites.html` 放到项目根目录

3. **运行项目**
   - 直接用浏览器打开 `index.html` 即可
   - 或者使用本地服务器（推荐）：
     ```bash
     # 使用 Python
     python3 -m http.server 8000
     
     # 使用 Node.js (http-server)
     npx http-server
     
     # 然后访问 http://localhost:8000
     ```

## 📂 项目结构

```
.
├── index.html          # 主页面
├── styles.css          # 样式文件
├── favorites.html      # 收藏夹数据文件（需要您自己提供）
├── flag-cn.png         # 默认图标
├── .gitignore          # Git 忽略文件
└── readme.md           # 项目说明
```

## 🎯 使用技巧

- **隐藏个人内容**：将不想展示的文件夹命名为「个人」，系统会自动隐藏
- **自定义图标**：在收藏夹中为网站添加图标，会自动显示
- **搜索功能**：在顶部搜索框输入关键词，实时过滤网站

## 🛠️ 技术栈

- 纯 HTML5 + CSS3 + JavaScript
- 无需任何框架
- 支持所有现代浏览器

## 📝 许可证

MIT License - 随意使用和修改！

## 🤝 贡献

欢迎提交 Issue 和 Pull Request！

