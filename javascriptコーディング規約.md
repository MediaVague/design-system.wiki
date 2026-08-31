# javascriptコーディング規約

こちらは汎用的なコーディング規約です。

プロジェクトごとに指定のコーディング規約がある場合、そちらに準拠してください。

## コードスタイル
下記サイト参照
* [Airbnb JavaScript Style Guide](https://github.com/airbnb/javascript)
([日本語](https://mitsuruog.github.io/javascript-style-guide/))
* [https://google.github.io/styleguide/javascriptguide.xml](https://google.github.io/styleguide/javascriptguide.xml)
([日本語](https://w.atwiki.jp/aias-jsstyleguide2/pages/1.html))

## スクリプトの実装
* javascriptは`.js`の外部ファイルとして実装する。
  * HTMLへの埋め込み、インラインイベントハンドラを禁止する。
* HTMLへは必要な`.js`ファイルのみを読み込む。

 ## DOM

### フック
* id要素をjavascriptのフックとする。
  * id要素はキャメルケースで記述する。
  * id要素の命名は既存画面での使用有無を確認し一意とする。
    * 多画面において同一の機能である場合この限りではない

## 外部ライブラリ

### ライブラリの選定
* 実装しようとする機能要件を満たすライブラリが既存画面において使用されていないかを確認し、該当するライブラリが存在する場合はそのライブラリで実装をする。
* 新しくライブラリを導入する場合は下記の項目を確認し、責任者の許可をもって導入する。
  * ライセンス
     * 有償 / 無償、商用利用可否　
  * セキュリティ
     * 過去にインシデントが起きていないか
  * パフォーマンス
     * サイトパフォーマンスに負荷を与えないか


