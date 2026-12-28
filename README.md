# スパロボF MOD 設計書＋プロンプト集（公開用）

PS版『スーパーロボット大戦F』／『F完結編』の改造について、設計の考え方と、AIに読ませて再現するためのプロンプト集です。

パッチやゲームデータは配布していません。各自が所有する正規版を用意し、自分の手元で作る形です。Sガンダム、サーバイン、ズワウス等の絵を導入したい人は別途『第4次スーパーロボット大戦S』の正規版が必要です。

目指す形は2つです。システム機能だけ欲しい人は、欲しい機能を選んでAIに読ませるだけ。ユニットやパイロットは、AIとの対話で自分の好みに合わせて自由に変更できること。

## 読まずに使う（コピペ用ページ）
設計書を読まなくても、欲しい機能を選んでプロンプト全文をコピーし、AIへ貼れるページを用意しています。GitHub Pagesで公開した場合はトップページがそれです。リポジトリ内では [`index.html`](index.html) がそのファイルです。

## まず読む（最短ルート）
迷ったらこの3つだけ読めば大丈夫です。
1. [事前準備：AIは何を使うか](docs/ai_setup.md) … 主担当1人＋検算1人の体制を作る
2. [プロンプト17：移植土台](prompts/17_port_foundation.md) … 移植版を作る場合の土台。システム機能だけ欲しい人は飛ばしてよい
3. 欲しい機能のプロンプトを1つ選んでAIに読ませる（[プロンプト集](prompts/README.md)）

詰まったら [落とし穴集](docs/pitfalls.md)、完成判定は [合格条件チェックリスト](docs/checklist.md)、言葉が分からなければ [用語集](docs/glossary.md) を見てください。

## 設計の考え方
- [百式分離](docs/sample_hyakushiki.md)
- [挑発1ターン](docs/taunt.md)
- [ブースター地形ボーナス](docs/booster.md)
- [戦闘スキップ数字表示](docs/battle_skip.md)

## 総論（変更の仕方）
- [ユニット変更](docs/unit.md)
- [パイロット変更](docs/pilot.md)
- [武器変更](docs/weapon.md)
- [システム変更・改造と容量](docs/system_capacity.md)
- [システム変更・戦闘と表示](docs/system_battle.md)
- [底力](docs/sokojikara.md)
- [絵の差し替え](docs/gfx.md)
- [難易度調整](docs/difficulty.md)
- [部下AI検算運用](docs/buka_ai.md)
- [武器表示漏れと全件監査](docs/hidden_weapon.md)

需要の中心はシステム部分だと思われます。ユニットとパイロットは個人の趣味嗜好で作る方が需要があるため、プロンプトはやり方中心で、設定は自由にできる形にしています。

- [English summary](README.en.md)

## その他
- [FAQ](docs/faq.md)
- [免責・利用条件](docs/disclaimer.md)
