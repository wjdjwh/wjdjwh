# JKS

I build small tools for checking data and CSS layouts. Each one fits in a single HTML file.

我喜欢把容易出错的地方做成可以动手试的例子。点下方图片就能试用，也可以下载单个 HTML 文件离线使用。

| **RowTwin** | **JsonRoundtrip** |
| --- | --- |
| [![3 matching rows × 4 matching rows produce 12 pairs](examples/rowtwin.svg)](https://wjdjwh.github.io/rowtwin/)<br>Try the join example to preview row counts.<br>点「试合表示例」，看 12 行是怎么来的。<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/rowtwin/)　[Source · 源码](https://github.com/wjdjwh/rowtwin) | [![A JSON order ID changes its last digit from 3 to 2](examples/jsonroundtrip.svg)](https://wjdjwh.github.io/jsonroundtrip/)<br>Spot duplicate keys and changed numbers.<br>订单号读进再写出，为什么最后一位变了？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/jsonroundtrip/)　[Source · 源码](https://github.com/wjdjwh/jsonroundtrip) |

| **FlexRounds** | **CoverBounds** |
| --- | --- |
| [![A 320 px row redistributes from 240 and 80 to 260 and 60](examples/flexrounds.svg)](https://wjdjwh.github.io/flexrounds/)<br>Compare Flexbox math with live browser widths.<br>第一栏最小宽度改成 260，第二栏会怎样？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/flexrounds/)　[Source · 源码](https://github.com/wjdjwh/flexrounds) | [![A lighthouse stays clear of text on opposite sides of two layouts](examples/coverbounds.svg)](https://wjdjwh.github.io/coverbounds/)<br>Check if two layouts can share one crop.<br>标题从左换到右，灯塔还能完整露出来吗？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/coverbounds/)　[Source · 源码](https://github.com/wjdjwh/coverbounds) |

All four demos start with sample data. GitHub Pages serves the apps. Your files are processed in your browser.

四个示例都用虚构数据。涉及敏感资料时，建议先下载项目里的 `index.html`，断网后再打开。
