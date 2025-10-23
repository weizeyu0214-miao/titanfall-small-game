
# 🕹️ 泰坦练习场网页部署说明

这是一个基于 Three.js 的第一人称射击练习场示例。中文界面，完全离线可运行。

## 一、本地预览（如果你有 Python）
```bash
python3 -m http.server 8000
```
然后访问 http://localhost:8000

## 二、部署到 GitHub Pages（推荐）

1. 打开 [https://github.com/new](https://github.com/new)
2. 新建仓库（任意名字）
3. 上传本文件夹内所有文件（尤其是 index.html 和 .nojekyll）
4. 进入 Settings → Pages  
   - Source: Deploy from branch  
   - Branch: main / root  
5. 保存几分钟后，访问：  
   `https://你的用户名.github.io/仓库名/`

## 三、部署到 Netlify（更简单）

1. 打开 https://www.netlify.com
2. 登录后，点击 “Add new site → Deploy manually”
3. 拖入本文件夹
4. 完成后即可获得在线网址
