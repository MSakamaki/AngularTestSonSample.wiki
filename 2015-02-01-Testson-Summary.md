テストソンまとめ
----

2015/02/01に@mixi様で開かれたテストソンの資料まとめです。


## チームA

[リポジトリ](https://github.com/shunjikonishi/AngularTestSonSample)

## チームB

ツールの使い方と学習から開始
テストしやすいようにリファクタしつつ、カバレッジ率意識しながら作業

[リポジトリ](https://github.com/jooohn/AngularTestSonSample/tree/develop)


#### 発表資料(KPT)

##### Keep

 + モジュール化すると、ユニットテストしやすい
 + チーム作業はとても良かった
 + e2eテストがオールグリーンだと気持ちいい

##### Problem

 + そもそものノウハウ不足
   + Karma, protractor, Jasmineなどのどんなものかイメージがついていない。
   + Protractorがよくわからない
   + パターン別のベストプラクティスがまとまっていない
     + 例)controller, facrtory, $httpを混ぜた場合など
 + E2Eテストを作るのに時間がかかる
 + Viewに依存しているE2Eの多言語化対応
 + gitの扱い(チーム作業の環境)

##### Try

 + e2eのテスト実行時間が結構長いので、テストスウィートをちゃんと切り分けて、平行して実行できるか調べて見る
 + 複雑なテストを書かなくていいほど、シンプルにする。

## チームC

AngularJS（とそのテスト）の経験がある人はおらず、手探りに試行錯誤しつつ進む。

[リポジトリ](https://github.com/yusuke-nozoe/AngularTestSonSample/tree/nozoe)

[参加していただいた@yusuke_nozoeさんのブログ](http://yusuke-nozoe.hatenablog.com/entry/2015/02/01/202822)

## チームD

テストしやすいリファクタリングとは、という話し合いからアプローチ、
成果物としてテストしやすいコードにするためにはと言うスライド

[チームD発表資料](https://drive.google.com/file/d/0Bwz0REXLtGT2Yk83WmFISjRNUG8/preview)


