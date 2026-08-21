# HTMLコーディング規約

こちらは汎用的なコーディング規約です。
プロジェクトごとに指定のコーディング規約がある場合、そちらに準拠してください。

---

## 1.1 HTMLバージョン 

HTML Living Standardに準ずる 

[MDN Web Docs HTML: HyperText Markup Language](https://developer.mozilla.org/ja/docs/Web/HTML)


***
 

## 1.2 マークアップの検証 

HTML Living Standardに準ずるマークアップをする。 

検証には[Nu Html Checker](https://validator.w3.org/nu/#textarea)を用いて、"Error"および"Warning"判定の無いページを作成する。 

ただしNu Html CheckerはHTML5に対するバリデーションであり、Living Standardの推奨する仕様と異なる場合があるのでその場合はLiving Standardに従う。 

 

## 1.3  コーディング

文章構造を理解し、要素本来の仕様・用途に従ったコーディングをする。 

* div要素やspan要素などのそれ自体が意味を持たない要素は、あくまでレイアウトの補助として使用する。 

* Table要素はレイアウト目的での使用はNGとし、表データとしての使用のみとする。また可能な限り代替としてdl要素の使用を検討する。 

* セクション関連のタグ（header,footer,nav,section,aside,article）は文脈に合わせて使用する。 


NG 
```
<div class="title-container">
  <div class=”title”>タイトル</div> 
</section>
```
OK 


```
<section class="title-container">
  <h1 class=”title”>タイトル</h1> 
</section>
```

 
## 1.4 一般的な書式ルール 

コードの可読性の担保のため、HTML構造に合わせて必ずインデントを施す。 

インデントには半角スペース2つを使用する。 
