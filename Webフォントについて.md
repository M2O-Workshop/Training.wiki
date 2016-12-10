<!--
<link href="css/style.css" rel="stylesheet"></link>
-->

***

### １．Webフォントについて  

<p class="sample4">
サンプルアプリのjsug-shopではWebフォントを採用している。  
2011年から策定が進められているCSS3で実装された新しい技術で、  
Webアプリ内や内外のサーバーに配置されたフォントファイルにて  
HTML上でのテキスト表示が可能となる。  
<br/>
結果として、Webアプリにおけるデザインの自由度が飛躍的に高まる。  

従来のCSS2.1まではクライアント（Webページを見るPC）に  
インストールされたフォントファイルのみが表示可能であったため、  
自ずとOSプリセットフォントが前提となり大きな制約となっていた。  
</p>

***

### ２．各種フォントのサンプル  

<p class="sample9">
以下にフォントの各種サンプルを提示する。  
</p>

<p class="sample1">
　・ MSゴシック（プリセットフォント）  
　「スタイルシートでＭＳ ゴシックを指定。1234567890ABCDEFG.」
</p>
<p class="sample2">
　・ＭＳ 明朝（プリセットフォント）  
　「スタイルシートでＭＳ 明朝を指定。1234567890ABCDEFG.」
</p>
<p class="sample3">
　・メイリオ（プリセットフォント）  
　「スタイルシートでメイリオを指定。1234567890ABCDEFG.」
</p>
<!--
<p class="sample4">
　・HuiFont29（Webフォント）  
　「スタイルシートでHuiFont29を指定。1234567890ABCDEFG.」
</p>
<p class="sample5">
　・ラノベPOP（Webフォント）  
　「スタイルシートでラノベPOPを指定。1234567890ABCDEFG.」
</p>
-->
***

### ３．Webフォントのメリットデメリット  

<p class="sample8">
 【メリット】  
 ・フォント表示がクライアント環境に依存しにくい。  
 ・Web上にフリーのフォントが多数公開されている。  
 ・デザイン面で凝ったフォントが多く、表現の幅が広がる。  
<br/>
 【デメリット】  
 ・サーバーからフォントを取得するため、画面表示が重くなる。  
 ・有料、もしくはフリーだが使用ライセンスに制約のあるフォントも多い。  
 ・用意されている文字数（水準）も原則として少ない。  

</p>
<p class="sample6">
 ⇒ 視認性や機能性を考慮しつつ、場面や状況次第で使い分けることが重要。
</p>

  ***

### ４．Webフォントの使用方法  

<p class="sample7">
WebフォントはCSS3とセットで使用する。  
まずは以下のようにcssに@font-faceを記述し  
参照名（font-family）やフォントファイルの位置（src）等を定義する。  
<br/>
「@font-face」定義は1つのcssファイルに複数個を定義して良い。  
また、srcはサーバーパスの他、WebのURLを指定することが可能。  
</p>

```css
@font-face {
  font-family: 'NotoSansCJKjp';
  src: url('../fonts/NotoSansCJKjp-Medium.otf');
}
```
<p class="sample7">
続けて、定義したfont-faceを同じスタイルシート上で参照する。
</p>

```css
p.test01 {
	font-family: 'NotoSansCJKjp',sans-serif;
}
```
<p class="sample7">
最後に、HTMLファイル上のタグへ当該Objectをひもづける。
</p>

```HTML
<p class="test01">フォントのサンプルです。</p>
```

***

### ５．補足  

<p class="sample10">
Webフォントの詳細については以下URLを参照のこと。  
[CSSのWebフォント指定に関する考察 2016年版]http://www.6666666.jp/design/20160218/  
<br/>
<!--
なお、当ページの本文は以下のフリーフォントを使用して記述した。
<br/>
・HuiFont29(http://hp.vector.co.jp/authors/VA039499/)  
・ラノベPOP(http://www.fontna.com/blog/1706/)  
・GenJyuuGothicL-Monospace-Heavy(http://jikasei.me/font/genjyuu/)  
・KTEGAKI(http://font.spicy-sweet.com/)  
・rounded-mplus-1mn-regular(http://jikasei.me/font/rounded-mplus/)  
・TanukiMagic(http://forest.watch.impress.co.jp/library/software/tanukimagic/)  
・NotoSansCJKjp-Light(http://www.google.com/get/noto/#sans-jpan)  
※Webフォント使用時は配布元のライセンスや使用条件を必ず確認すること。  
</p>
-->
***
