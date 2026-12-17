# JSRUN 0.90

JSRUNは、MSX-DOS2／Nextorで動作する80桁表示の日本語SofaRunファイラーです。日本語ファイル名のROM・DSKを一覧から選び、SofaROM・SofaRunItで起動できます。

## 動作環境

- MSX-DOS2またはNextor 2.xのDOS 2モード
- 日本語表示には漢字ROMが必要です。漢字ROMがない機種では英語で表示します。
- ROM・DSKの起動には、別途SofaROM（`SROM.COM`）とSofaRunIt（`SRI.COM`）が必要です。

## 主な特長

- ZIP内のROM・DSKを選んで展開できます。連番の複数枚組DSKは1項目にまとめ、番号順に展開・連結して起動できます。
- JSRUN単体でノンインターレースの日本語表示に対応します。インターレース表示には、[JDISP](../JDISP/) をマッパーRAMに常駐させて使用します。
- 0.90では、SofaROM・SofaRunItへ追加の起動オプションを指定できません。

## スクリーンショット

| <img src="images/rom-list.png" alt="ZIP内の日本語ROM一覧" width="300"><br>ZIP内の日本語ROM一覧 | <img src="images/multi-disk-list.png" alt="連番DSKをまとめた一覧" width="300"><br>連番DSKをまとめた一覧 |
| :---: | :---: |
| <img src="images/mixed-disk-list.png" alt="単独DSKと複数枚組の混在" width="300"><br>単独DSKと複数枚組の混在 | |

## ダウンロード

[JSRUN 0.90のダウンロードページ](https://github.com/itoh-dev/MSX/releases/tag/JSRUN-v0.90)

配布ZIPは `JSRUN-090.Zip` です。導入手順と使用方法は、同梱の `READMEJA.TXT` をご覧ください。
