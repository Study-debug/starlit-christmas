# 星光圣诞 · Starlit Christmas

一个可以亲手装饰发光圣诞树的网页小游戏，支持手机和电脑，无需登录或下载应用。

**在线游玩：https://study-debug.github.io/starlit-christmas/**

![扫码打开游戏](qr.png)

## 玩法

- 光斑与光条缓缓降下，聚成圣诞树。
- 选择六种挂饰与颜色，点击树枝放置；也可移动、擦除、撤销或重做。
- 按住滑动绘制灯串，或一键缠绕。
- 挂饰每次点击独立演奏《铃儿响叮当》的下一个音符，背景音乐与挂饰音效分别开关。
- 装点完成后可选填收件人姓名，生成「TO：姓名，圣诞快乐」透明气泡祝福卡。
- 可保存祝福图片；作品自动保存在当前浏览器。

## 文件

- `index.html`：完整游戏，CSS、JavaScript、字体和二维码全部内嵌，可直接用浏览器打开，无需构建。
- `qr.png`：直达本 GitHub Pages 网页的二维码。
- `.nojekyll`：使用纯静态文件。
- `THIRD_PARTY_NOTICES.txt`：Noto Serif SC 和 Great Vibes 字体的 SIL Open Font License。

## 部署

GitHub Pages 从 `main` 分支根目录发布。更新 `index.html` 并提交到 `main` 后，页面会重新发布。

本游戏不依赖后端，也不会将姓名或作品上传到服务器；这些内容只存储在用户自己的浏览器中。
