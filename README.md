# JKS

I build offline browser tools for spreadsheets, JSON and CSS.

我把工作里容易出错的地方，做成了可以动手试的小工具。

## [收齐 · Shouqi](https://github.com/wjdjwh/shouqi) · Offline Excel review

**只换了一份 Excel，为什么两个部门都通过了？**

两组填了同一个单号。接收宣传组的修订稿后，收齐会重查整批，展陈组的原稿也能通过。你可以查谁没交、哪一格要改，最后按各组的有效稿汇总。

One team fixes a duplicate ID. Two teams pass review. Shouqi flags missing submissions, points to the original cells and rechecks every team when a file changes.

[**中文试用 ↗**](https://wjdjwh.github.io/shouqi/#zh)　[**Try in English ↗**](https://wjdjwh.github.io/shouqi/#en)　[38 秒演示与下载 · Videos & downloads](https://wjdjwh.github.io/shouqi/v0.3.0/download.html)　[源码 · Source](https://github.com/wjdjwh/shouqi)

<a href="https://wjdjwh.github.io/shouqi/#zh"><img src="https://raw.githubusercontent.com/wjdjwh/shouqi/v0.3.0/docs/preview.gif" width="520" alt="收齐操作演示 · Replacing one spreadsheet resolves a duplicate across two teams"></a>

## 更多工具 · More tools

| **RowTwin** | **JsonRoundtrip** |
| --- | --- |
| [![3 matching rows × 4 matching rows produce 12 pairs](examples/rowtwin.svg)](https://wjdjwh.github.io/rowtwin/)<br>Try the join example to preview row counts.<br>点「试合表示例」，看 12 行是怎么来的。<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/rowtwin/)　[Source · 源码](https://github.com/wjdjwh/rowtwin) | [![A JSON order ID changes its last digit from 3 to 2](examples/jsonroundtrip.svg)](https://wjdjwh.github.io/jsonroundtrip/)<br>Spot duplicate keys and changed numbers.<br>订单号读进再写出，为什么最后一位变了？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/jsonroundtrip/)　[Source · 源码](https://github.com/wjdjwh/jsonroundtrip) |

| **FlexRounds** | **CoverBounds** |
| --- | --- |
| [![A 320 px row redistributes from 240 and 80 to 260 and 60](examples/flexrounds.svg)](https://wjdjwh.github.io/flexrounds/)<br>Compare Flexbox math with live browser widths.<br>第一栏最小宽度改成 260，第二栏会怎样？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/flexrounds/)　[Source · 源码](https://github.com/wjdjwh/flexrounds) | [![A lighthouse stays clear of text on opposite sides of two layouts](examples/coverbounds.svg)](https://wjdjwh.github.io/coverbounds/)<br>Check if two layouts can share one crop.<br>标题从左换到右，灯塔还能完整露出来吗？<br><br>[**Try it · 试用 ↗**](https://wjdjwh.github.io/coverbounds/)　[Source · 源码](https://github.com/wjdjwh/coverbounds) |

All demos use fictional data. Files are processed in your browser.

所有示例均使用虚构数据。处理敏感资料时，建议先下载对应的 `index.html`，再断网打开。
