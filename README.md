# uneetec

静态宣传站入口：`/home/runner/work/uneetec/uneetec/index.html`

## 本地查看
直接用浏览器打开 `index.html` 即可。

## 占位资源替换说明
- 首屏背景视频：搜索 `TODO: 替换为品牌正式首屏视频` 后替换 `<source src="...">`
- 场景图、产品图、UGC 图、画廊图：搜索 `TODO:` 注释并替换对应 `img src`
- 露营视频 iframe：搜索 `TODO: 替换为品牌官方露营视频` 后替换 `iframe src`
- 所有按钮链接目前为占位 `#`，上线前替换为真实链接

## 已实现基础交互
- 导航栏随滚动改变背景透明度
- 移动端汉堡菜单折叠导航
- 产品/场景图片悬停放大
- 画廊图片点击 lightbox 放大（不支持 `dialog` 的浏览器自动降级为 `alert`）
