# 目的
開発の効率アップのための操作方法などまとめる。

# 目次
* [概要](#概要)
  - [各パネルについて](#各パネルについて)
  - [起動方法](#起動方法)
* [Elements](#Elements)
  - [スタイルの確認](#スタイルの確認)
  - [イベントリスナーの確認](#イベントリスナーの確認)
  - [DOMの編集](#DOMの編集)
  - [スタイルの編集](#スタイルの編集)
* [Application](#Application)
  - [ローカルストレージ](#ローカルストレージ)
  - [Cookie](#Cookie)
  - [Frames](#Frames)
  - [ストレージの消去](#ストレージの消去)
* [Network](#Network)
  - [各部解説](#各部解説)
  - [ネットワークアクセスの詳細を確認](#ネットワークアクセスの詳細を確認)
    - [Headers](#Headers)
    - [Preview](#Preview)
    - [Response](#Response)
    - [Initiator](#Initiator)
    - [Timing](#Timing)
    - [Cookies](#Cookies)
  - [その他ネットワークパネルの機能](#その他ネットワークパネルの機能)
* [Console](#Console)
  - [Consoleの起動方法](#Consoleの起動方法)
  - [コンソール履歴のクリア](#コンソール履歴のクリア)
  - [コンソール履歴の保持](#コンソール履歴の保持)
* [Sources](#Sources)
  - [JavaScriptのデバッグ](#JavaScriptのデバッグ)
  - [コードの実行を任意の時点で止める](#コードの実行を任意の時点で止める)
    - [プレークポイントを設定する](#プレークポイントを設定する)
    - [Exceptionが発生した際に停止するように設定する](#Exceptionが発生した際に停止するように設定する)
  - [プログラムの状態を確認する](#プログラムの状態を確認する)
    - [Watch](#Watch)
    - [CallStack](#CallStack)
    - [Scope](#Scope)
  - [コードの実行を進める](#コードの実行を進める)
* [その他のパネルについて](#その他のパネルについて)
  - [Performance](#Performance)
  - [Security](#Security)
* [その他](#その他)
  - [表示位置設定](#表示位置設定)
  - [コマンドの実行](#コマンドの実行)
  - [キーボードショートカット](#キーボードショートカット)
  - [モバイル端末のシミュレート](#モバイル端末のシミュレート)
  - [Android端末のリモートデバッグ](#Android端末のリモートデバッグ)

***

# 概要
Google Chromeのデベロッパーツールを使用することで、WEBサイトの各要素の構造・スタイルなどの詳細をリアルタイムに確認・編集することが可能です。
<br>
<br>
高機能なJavaScriptデバッガの機能により、ステップ実行やブレークポイントの設定、それ以外にもネットワークアクセスの状況や各リソースの確認などの情報も確認可能です。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools)

## 起動方法
- Chromeの右上のメニューから[その他のツール] → [デベロッパー ツール]を選択
- Command + Option + i （ショートカット）
- ページを右クリックして[検証]を選択
    - [検証]から起動すると、右クリックした要素にフォーカスした状態になる

## 各パネルについて
|  名称  |  概要  |
| ---- | ---- |
|  Elements |  HTMLの構成<br>適用されているスタイル<br>イベントリスナーなどを確認する  |
|  Application |  WEBページのCookie・Session Storage・Service Workerなどの確認をする  |
|  Network |  WEBページを表示する際に発生したネットワークアクセスの状況を確認する  |
|  Console |  WEBページのエラー内容を表示<br>任意のJavaScriptのコードを実行することも可能  |
|  Sources |  CSS・JavaScriptのソースなどを確認する  |
|  Performance |  WEBページを表示する際のパフォーマンスを計測できる  |
|  Security |  Mixコンテンツ・証明書の問題などの確認をする  |

# Elements
Elementsパネルでは、HTML と CSS を自由に操作して、ページやスタイルの調査・調整が可能です。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#elements)

<img width="1191" alt="elements" src="https://user-images.githubusercontent.com/43660767/82283976-d42b2280-99d2-11ea-9ed3-dc8491d28721.png">

## スタイルの確認
以下の方法で、任意の要素のCSSを確認できます。

### [Elements]パネルから確認
* [Elements]パネルで、DOMツリーの任意の要素を選択
* 調査したい要素の上で右クリック
  * [検証] で起動する（その要素が選択された状態になります）

### [Styles]ペインから確認
* [Styles]ペインで、選択された要素に適用された CSSルールを確認可能。
* 優先順位が高いものから低いものの順に表示されます。

<img width="1191" alt="elements-styles" src="https://user-images.githubusercontent.com/43660767/82284506-215bc400-99d4-11ea-8c05-07e4fd77ba85.png">


### [Computed]ペインから確認
* 選択された要素のボックスモデルを確認できます。
* 実際に適用されているスタイルをFilterしたりすることも可能です。
* Show allのチェックボックスにチェックを入れると、親要素から継承している値も表示できます。

<img width="1190" alt="elements-computed" src="https://user-images.githubusercontent.com/43660767/82284586-5405bc80-99d4-11ea-9856-33d4238435b4.png">


## イベントリスナーの確認
以下の手順で、イベントリスナーを確認できます。

1. [Event Listner] ペインへ切り替える。
2. 選択した要素に紐づいたイベントリスナーが表示される。
3. Ancestors Allのチェックボックスで自身に紐づくリスナーか、先祖要素に紐づくリスナーかどうかを切り替えることができます。

<img width="1192" alt="elements-listner" src="https://user-images.githubusercontent.com/43660767/82284873-0178d000-99d5-11ea-8400-b41244d53c18.png">

## DOM・スタイルの編集
### DOMの編集
以下の手順で、任意の要素のHTMLを編集できます。

1. [Elements] パネルで、DOM ツリーの任意の要素を選択します。<br>[Elements]パネル上がフォーカスされている状態で Command + F で検索ボックスが表示され、DOMを検索することができます。
2. 変更したい属性をダブルクリックすることで値を変更します。
3. ここでの変更は一時的なもので、ページを再読み込みすると変更内容が失われます。

<img width="1192" alt="elements-dom1" src="https://user-images.githubusercontent.com/43660767/82285630-dc855c80-99d6-11ea-842f-06b1463a11bc.png">

### スタイルの編集
以下の手順で、任意の要素のCSSを編集できます。

1. [Elements] パネルで、DOMツリーの任意の要素を選択します。<br>[Styles] ペイン内の「:hov」をクリックすると、ホバー時やフォーカス時のスタイルを表示することができます。
2. [Styles] ペインで、チェックの付け外し、値の変更、ルールの追加などでスタイルを調整します。<br>[Styles] ペイン内の「filter」でCSSルールを検索することができます。
3. ここでの変更は一時的なもので、ページを再読み込みすると変更内容が失われます。

<img width="1194" alt="elements-dom" src="https://user-images.githubusercontent.com/43660767/82285272-0a1dd600-99d6-11ea-9b43-4c4458c43ce0.png">

# Application
Applicationパネルでは、ローカルストレージやCookie、キャッシュ、画像、フォント、スタイルシートなど、読み込まれたすべてのリソースの調査が可能です。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#application)

<img width="1189" alt="application" src="https://user-images.githubusercontent.com/43660767/82285784-2d955080-99d7-11ea-8765-61daab19f14c.png">

## ローカルストレージ
値をローカルストレージに格納している場合は、[Local Storage] ペインからこれらの値の調査、変更、および削除ができます。

* ペイン内の「filter」で値を検索することができます。
* 値を編集するには、キーまたは値をダブルクリックします。
* 新しい値を追加するには、空のセルをダブルクリックします。
* 値を削除するには、その値をクリックしてから右上の「×」をクリックします。 
  - 「×」の隣の禁止ボタンをクリックすると、すべてのローカルストレージデータが消去されます。
* 値の作成、削除、または変更操作を表示するには、更新ボタンをクリックします。

<img width="1189" alt="application-storage" src="https://user-images.githubusercontent.com/43660767/82286119-e8255300-99d7-11ea-8cbf-f232b4298b69.png">

## Cookie
[Cookies] ペインからCookieの値の調査、変更、および削除ができます。
<br>操作方法はローカルストレージと同様

<img width="1192" alt="application-cookie" src="https://user-images.githubusercontent.com/43660767/82286197-20c52c80-99d8-11ea-93fd-0ad59662281f.png">
<br>
<br>

|  名称  |  概要  |
| ---- | ---- |
|  Name |  クッキーの名前  |
|  Value |  Cookieの値  |
|  Domain | Cookieの受信を許可されているホスト |
|  Path | Cookieヘッダーを送信するために要求されたURLに存在している必要があるURL   |
|  Expires |  Cookieの有効期限または最大保存期間  |
|  Size |  Cookieのサイズ（バイト単位）  |
|  Http |  trueの場合、このフィールドは、CookieをHTTP経由でのみ使用する必要があることを示し、JavaScriptの変更は許可されません |
|  Secure |  trueの場合、このフィールドは、Cookieが安全なHTTPS接続を介してのみサーバーに送信できることを示します |

## Frames
[Frames] ペインから画像、フォント、スタイルシートなどの確認ができます。

<img width="1190" alt="application-frames" src="https://user-images.githubusercontent.com/43660767/82286384-90d3b280-99d8-11ea-8d61-d3d67299dc05.png">

## ストレージの消去
[Clear Storage] ペインでは、Service Worker、ストレージ、およびキャッシュを選択し、削除することができます。

1. 消去するコンポーネントの横にあるチェックボックスをオンに設定
2. 「Clear site data」をクリック

<img width="1193" alt="application-remove" src="https://user-images.githubusercontent.com/43660767/82286506-d7c1a800-99d8-11ea-8415-581b7a2eea81.png">


# Network
Networkパネルでは、HTMLファイルや画像ファイルなど、様々なファイルに対するネットワークアクセスの状況を確認可能。
<br>
通常のアクセスだけではなくAjaxやWebSocketなどによる通信の様子も確認することが可能。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#network)

<img width="1754" alt="network" src="https://user-images.githubusercontent.com/43660767/82138526-1e3dc800-985c-11ea-96c3-2968633faf63.png">

## 各部解説
ネットワークパネルの各部解説

<img width="1754" alt="network-parts" src="https://user-images.githubusercontent.com/43660767/82138533-2bf34d80-985c-11ea-9b45-17092437c410.png">
<br>
<br>

|  名称  |  概要  |
| ---- | ---- |
|  Name |  ネットワークアクセスの名称  |
|  Status |  ネットワークアクセスのステータスコード  |
|  Type |  ネットワークアクセスのタイプ<br>font・script・stylesheetなど  |
|  Initiator |  リソースの呼び出し元  |
|  Size |  ファイル自体のサイズを含めた実際の通信量・ファイルのサイズを表示  |
|  Time |  通信時間を表示  |

## ネットワークアクセスの詳細を確認
詳細はNameをクリックすることで確認できます。
<br>
リクエストヘッダー・レスポンスヘッダーや実際のレスポンスの内容が確認できます。

<img width="1510" alt="network2" src="https://user-images.githubusercontent.com/43660767/82137451-29402a80-9853-11ea-92a8-32b71620f8c7.png">

### Headers
Headersタブでは実際のリクエストヘッダー・レスポンスヘッダーなどの内容を確認できます。
<br>
view sourceのリンクで実際のヘッダー内容を見ることが可能です。

<img width="1689" alt="network-view-source" src="https://user-images.githubusercontent.com/43660767/82137513-ed599500-9853-11ea-8710-88067a51f1d0.png">

### Preview
実際のサーバーからのレスポンスを整形して見やすくしたもの

<img width="1191" alt="network-preview" src="https://user-images.githubusercontent.com/43660767/82307826-e077a580-99fb-11ea-8107-bd36c225cfc5.png">

### Response
実際のサーバーからのレスポンス

<img width="1192" alt="network-response" src="https://user-images.githubusercontent.com/43660767/82307896-f7b69300-99fb-11ea-8c30-1d44905dc90c.png">

### Initiator
リソースの呼び出し元

<img width="1192" alt="network-initiator" src="https://user-images.githubusercontent.com/43660767/82307942-0a30cc80-99fc-11ea-97da-246fa329d8a7.png">

### Timing
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools/network/reference#timing-explanation)

### Cookies
CookiesタブではRequest Cookiesでリクエスト時に送信したCookieの内容
<br>
Response Cookiesでレスポンス時に設定されたCookieをそれぞれ確認できます。

<img width="1779" alt="network-cookies" src="https://user-images.githubusercontent.com/43660767/82137750-bb493280-9855-11ea-8b51-33918b9aa604.png">

## その他ネットワークパネルの機能
ネットワークパネルのその他機能解説

<img width="1754" alt="network-other" src="https://user-images.githubusercontent.com/43660767/82137877-cc467380-9856-11ea-9a1f-bceacc5cf2c0.png">
<br>
<br>

|  名称  |  概要  |
| ---- | ---- |
|  Clear |  ログのクリア  |
|  Filter |  ログのフィルタリング  |
|  Search |  任意の文字列で検索  |
|  Preserve log |  ネットワークアクセスのログを保存するか  |
|  Disable cache |  ネットワークリソースをキャッシュから読み込むか  |
|  Throtting |  ネットワーク状況のエミュレーション  |
|  Import har file |  ネットワーク状況のインポート  |
|  Export har file |  ネットワーク状況のエクスポート  |


# Console
Consoleパネルでは、開発中に情報を記録したり、シェルとして使用してページ上のJavaScriptを操作することが可能です。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#console)

<img width="1776" alt="console" src="https://user-images.githubusercontent.com/43660767/82138468-a4a5da00-985b-11ea-8e84-b719cb368569.png">

## Consoleの起動方法
- デベロッパーツールを起動して、Consoleパネルを選択
- デベロッパーツールを起動している状態でEscキー

## コンソール履歴のクリア
コンソール履歴は、次のいずれかの方法でクリアできます。

* コンソール内を右クリックし、[Clear console]をクリックします。
* コンソールで「clear()」と入力します。
* JavaScriptコード内からconsole.clear()を呼び出します。
* Command + k

## コンソール履歴の保持
ページを更新または変更してもコンソール履歴を保持するには、コンソールの右上上部にある歯車アイコンをクリックして、[Preserve log]チェックボックスをオンにします。
<br>
コンソールをクリアするかタブを閉じるまでメッセージは保存されます。

<img width="2131" alt="console-history" src="https://user-images.githubusercontent.com/43660767/82139383-5b0cbd80-9862-11ea-9e78-ce0ec50c3fd3.png">


## コンソールAPI
ブラウザのデバッグコンソールへアクセスする機能を提供します。
<br>
Internet Explorerの一部のバージョンでは動作しないため、古い環境に対応するためには注意すること。

[ドキュメント](https://developer.mozilla.org/ja/docs/Web/API/Console_API/)

## コンソールコマンドAPI
Google Chromeのデベロッパーツールではコンソールパネル上で使用可能な便利なAPIも提供されています。
以下のコマンドの$は当然ですが、windowオブジェクトにjQueryが$で登録されている環境では動作しません。

[ドキュメント](https://developers.google.com/web/tools/chrome-devtools/console/utilities/)

|  名称  |  概要  |
| ---- | ---- |
|  $(selector) |  document.querySelectorのエイリアス  |
|  $$(selector) |  document.querySelectorAllのエイリアス  |
|  $0 |  Elementsパネルで最後に選択した要素を取得  |
|  $1 ~ $4 |  Elementsパネルで最後の1 ~ 4つ前に選択した要素を取得  |
|  dir(object) |  オブジェクトのプロパティを列挙する  |
|  clear() |  コンソールのクリア  |
|  copy(object) |  オブジェクトの文字列表現をクリップボードにコピーする  |
|  inspect(node) |  指定のノードをElementsパネルで選択状態にする  |
|  keys(object) |  オブジェクトのプロパティのキーを列挙する  |
|  values(object) |  オブジェクトのプロパティの値を列挙する  |
|  monitorEvents(object[, types]) |  オブジェクトのイベントをコンソールに表示する  |
|  unmonitorEvents(object[, types]) |  オブジェクトのイベントをコンソールに表示しない  |

# Sources
Sourcesパネルでは、左側のファイルツリー・中央のソースビュー・右側のサイドバーに分かれています。
ファイルツリーでは、HTML・CSS・JavaScriptファイルが表示されます。
ソースビューの上部にファイルごとのタブがあり、複数のファイルをタブで並べておくことが可能です。
サイドバーでは機能ごとに分かれており、コードの実行を進めたり・プログラムの状態を監視することができます。
<br>
<br>
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#sources)

<img width="2129" alt="sources" src="https://user-images.githubusercontent.com/43660767/82140555-6663e700-986a-11ea-97a9-c5cf6ea506a6.png">

## JavaScriptのデバッグ
1. コードの実行を任意の時点で止める
2. プログラムの状態を確認する
3. コードの実行を進める

何か問題が発生した時に、原因になりそうな箇所でコードの実行を止めて、変数の内容や関数の呼び出しなどを確認しながら問題を特定します。問題の特定ができない場合は、コードの実行を少しづつ進めて特定します。
<br>
これらを繰り返し、コードを編集しながら問題を見つけて修正していきます。

## コードの実行を任意の時点で止める
問題が発生した場合、まずエラーがでた箇所の周辺でコードの実行を止めます。
コードの実行を止める方法はいくつかあります。

- プレークポイントを設定する
- Exceptionが発生した際に停止するように設定する

### プレークポイントを設定する
一番よく使用される方法として、プレークポイントの設定をします。

1. ソースビューの中で、止めたい箇所を探して、行番号をクリックします。
2. クリックすると右側のBreakpointsに設定したブレークポイントが設定されます。
3. もう一度行番号をクリックすると解除されます。
4. ページをリロードする
5. 設定した場所でコードの実行を停止される

<img width="2172" alt="sources-debug" src="https://user-images.githubusercontent.com/43660767/82142700-35d77980-9879-11ea-82ef-82abdd8fab6b.png">

### Exceptionが発生した際に停止するように設定する
ブレークポイントを手動で設定する以外にも、Exeptionが発生したタイミングでコードを自動で停止することも可能です。

1. 右側のサイドバーのPause on exeptionswをクリックする。
2. Pause on caught exeptionsをクリックする。

<img width="2171" alt="sources-exeption" src="https://user-images.githubusercontent.com/43660767/82143052-fb231080-987b-11ea-9b46-c040173976e9.png">

## プログラムの状態を確認する
ブレイクポイントを設定して、コードの実行が停止されたら停止時点でのプログラムの内容が確認できます。
<br>
サイドバーから確認可能です。
<br>
主な機能を記載します。

### Watch
任意の変数や式を登録しておき、コードの実行が停止した時点で、評価した結果を確認できます。
<br>
例えば、フラグの確認・ループの中での色々な変数や条件を確認したりすることが可能です。

<img width="2172" alt="sources-watch" src="https://user-images.githubusercontent.com/43660767/82146744-5eff0680-9887-11ea-829c-8eaee8e4fbc7.png">

Watchでは、右上のプラスボタンをクリックすると、テキストフィールドが表示され、変数や条件式を入力できます。
<br>
変数や条件式を登録すると、その内容が評価された結果が右側に表示されます。
<br>
登録したものを削除したい場合は、ダブルクリックしてdeleteしてからenterで削除できます。

### Call Stack
コードの実行が停止される箇所に到達するのに、どのような関数を経由して実行されているかを確認できます。

<img width="2176" alt="sources-stack" src="https://user-images.githubusercontent.com/43660767/82147353-1d238f80-988a-11ea-9190-c7338dc0a432.png">

Call Stackの一番上は、現在実行している関数です。
<br>
以降の各行が上から直近で経由してきた関数群です。
<br>
右クリックのRestart Frameでその関数の最初から実行することもできます。

### Scope
コードを停止した箇所から参照できるスコープの変数を確認できます
<br>
どのような変数を参照しているのか、正しい値が設定されているのかを調査する時に使用します。

<img width="2168" alt="sources-scope" src="https://user-images.githubusercontent.com/43660767/82147761-ed28bc00-988a-11ea-841b-db919f9dc2d0.png">

- コードの停止した箇所で宣言されているLocal
- 停止した箇所の関数の外で定義されているClosure
- どこからでもアクセス可能なGlobal

に分かれています。

## コードの実行を進める
停止したプログラムの状態を確認できたら、コードの実行も可能です。
<br>
どのステップまでコードの実行を進めるのかは、サイドバーの上部にあるボタンで確認できます。

<img width="2170" alt="sources-step" src="https://user-images.githubusercontent.com/43660767/82147888-d0d94f00-988b-11ea-97fa-6b7b22f65a46.png">

### Resume script exexution
次のブレークポイントまで進める。
<br>
ブレークポイントがなければ、そのままデバッグを完了。

### Step over next function call
次のステップに進む。
<br>
停止箇所が関数の場合、実行後のステップまで進む。

### Step into next function call
次のステップに進む。
<br>
停止箇所が関数の中の場合、関数の最初のステップまで進む。

### Step out of current function
次のステップに進む。
<br>
停止箇所が関数の中の場合、関数の実行後のステップまで進む。

### Deactive breakpoins
一時的に全てのブレークポイントの有効と無効を切り替える

# その他のパネルについて
## Performance
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#performance)

## Security
[ドキュメント](https://developers.google.com/web/tools/chrome-devtools#security)


# その他
## 表示位置設定
表示位置は、右上に配置されているボタンからDock sideで選択ができます。
<br>
Command + shift + d で異なる二つの表示位置を切り替えることも可能です。

<img width="1294" alt="other" src="https://user-images.githubusercontent.com/43660767/82210868-cf229080-994a-11ea-9210-e9acf3575e56.png">

## コマンドの実行
コマンドの実行は、右上に配置されているボタンからRun commandを選択してコマンド入力のプロンプトから実行することができます。
<br>
Command + shift + p でも可能です。

<img width="1294" alt="other-run1" src="https://user-images.githubusercontent.com/43660767/82211421-c4b4c680-994b-11ea-97fb-9d6dc4b05543.png">
<img width="1295" alt="other-run2" src="https://user-images.githubusercontent.com/43660767/82211443-cda59800-994b-11ea-8046-48c6ab50c4b1.png">

## キーボードショートカット
操作を効率的に進めるために数多くのショートカットを提供しています。
<br>
キーボードショートカットは、右上に配置されているボタンからShortcutsを選択して確認することが可能です。
<br>
また、公式のドキュメントにも記載があるので参考にしてみてください。

[ドキュメント](https://developers.google.com/web/tools/chrome-devtools/shortcuts)

<img width="1296" alt="other-shortcut" src="https://user-images.githubusercontent.com/43660767/82213400-08f59600-994f-11ea-9074-5ca1ee795cc7.png">

## モバイル端末のシミュレート
実際のモバイル端末でアクセスした時にページがどのように見えるのか、モバイル端末のシミューレートを行うことができます。

[ドキュメント](https://developers.google.com/web/tools/chrome-devtools/device-mode)

## Android端末のリモートデバッグ
モバイル端末のシミュレートでは再現せずに、実機のAndroid Chromeでのみ再現する事象など、実際の端末のでのデバッグも行うことができます。
<br>
非常に協力な機能ですので、開発効率が向上します。ぜひ参考にしてください。

[ドキュメント](https://developers.google.com/web/tools/chrome-devtools/remote-debugging)
