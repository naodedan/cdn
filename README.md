# cdn

个人维护的半开放静态资源 CDN，域名 [cdn.life](https://cdn.life)，通过 GitHub Pages 发布。
目前只收录字体资源，直接按原样提供，不保证长期可用。

## 目录

| 路径 | 内容 |
| --- | --- |
| `font/WenYuanSansSC-Regular/` | WenYuan Sans SC（文渊黑体）400，`cn-font-split` 切片的 woff2 分片 + `result.css` |
| `font/MapleMono-NF-CN/` | Maple Mono NF CN，等宽编程字体，含中文与 Nerd Font 图标，16 个字重的 TTF |

## 引用

### WenYuan Sans SC

引入 CSS 后使用字体名即可，浏览器会按需加载对应字符的分片：

```html
<link rel="stylesheet" href="https://cdn.life/font/WenYuanSansSC-Regular/result.css">
```

```css
body {
  font-family: "WenYuan Sans SC", sans-serif;
}
```

### Maple Mono NF CN

TTF 全量文件，单字重约 20 MB，建议下载后本地安装：

```
https://cdn.life/font/MapleMono-NF-CN/MapleMono-NF-CN-Regular.ttf
```

```css
code, pre {
  font-family: "Maple Mono NF CN", monospace;
}
```

可用字重：Thin / ExtraLight / Light / Regular / Medium / SemiBold / Bold / ExtraBold，每个字重另有 `Italic` 版本。

## 许可

字体版权归原作者所有，使用请遵循各自许可证（Maple Mono 为 SIL Open Font License 1.1）。
本仓库仅做分发，不对字体内容作任何修改或授权。
