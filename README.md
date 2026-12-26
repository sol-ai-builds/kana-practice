# かな練習 · 日语假名练习

一个单文件网页小工具，用翻卡片的方式练习日语假名。无需构建、无依赖，打开 `index.html` 即可使用，也可以直接部署到 GitHub Pages。

在线练习：https://sol-ai-builds.github.io/kana-practice/

## 反馈

发现 bug 或有想法，欢迎填[反馈表单](https://tally.so/r/LD0LM2)（免登录，页面底部也有「反馈一下」入口）；开发者也可以直接提 [Issue](https://github.com/sol-ai-builds/kana-practice/issues/new)。

## 功能

- 三种题目模式：罗马音 / 平假名 / 片假名，点卡片翻面看另外两种写法，再点翻回
- 每批题数可选：20 / 40 / 全部，随机抽取（Fisher–Yates 洗牌）
- 可选包含浊音、半浊音、拗音（默认只练 46 个基本假名）
- 翻面时用浏览器语音合成（ja-JP）朗读发音，可关闭
- 显示本批已翻进度；适配手机安全区与深色模式（夜色）
- 和风配色：生成り背景、和紙卡片、墨字、藍色按钮、朱色落款，假名用明朝体

## 本地运行

直接用浏览器打开 `index.html`，或起一个静态服务器：

```bash
python3 -m http.server 8000
# 打开 http://localhost:8000
```

## 部署到 GitHub Pages

仓库 Settings → Pages → Source 选择 `main` 分支根目录，保存后即可通过
`https://<用户名>.github.io/<仓库名>/` 访问，手机上可添加到主屏幕当 App 用。

## 说明

- を 在现代日语中作助词时读作 o；は、へ 作助词时分别读 wa、e，本工具按假名本音朗读。
- ぢ / づ 与 じ / ず 现代发音相同，罗马音都写作 ji / zu。
