# xsl-viewer-html

HTML ファイルひとつで、電子公文書が入った XSL ファイル入りの ZIP ファイルを展開し表示します。
ブラウザ組み込みの `XSLTProcessor` 廃止に対応し、WebAssembly 版 XSLT 1.0 エンジン（[xslt-polyfill](https://github.com/mfreed7/xslt_polyfill) / `libxslt`）を使用しています。

- 標準版

https://sorakumo001.github.io/xsl-viewer-html/

- PDF変換機能版

https://sorakumo001.github.io/xsl-viewer-html/pdf

## 使い方

Chromium系のブラウザでZIPファイル、もしくは展開したファイルをまとめてドラッグドロップすると、以下のように表示されます

![screenshot](document/image.png)
