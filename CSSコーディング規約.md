こちらは汎用的なコーディング規約です。 

プロジェクトごとに指定のコーディング規約がある場合、そちらに準拠してください。

# CSS概略
* 基本的な仕様は[W3C](https://www.w3.org/Style/CSS/current-work)に準じる。

### 記法・環境
* プロジェクトの指定がない限りはSCSSでの記法を採用する。
* 既存プロジェクトの場合、リポジトリのReadMeやpackage.json等を参照し、同一環境にてコーディングする。

### バージョンサポート
* 主要ブラウザの最新10バージョンまでを対象とする。
* 後述のpostcss-preset-envにて指定する。

### インデント
* 半角2文字とする。

## SCSS
* 特に指定のない場合、GulpでDart Sassによりコンパイルする。
* .cssのアウトプット形式はexpandedとする。
* .min.cssのアウトプットはcleanCSSを使用する。

### 推奨ライブラリ
* PostCss
  * postcss-preset-env `browsers: ['last 10 version']`
  * cssDeclarationSorter　`smacss`
  * mqpacker
* cleanCSS

### ファイル構成
* smaccsとする

**例**
```
stylesheets
∟ base
   ∟ _base.scss
   ∟ _mixin.scss
   ∟ _reset.scss
   ∟ _utility.scss
∟ font
   ∟ _font_web.scss
   ∟ _font_embed.scss
∟ layout
   ∟ _layout.scss
∟ module
   ∟ _module_sidebar.scss
   ∟ _module_breadcrumbs.scss
   ∟ _module_article.scss
application.scss
```
## メディアクエリ
* 特に指定のない限り以下で区分する

```
$breakpoints: (
    'sp': 'screen and (min-width: 300px)',
    'tab': 'screen and (min-width: 481px)',
    'pc': 'screen and (min-width: 1025px)',
    'xl': 'screen and (min-width: 1200px)',
) !default;

@mixin mq($breakpoint: pc) {
    @media #{map-get($breakpoints, $breakpoint)} {
        @content;
    }
}
```

## CSSのリセット
* reset.cssを使う。
  * nomalizeは使用しない。



## 具体的な記述例
* モバイルファーストで記述する。
* mixinはセレクタ内にまとめて記述する。
* セレクタにおいて最後のプロパティであってもセミコロンをつける。

**NG**
```
.hoge-list__item {
  margin: 16px 0;
  padding: 0 12px;
}

.hoge-list__item {
  @include mq() {
    padding: 0
  }
}
```

**OK**
```
.hoge-list__item {
  margin: 16px 0;
  padding: 0 12px;
  @include mq() {
    padding: 0;
  }
}
```

# 命名規則
## class
* 単語はハイフンケースで繋ぐ。
* 一般的に意図が伝わらない単語の省略はしない。
  * [命名に使用する単語の参考例](https://qiita.com/pugiemonn/items/eaa597b79fe59a1f1506)
* Block Element Modifier（BEM）で命名する：
  * [BEM公式ドキュメント](https://bem.info/en/methodology/quick-start/)
  * [参考リンク](https://zenn.dev/nagan/articles/dac6fa662f4dab)

**例**
```
<form class="search-form">
  <button class="search-form__button">
    <span class="search-form__text">Search</span>
  </button>
</form>

<section class="result-container">
  <ul class="result-container__article-list article-list">
    <li class="article-list__item">
      <h3 class="artcile-list__title">fuga</h3>
      <img class="artcile-list__thumb">
      <time class="artcile-list__create-date" datetime="2026-04-02">2026/04/02</time>
      <time class="artcile-list__update-date" datetime="2026-04-02">2026/08/09</time>
    </li>
  </ul>
</section>
```

### ベンダープレフィックス
* 前述のPostCSSで付与する。
* 特筆してベンダープレフィックスを指定したい場合はmixinを使う。

### プロパティの省略と0
* margin,paddingなど
  * やむを得ない事由がない限り、ショートハンドで記述する。
* background
   * 表現上の事由がない限りプロパティをまとめて記述する。
* 0pxではpxを省略する。
* 0未満の値では0を省略する。

**NG**
```
.hoge-container {
  margin: 16px 0px 20px 0px;
  padding-top: 20px;
  padding-right: 20px;
  padding-bottom: 40px;
  background-image: url("hoge.jpg");
  background-repeat: no-repeat;
  background-size: cover;
  font-size: 0.6rem;
}
```

**OK**
```
.hoge-container {
  margin: 16px 0 20px;
  padding: { // 事由がない限りは　padding: 20px 20px 40px 0;  とすること
    top: 20px;
    right: 20px;
    bottom: 40px;
  }
  background: url("hoge.jpg") no-repeat / cover;
  font-size: .6rem;
}
```
### 補足 Blockの余白について
* プロジェクトのサイト規模が中小のため必須ではないが、BEMのMIXに基づいてブロックそのものには余白をつけず、ブロックでありエレメントである要素として余白を設定する。
  * [参考リンク](https://sugimoblog.com/cssbem/)


# 色
* HEX値での記述とする。
* `rgba`指定の場合もHEXで記述する。（コンパイル時にrgbで出力させる）
* 省略可能な場合ショートハンドで記述する。

**NG**
```
.hoge-container {
  color: rgba(255,255,255,0.8);
  background: #FFFFFF;
}
```

**OK**
```
.hoge-container {
  color: rgba(#000, .8);
  background: #FFF;
}
```
# 単位
* レイアウト上の制限などがある場合を除き、相対値の使用を基本とする。
   * ユーザビリティのためzoom や transform: scale()でのユーザ設定拡大率の打ち消しは行わない。
   * レイアウトの崩壊を防ぐことを目的とするもので、ユーザによる拡大縮小による影響を受けないような要素（余白等）はpx指定でもよい。

# 文字
* レイアウト、仕様上の制限がない限りは16px相当を基本サイズとする。

# 禁則事項

## important!を使用しない
* 外部ライブラリ等で使用を強制される場合のみに留める。
   * 外部ライブラリとの干渉を上書きしたい意図であればなるべくクラスタの指定で解決する。

## idを使用しない
* idセレクタはjsのみの使用とし、装飾目的では使用しない。
