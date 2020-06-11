# 目的
開発を行うにあたり、CSSの規約などをまとめる。

# 目次
* [コーディングスタイル](#コーディングスタイル)
  - [フォーマット](#フォーマット)
  - [省略](#省略)
  - [コメント](#コメント)
* [命名規則](#命名規則)
  - [採用するCSS構成案](#採用するCSS構成案)
  - [ベース](#ベース)
  - [レイアウト](#レイアウト)
  - [モジュール](#モジュール)
  - [ステート](#ステート)
  - [テーマ](#テーマ)
  - [ファイル名](#ファイル名)
* [共通の定義・処理](#共通の定義・処理)
  - [_variables.scss](#_variables.scss)
  - [mixin](#mixin)
  - [function](#function)
  - [色の取得](#色の取得)
  - [hoverの設定](#hoverの設定)
  - [メディアクエリの設定](#メディアクエリの設定)
* [禁止事項](#禁止事項)
  - [SASS記法での記載](#SASS記法での記載)
  - [IDセレクタの使用](#IDセレクタの使用)
  - [ルートのモジュールをプレフィックスとして継承していない部品の作成](#ルートのモジュールをプレフィックスとして継承していない部品の作成)
  - [ファイルをまたぐextendの使用](#ファイルをまたぐextendの使用)
  - [過度にネストされたルールセットの作成](#過度にネストされたルールセットの作成)
  - [HTMLのスタイル属性でのスタイリング](#HTMLのスタイル属性でのスタイリング)
* [非推奨事項](#非推奨事項)
  - [要素型セレクタの使用](#要素型セレクタの使用)
  - [属性セレクタの使用](#属性セレクタの使用)
  - [外部ライブラリなどのクラスへのスタイルの定義](#外部ライブラリなどのクラスへのスタイルの定義)
***

# コーディングスタイル
## フォーマット
* インデントは4スペース
  - [.editorconfig](https://editorconfig.org/)で共通化を測る。
* プロジェクトによって決まりがある場合は従うこと
* 1行につき1定義
  - 複数のプロパティには必ず改行を入れる。
  - 複数のセレクタには必ず改行を入れる。

``` alert.scss
（悪い例）
h1, h2, h3 {
    font-size: 1.6rem; font-weight: bold;
}
```
``` alert.scss
（良い例）
h1,
h2,
h3 {
    font-size: 1.6rem;
    font-weight: bold;
}
```

* styleの設定
  - 波括弧 `{`の直前には半角スペース。
  - 波括弧 `{`の直後、`}`の直前で改行を入れる。
``` alert.scss
（悪い例）
.alert {　font-size: 1.6rem;　}
```
``` alert.scss
（良い例）
.alert {
    font-size: 1.6rem;
}
```

* プロパティの設定
  - コロン直前の半角スペースは削除。
  - コロン直後には半角スペース。
  - セレクタの前後には半角スペース。
  - 最後にはセミコロンを記述する。
``` alert.scss
（悪い例）
.alert {
    font-size :1.6rem;

    >.alert-title {
        font-size :1.2rem
    }
}
```
``` alert.scss
（良い例）
.alert {
    font-size: 1.6rem;

    > .alert-title {
        font-size: 1.2rem;
    }
}
```

* 空のルールは記述しない。
* 小文字で記述する。
``` alert.scss
（悪い例）
.alert {
    font-size: 1.6rem;

    + .ALERT-TITLE {
    }
}
```
``` alert.scss
（良い例）
.alert {
    font-size: 1.6rem;
}
```

* SCSS記法で記述する。
* チェインケース（ケバブケース）で記述する。
``` alert.scss
（悪い例）
.alert_title {
    font-size: 3.2rem;
}
.alertText {
    font-size: 1.6rem;
}
```
``` alert.scss
（良い例）
.alert-title {
    font-size: 3.2rem;
}
.alert-text {
    font-size: 1.6rem;
}
```
* ルートのモジュール名称（.alert）直下は`& &-`と記述し、影響範囲をalertモジュール内に限定する。
``` alert.scss
（悪い例）
.alert {
    font-size: 1.6rem;

    &-title {
        font-size: 1.4rem;
    }
}
```
``` alert.css
（展開後のCSS）
.alert {
    font-size: 1.6rem;
}
.alert-title {
    font-size: 1.4rem;
}
```
``` alert.scss
（良い例）
.alert {
    font-size: 1.6rem;

    & &-title {
        font-size: 1.4rem;
    }
}
```
``` alert.css
（展開後のCSS）
.alert {
    font-size: 1.6rem;
}
.alert .alert-title {
    font-size: 1.4rem;
}
```

## 省略
* 単位の省略
  - 値が0ならば単位は省略する。
* 小数点の頭の「0」の省略
* URI値の引用符の省略
* 色の指定の省略
  - 色指定は16進数6桁で記述する。
  - 省略できるものは3桁に省略する。
  - 英字は小文字を使用する。

``` hero.scss
（悪い例）
.hero {
    background: #FFFFFF url('/images/common/bg_hero.png');

    margin: {
        top: 0rem;
        bottom: 0.5rem;
    }
}
```
``` hero.scss
（良い例）
.hero {
    background: #fff url(/images/common/bg_hero.png);

    margin: {
        top: 0;
        bottom: .5rem;
    }
}
```

## コメント
* Sassのコメントを使用する。

``` hero.scss
（悪い例）
.hero {
    /* CSSのコメントは使用しない */
    background: #fff url(/images/common/bg_hero.png);
}
```
``` hero.scss
（良い例）
.hero {
    // Sassのコメントを使用します
    background: #fff url(/images/common/bg_hero.png);
}
```

# 命名規則
## 採用するCSS構成案
  - [SMACSS](http://smacss.com/ja)
  - [ドキュメント](http://smacss.com/files/smacss-ja.pdf)

## ベース
  - リセット系のCSS
      + 案件によって適切に使い分けること。
  - サイト全体に関わるようなデフォルトの設定
      + [_generic.scss]()に定義

## レイアウト
  - レイアウトのため（位置や配置）のルールを指定（width, margin, paddingなど）
  - プレフィックスとして`l-`をつける。
  - 「見出し」など、そのモジュールが必ず同じmarginと共に使用される場合は、モジュール自体にレイアウト（margin）を指定することも可。

``` l-grid.scss
.l-grid {
    &-01 {
        width: ~%;
    }

    &-02 {
        width: ~%;
    }

    // 省略

    &-11 {
        width: ~%;
    }

    &-12 {
        width: ~%;
    }
}
```

## モジュール
  - 再利用可能な要素
  - タグが変更されても再利用できるように考えて構成する。
      + h1 buttonなど要素型セレクタで指定することは出来るだけ避ける。
  - サイト内のどこに置いても再利用できるように考えて構成する。
      + 構造に依存するような定義は避ける。
  - 意味・意図を考え、クラス名をつける。
      + 下記の例ではエラー時のスタイルを適用しているが、赤文字だからalert-redなどと命名してしまうと、文字色などが変更になった時に対応できない。
      + 出来るだけ変更が起きても修正が不要な命名にしておく。

``` alert.scss
.alert {
    $root: &;

    // .alertモジュールの定義は省略

    // バリデーションエラー時の定義
    &#{$root}-error {
        border-color: red;

        #{$root}-massage {
            color: red;
        }
    }

    & &-message {
        font-size: 1.4rem;
    }
}
```

## ステート
  - JavaScriptなどにより、モジュールの状態を変更するクラス
  - プレフィックスに`is-`をつける。
  - ステートのクラスはその状態になることが望ましいはずなので、!importantの使用も可。

## テーマ
  - あるテーマに沿ってサイトの全体・または一部を変更するためのクラス
  - プレフィックスに`theme-`をつける。

``` theme-english.scss
.theme-english {
    font: {
        size: 1.4rem;
        family: ~;
    }
}
```

## ファイル名
  - 分割ファイルは`_`から始まるファイル名にする。（パーシャル）
    - ex）_header.scss, _footer.scss
  - コンパイルしても、分割ファイル自体の個別のCSSが生成されなくなる。

``` app.scss
// インポートするとき _ と 拡張子 は省略できる
@import "header";
```

# 共通の定義・処理
## _variables.scss
 - 全体で何度も使用するような共通の変数は[_variables.scss](s)にまとめる。
## mixin
 - 全体で何度も使用するような共通の処理はmixinなどにまとめる。
 - [mixins]()にファイル単位でまとめて管理する。


``` font-hiragino.scss
// ヒラギノフォントを適用するmixin
@mixin font-hiragino($type) {
    @if($type=='w6') {
        font-family: unquote("'ヒラギノ角ゴ Pro W6', 'HiraKakuPro-W6', 'Hiragino Kaku Gothic ProN', '游ゴシック  Medium', meiryo, sans-serif");
        font-weight: bold;
    } @else {
        font-family: $font-family-base;
    }
}
```

## function
 - 全体で何度も使用するような共通の処理はfunctionなどにまとめる。
 - mixinと比べ、加工（px→remに変換したり）したりエラーを投げたりする処理がある。
 - [functions]()にファイル単位でまとめて管理する。

``` get-color.scss
// $colorsで定義してあるmapから、カラーコードを返す関数
@function get-color($color) {
    @if map-has-key($colors, $color) {
        @return map-get($colors, $color);
    } @else {
        @error 'does not exist #{$color} in $colors';
        @return null;
    }
}
```

## 色の取得
 - 色の取得は[_get-color.scss]()を用いて取得する。
 - 色の参照はこのAPIを用いてのみ取得することで、定義ファイルを見ればサイトで使用しているカラーが全て把握できる。

``` btn.scss
.btn {
    $root: &;

    $#{$root}-primary {
        color: get-color(primary);
    }
}
```

## hoverの設定
 - hoverの設定は[_hover.scss]()を用いて設定する。
 - hoverの設定はこのAPIを用いてのみ設定することで、サイト全体のhoverの挙動を一箇所で管理できる。

``` btn.scss
.btn {
    @include hover;
}
```

## メディアクエリの設定
 - メディアクエリの設定は[_mq.scss](https://github.com/dropsystemcojp/pj_pasona_fortune2/blob/develop/src/resources/sass/common/mixins/_mq.scss)を用いて設定する。
 - メディアクエリの設定はこのAPIを用いてのみ設定することで、定義ファイルを見ればサイトで使用しているブレイクポイントが全て把握できる。

``` btn.scss
.btn {
    width: 20rem;

    @include mq(sp) {
        width: 100%;
    }
}
```

# 禁止事項
## SASS記法での記載
  - 波括弧 `{}` を使用せず、インデントでブロック階層を表す記法。
  - 見通しが悪く、直感的ではない。
  - 今はSCSSの方が主流。
``` alert.sass
（悪い例）
// SASS記法
.alert
    font-size: 1.6rem

    & &-title
        font-size: 1.4rem
```
``` alert.scss
（良い例）
// SCSS記法
.alert {
    font-size: 1.6rem;

    & &-title {
        font-size: 1.4rem;
    }
}
```

## IDセレクタの使用
  - 再利用可能ではなくなる。
  - 詳細度が非常に高く、打ち消せない。
  - 打ち消すためには`!important`などを用いることになり、さらに打ち消すためにはより強い定義で打ち消す必要があり、泥沼化してしまう。
  - 例外として、サイドバーやヘッダーなどのページに一つしかない要素なら可。
``` _title-secondary.scss
（悪い例）
.title-secondary {
    body#one-column & {
        // 定義は省略
    }
}
```
``` media.scss
（良い例）
#sidebar {
    // 定義は省略
}
```

## ルートのモジュールをプレフィックスとして継承していない部品の作成
  - titleモジュールが他の開発者によって定義されていた場合に衝突する。
  - CSS本来の機能として、カプセル化という概念がないので、命名規則などで擬似的にカプセル化を行うしかない。

``` media.scss
（悪い例）
.media {
    // 定義は省略

    & title {
        // 定義は省略
    }
}
```
``` media.scss
（良い例）
.media {
    // 定義は省略

    & &-title {
        // 定義は省略
    }
}
```

## ファイルをまたぐextendの使用
  - extendはどんなスタイルになるのか、その場で把握することが困難なため。
  - 元のファイルを開いてその定義を探す必要がある。
  - 出力されるCSSをイメージすることが難しい。
  - 例外として、同ファイル内での定義は可。

``` btn.scss
.btn {
    -webkit-appearance: none;
    appearance: none;
    font-size: 1.4rem;
    line-height: 1.5;
    border: {
        width: 1px;
    }
}
```
``` tab.scss
（悪い例）
.tab {
    & &-item {
        @extend .btn;
    }
}
```
``` tab.scss
（良い例）
.tab {
    %cmn-shadow {
        box-shadow: 0 0 0 .3rem rgba(0, 0, 0, .2);
    }

    & &-item {
        // %cmn-shadowはtab.scssの中にカプセル化されている（ファイルをまたいでいない）
        @extend %cmn-shadow;
    }

    & &-btn {
        // %cmn-shadowはtab.scssの中にカプセル化されている（ファイルをまたいでいない）
        @extend %cmn-shadow;
    }
}
```

## 過度にネストされたルールセットの作成
  - 詳細度が高まるため。
  - 可読性が著しく低下するため。
  - 部品の名称がどんどん長くなるため。
  - レンダリング速度の低下。

``` tab.scss
（悪い例）
.tab {
    & &-inner {
        &-content {
            &-body {
                &-title {
                    // 定義は省略
                }
            }
        }
    }
}
```
``` tab.scss
（良い例）
.tab {
    & &-title {
        // 定義は省略
    }
}
```

## HTMLのスタイル属性でのスタイリング
  - 詳細度が高まるため。

``` index.html
<div class="alert" style="display: none;">
    <strong>ログインIDまたはパスワードが間違っています。</strong>
</div>
```
``` alert.scss
（良い例）
.alert {
    display: none;
}
```

# 非推奨事項
## 要素型セレクタの使用
  - スタイルの衝突が発生する可能性が高い。
  - クラスセレクタで定義するようにする。
  - 例外として、_generic.scssなどのベースルールで使用する場合は可。

``` card.scss
（悪い例）
div {
    h3 {
        // 定義は省略
    }
}
```
``` card.scss
（良い例）
.card {
    & &-title {
        // 定義は省略
    }
}
```

## 属性セレクタの使用
  - クラスセレクタに比べて詳細度が高い。
  - クラスセレクタで定義するようにする。
  - 例外として、ライブラリなど使用している関係でクラスを付与できなかったりする場合は可。

``` tooltip.scss
（悪い例）
.tooltip {
    // 定義は省略

    &[data-position="top"] {
        // 定義は省略
    }
}
```
``` tooltip.scss
（良い例）
.tooltip {
    $root: &;

    // 定義は省略

    &#{$root}-position-top {
        // 定義は省略
    }
}
```

## 外部ライブラリなどのクラスへのスタイルの定義
  - SMACSSの命名に当てはまらずに、他の作業者が混乱する可能性がある。
  - ライブラリの仕様上、どうしても止むを得ずに記載する場合はコメントなどでその旨を明記すること。
  - 新規にクラスを振ることで回避できるなら、新規のクラスを付与すること。（良い例のcarousel-slider）

``` carousel.scss
（悪い例）
.carousel {
    .slick-slider {
        // 定義は省略
    }
}
```
``` carousel.scss
（良い例）
.carousel {
    & &-slider {
        // 定義は省略
    }
}
```