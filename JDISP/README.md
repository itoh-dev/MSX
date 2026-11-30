
＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋

＋　　　　　　　JDISP 1.00 ー MSX 日本語表示ドライバ　　　　　　　 　＋

＋　for MSX2/2+/TurboR/1chipMSX & MSX-DOS1/2/Nextor　　　　　　＋

＋　　　　　　　　　　　　　　　　　　　（要漢字ROM）　　　　　　　＋

＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋＋

JDISPは、MSX-DOSやNextorのコマンド画面で日本語を高速に表示する常駐ドライバです。MSX-BASICに戻って `CALL KANJI` を実行する手順を省き、DOS上から日本語表示を有効にできます。

## 動作環境

| 項目 | 対応環境 |
| --- | --- |
| 対応機種 | MSX2 / MSX2+ / MSX turbo R / 1chipMSX
| 対応OS | MSX-DOS 1 / MSX-DOS 2 / Nextor
| 必要なもの | 対応する漢字ROM またはHBI-J1等の日本語カートリッジ

## 主な特長

DOSで日本語のファイル名を確認したいときや、`TYPE` で日本語の
テキストを読みたいときに、JDISPが使えます。DOSのコマンド画面から
起動するだけで日本語を表示できるので、BASICに戻って
`CALL KANJI` を実行する手間が省けます。

日本語の描画は、標準の `CALL KANJI` より高速です。
但し、日本語入力機能は含まれていません。
JDISPは日本語表示専用です。日本語を入力する場合は、`CALL KANJI` で標準の日本語環境に切り替え、MSX-JEをご利用ください。


また、表示はインターレースが基本ですが、ノンインターレースにも対応しています。

Nextorでは、JDISPをマッパーRAMに常駐させることで、ほかの
プログラムが使うメモリ（TPA）をできるだけ広く残せます。

- [JDISPの対応環境と主な特長](https://github.com/itoh-dev/MSX/tree/main/JDISP)
- [JDISP 1.00のダウンロードページ](https://github.com/itoh-dev/MSX/releases/tag/JDISP-v1.00)
