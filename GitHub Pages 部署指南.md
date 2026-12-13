# GitHub Pages 免费部署作品集指南

## 项目信息
- **项目名称**：Kylie Yang - AI 影视创作者作品集
- **GitHub 仓库**：https://github.com/kyangchuyi77-sketch/portfolio
- **在线访问链接**：https://kyangchuyi77-sketch.github.io/portfolio

---

## 部署步骤

### 第一步：准备文件
将作品集文件夹中的内容整理好，包括：
- `index.html`（主页面）
- `MV/` 文件夹（视频文件，建议压缩到 600kbps 以减小体积）
- 图片文件（`.png` 格式，建议压缩到 400px 宽度）

### 第二步：压缩视频（可选但推荐）
使用 ffmpeg 压缩视频文件，减小仓库体积：
```bash
ffmpeg -i "原始视频.MP4" -c:v libx264 -b:v 600k -c:a aac -b:a 48k -movflags +faststart "压缩后视频.MP4" -y
```

### 第三步：初始化 Git 仓库
```bash
cd /Users/yangchuyi/Desktop/作品集_deploy
git init
git add -A
git commit -m "Initial commit - Kylie Yang Portfolio"
```

### 第四步：创建 GitHub 仓库
1. 打开 https://github.com/new
2. 填写信息：
   - **Repository name**: `portfolio`
   - **Description**: `Kylie Yang - AI Film Creator Portfolio`
   - **Public** ✅（必须选 Public 才能用 GitHub Pages）
   - **不要勾选** README、.gitignore、license（保持空仓库）
3. 点击 **Create repository**

### 第五步：推送代码到 GitHub
```bash
git remote add origin https://github.com/kyangchuyi77-sketch/portfolio.git
git push -u origin main
```

### 第六步：开启 GitHub Pages
1. 打开仓库设置页面：https://github.com/kyangchuyi77-sketch/portfolio/settings/pages
2. 在 **Source** 下选择 **Deploy from a branch**
3. 在 **Branch** 下选择 **main**，文件夹选 **/ (root)**
4. 点击 **Save**
5. 等待 1-2 分钟，页面即可访问

---

## 访问链接
🔗 **https://kyangchuyi77-sketch.github.io/portfolio**

### 链接特点
- ✅ 永久有效（只要仓库存在）
- ✅ 不需要填 IP
- ✅ 任何人都能直接访问
- ✅ 免费托管在 GitHub
- ✅ 自定义名称

---

## 后续更新方法
修改文件后，运行以下命令即可更新网站：
```bash
cd /Users/yangchuyi/Desktop/作品集_deploy
git add -A
git commit -m "更新内容描述"
git push
```
等待 1-2 分钟后，GitHub Pages 会自动更新。

---

## 注意事项
1. **仓库大小限制**：GitHub 免费仓库限制 1GB，建议压缩视频和图片
2. **必须选 Public**：只有公开仓库才能使用 GitHub Pages 免费托管
3. **首次部署等待时间**：开启 GitHub Pages 后需要等待 1-2 分钟才能访问
4. **视频格式**：建议使用 MP4 格式（H.264 编码），浏览器兼容性最好
5. **文件路径**：确保 `index.html` 中的资源路径正确（相对路径）

---

## 常见问题

### Q: 为什么访问链接显示 404？
A: 刚开启 GitHub Pages 需要等待 1-2 分钟，如果超过 5 分钟仍显示 404，检查 Settings → Pages 是否已正确配置。

### Q: 视频无法播放？
A: 确保视频格式为 MP4（H.264 + AAC），并且文件路径正确。

### Q: 如何修改网站内容？
A: 修改本地文件后，运行 `git add -A && git commit -m "更新" && git push`，等待 1-2 分钟即可。

### Q: 可以绑定自定义域名吗？
A: 可以！在 Settings → Pages 中添加自定义域名，并在域名服务商处配置 DNS 记录。

---

## 技术栈
- **HTML5**：单页面应用
- **CSS3**：响应式设计，黑色主题
- **JavaScript**：语言切换、视频控制、动画效果
- **字体**：Bebas Neue（标题）+ Inter（正文）
- **视频**：MP4 格式（H.264 + AAC）
- **图片**：PNG 格式（400px 宽度压缩）

---

*最后更新：2026年12月5日*
