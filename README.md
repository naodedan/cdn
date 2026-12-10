# cdn

个人维护的半开放静态资源 CDN，域名 [cdn.life](https://cdn.life)，通过 GitHub Pages 发布。
目前收录按需加载的字体（`cn-font-split` 切片的 woff2）和若干图片（必应每日壁纸等），按原样提供，不保证长期可用。

## 目录

```text
font/     字体，一套一个子目录，各自带 result.css 与许可证
img/      图片，一项一个子目录或单文件（img/bing/ 为每日壁纸）
js/       第三方前端脚本（js/mermaid/ 为 mermaid ESM 构建）
cdn.svg   站点图标
index.html 首页
```

## 脚本

`js/mermaid/` 是 mermaid 12.4.1 的官方 ESM 构建，原样搬运（入口 + 109 个按需加载的分块，source map 已剔除），约 5.4 MB。
浏览器只会下载当前图表类型真正用到的那几个分块。

```js
const { default: mermaid } = await import('https://cdn.life/js/mermaid/mermaid.esm.min.mjs');
```

分块用相对路径引用，所以整个 `js/mermaid/` 目录必须一起托管，不能只拷贝入口文件。

## 字体

| 路径 | 字体 | 字重 | 版本 | 分片 |
| --- | --- | --- | --- | --- |
| `font/SourceHanSansSC/` | Source Han Sans SC（思源黑体，子集） | 250 / 300 / 350 / 400 / 500 / 700 / 900 | 2.005 | 七档字重共 534 个 woff2，约 14.5 MB |
| `font/NotoSansSC/` | Noto Sans SC（思源黑体的 Google 版，子集） | 100 / 300 / 350 / 400 / 500 / 700 / 900 | 2.004 | 七档字重共 533 个 woff2，约 14.3 MB |
| `font/WenYuanSansSC-Regular/` | WenYuan Sans SC（文渊黑体） | 400 | 1.110 | 191 个 woff2，约 7.1 MB |
| `font/MapleMono-NF-CN-Regular/` | Maple Mono NF CN（含中文与 Nerd Font） | 400 | 7.900 | 254 个 woff2，约 10.9 MB |
| `font/SarasaMonoSC-Regular/` | Sarasa Mono SC（更纱黑体等宽） | 400 | 1.0.44 | 258 个 woff2，约 15.5 MB |
| `font/GoogleSansCode-Mono/` | Google Sans Code（等宽，可变字重） | 300–800 | 7.001 | 2 个 woff2（正体 + 斜体），约 191 KB |

`font/SourceHanSansSC/` 是子集版：字符集为《现代汉语通用字表》7000 字 + ASCII + 常用中日标点与符号，共 7992 个字符，
七档字重的 `@font-face` 合并在同一个 `result.css` 里，靠 `font-weight` 自动挑选，字重之外的字符会回退到系统字体。

其余目录结构相同：`result.css` 描述所有分片，配合同目录下的 `.woff2` 使用。
`GoogleSansCode-Mono/` 是整字库单文件，同样通过 `result.css` 引用，只是不分片。

每个目录还附带 `cn-font-split` 生成的报告页 `index.html`，可查看分片大小与字符覆盖：

[文渊预览](https://cdn.life/font/WenYuanSansSC-Regular/index.html) ·
[Maple 预览](https://cdn.life/font/MapleMono-NF-CN-Regular/index.html) ·
[Sarasa 预览](https://cdn.life/font/SarasaMonoSC-Regular/index.html)。

## 引用

引入对应的 `result.css`，再用字体名即可，浏览器会按 `unicode-range` 只加载用到的字符分片：

```html
<link rel="stylesheet" href="https://cdn.life/font/SourceHanSansSC/result.css">
<link rel="stylesheet" href="https://cdn.life/font/NotoSansSC/result.css">
<link rel="stylesheet" href="https://cdn.life/font/WenYuanSansSC-Regular/result.css">
<link rel="stylesheet" href="https://cdn.life/font/MapleMono-NF-CN-Regular/result.css">
<link rel="stylesheet" href="https://cdn.life/font/SarasaMonoSC-Regular/result.css">
<link rel="stylesheet" href="https://cdn.life/font/GoogleSansCode-Mono/result.css">
```

```css
body {
  font-family: "WenYuan Sans SC", sans-serif;
}

code, pre {
  font-family: "Google Sans Code", "Maple Mono NF CN", monospace;
  font-weight: 400; /* Google Sans Code 为可变字体，300–800 任意值 */
}
```

Google Sans Code 只覆盖拉丁字符，中英文混排时中文会自动回退到后面的字体，
因此代码块里需要同时引入一套中文字体；它的可变轴 `MONO` 取 0 还能得到同族的比例版本。

`result.css` 内部以相对路径引用同目录的 woff2，所以不能只引用 CSS 文件，需连同目录一起托管；
也可以把整个目录拷进自己的项目里自托管。

## 图片

图片统一放在 `img/` 下，每一项一个子目录或单文件。

| 路径 | 内容 |
| --- | --- |
| [`https://cdn.life/img/bing/`](https://cdn.life/img/bing/) | 跳转到当天的必应壁纸 |
| [`https://cdn.life/img/bing/today.jpg`](https://cdn.life/img/bing/today.jpg) | 当天壁纸直链（1920 × 1080），可直接放进 `<img>` |
| [`https://cdn.life/img/bing/latest.json`](https://cdn.life/img/bing/latest.json) | 当天壁纸的日期、标题和版权信息 |
| [`https://cdn.life/img/qq-music-lite.webp`](https://cdn.life/img/qq-music-lite.webp) | QQ 音乐简洁版图标（WebP） |

```html
<a href="https://cdn.life/img/bing">今日必应图片</a>
<img src="https://cdn.life/img/bing/today.jpg" alt="今日必应图片">
```

`.github/workflows/bing.yml` 每天 UTC 00:20 / 08:20 从必应接口同步当天壁纸，写入 `img/bing/today.jpg` 与 `img/bing/latest.json`。
图片版权归原作者，署名见 `latest.json` 的 `copyright` 字段。

## 许可

字体版权归原作者所有，六套字体均以 SIL Open Font License 1.1 授权，许可证全文随字体放在各自目录下：

| 字体 | 授权 | 版权 | 许可证文件 |
| --- | --- | --- | --- |
| Source Han Sans SC | SIL OFL 1.1，保留字体名 Source | © 2014-2025 Adobe | `font/SourceHanSansSC/LICENSE.txt` |
| Noto Sans SC | SIL OFL 1.1 | © 2014-2021 Adobe（Google 分发） | `font/NotoSansSC/LICENSE.txt` |
| WenYuan Sans SC | SIL OFL 1.1，保留字体名 WenYuan Sans / 文渊黑体 | © 2024-2026 Takushun Wu | `font/WenYuanSansSC-Regular/LICENSE.txt` |
| Maple Mono NF CN | SIL OFL 1.1 | © 2022 The Maple Mono Project Authors | `font/MapleMono-NF-CN-Regular/LICENSE.txt` |
| Sarasa Mono SC | SIL OFL 1.1 | © 2015-2025 Renzhi Li，部分 © Inter / Adobe / Google | `font/SarasaMonoSC-Regular/LICENSE.txt` |
| Google Sans Code | SIL OFL 1.1 | © 2025 The Google Sans Code Project Authors | `font/GoogleSansCode-Mono/LICENSE.txt` |

OFL 允许自由使用、修改与再分发（含商用），但要求：不得单独售卖字体文件、再分发时随附本许可证、
修改后的衍生字体不得继续使用原保留字体名。本仓库仅做原样分发，不对字体内容作任何修改或授权。
