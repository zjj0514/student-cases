# 学生作品展示

两个学生 HTML 作品的静态展示版，可直接部署到 GitHub Pages。

## 在线访问

- 展示首页：https://zjj0514.github.io/student-cases/
- 我的错题本：https://zjj0514.github.io/student-cases/mistake-book.html
- 星空画板：https://zjj0514.github.io/student-cases/star-canvas.html

## 页面

- [展示首页](index.html)
- [我的错题本](mistake-book.html)：记录错题、复习标记、导出 JSON
- [星空画板](star-canvas.html)：绘画、撤销、清空、保存图片、保存/读取作品

## 静态版说明

原作品依赖原平台的后端接口。为了能部署在 GitHub Pages 上，这个版本做了如下调整：

- **错题本**：错题数据改用浏览器 `localStorage` 保存，只保存在当前浏览器中，换设备不会同步；原平台的「AI 帮我讲」功能在静态版中已隐藏。
- **星空画板**：绘画功能不变；「保存作品 / 读取作品」改用 `localStorage`，不再调用云端接口。
- 两个页面的数据都不会上传到服务器；清除浏览器数据后会丢失。

## 本地打开

直接用浏览器打开 `index.html` 即可，无需服务器。

## 部署

将本目录推送到 GitHub 仓库的 `main` 分支，并在仓库 Settings → Pages 中选择 `Deploy from a branch`、分支 `main`、目录 `/ (root)`。
