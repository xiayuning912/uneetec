# uneetec 户外品牌宣传网站

这是一个可直接打开使用的静态宣传站页面，核心文件为：

- `/home/runner/work/uneetec/uneetec/index.html`

## 本地预览

直接双击 `index.html`，或用任意静态服务器打开即可。

## 如何替换图片与视频

请在 `index.html` 中搜索注释关键词 `REPLACE_MEDIA`，按需替换链接：

1. 首屏背景视频（`<video><source src="">`）
2. 场景化导航图片（家庭露营 / 徒步远征 / 轻量化徒步）
3. 产品图（6 张 600x600 占位图）
4. 宣传图画廊（3 张）
5. UGC 用户照片（4 张）
6. 露营实录 iframe 视频（YouTube/Vimeo）

## 交互说明

- 导航栏滚动后会增强背景不透明度。
- 移动端使用汉堡菜单展开/收起导航。
- 宣传图支持点击放大（轻量 lightbox 实现）。
