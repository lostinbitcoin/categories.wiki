# ロストイン・ビットコイン | 迷宮ビットコインの歩き方

## 1. 新規コンテンツ提案の手順
サイトに掲載するコンテンツを常時募集しています。

ビットコインについての理解を深めるために役立つコンテンツであれば、記事、動画、スライド、ツイート、ミームなど種類は問いません。

_**ご自身がビットコイナーになる契機となったもの、ご家族ご友人をオレンジピルするのに役立ったものなど、ぜひ教えてください。**_

### 1-1. 事前準備

#### 1-1-1. 掲載の可否を確認
サイトの趣旨に沿ったものかを確認させていただきたく、Issueにてコンテンツをご共有ください。

#### 1-1-2. コンテンツの利用許諾の取得
ご自身の著作ではない場合、必要に応じて、著作権者から利用許諾を得てください。

1で掲載可と判断後、許諾申請書のテンプレートをお送りするので、ご活用ください。こちらで申請を代行することも可能です。Issueにてご相談ください。

### 1-2. コンテンツを作成

#### 1-2-1. テンプレート
以下「新規コンテンツ作成用テンプレート」をコピーしてお使いください。<br>
作成したコンテンツは、Markdownファイルとして保存してください。

#### 注意点
1. ファイル名<br>
小文字の半角英数字と _（アンダーバー）のみ使用可です。<br>
英語の記事/動画の日本語訳コンテンツの場合は、オリジナルコンテンツのタイトルをファイル名にお使いください。<br>
例）オリジナルコンテンツのタイトル "The Bullish Case for Bitcoin" -> ファイル名 the_bullish_case_for_bitcoin

2. コンテンツに挿入する画像ファイル名<br>
コンテンツのファイル名_数字（コンテンツ中の表示順序）にして下さい。<br>
例）<br>
"The Bullish Case for Bitcoin"の1枚目の画像 -> ファイル名 the_bullish_case_for_bitcoin_1<br>
"The Bullish Case for Bitcoin"の2枚目の画像 -> ファイル名 the_bullish_case_for_bitcoin_2<br>

3. ハイパーリンク挿入<br>
lostinbitcoin.jp内部（用語集や他コンテンツ）へのリンクを挿入する場合、リンク先URLは<br>
https://lostinbitcoin.jp/　 ではなく 　http://lostinbitcoin.jp.testrs.jp/staging/<br>
（ _lostinbitcoin.jp と / の間に .testrs.jp/staging を挿入_ ）<br>
例）用語集のウォレットへのリンクを挿入<br>
 ```[ウォレット](http://lostinbitcoin.jp.testrs.jp/staging/glossary/wallet/)```

<br><br>
ご不明な点があれば、Issue にてご質問ください。

<br><br>
**新規コンテンツ作成用テンプレート**

```
---
title: タイトル <!--- タイトルを入力 --->
taxonomy:
    category:<!--- wikiの「1-2-2. カテゴリ & サブカテゴリの一覧」から該当するものを選び、slugを入力（複数選択可） --->
        - bitcoin
        - hope
    post_tag:<!--- wikiの「1-2-3. タグの一覧」から該当するものを選び、slugを入力（複数選択可） --->
        - beginner
        - humanrights
        - politics
---

## サブタイトル <!--- サブタイトルを入力 --->

<!--- Zap Me ボタンの設置 --->
<!--- data-npub="～" の値をコンテンツクリエイターのnostr pubkeyに置き換えてください --->
<!--- data-relays="～" の箇所は削除しないでください --->
<!--- <a href="https://twitter.com/TerukoNeriki">@TerukoNeriki</a> の箇所はコンテンツクリエイターのX（旧Twitter）のURLとユーザー名に置き換えてください --->
<!--- コンテンツクリエイターが複数いる場合は、1人につき1行を追加してください --->
<div><button class="zap-button" data-npub="npub19x0h8jm3mnwzhv4tpq62zta05er0qlyge73m0pwsp7h666khkd9qev2ree" data-relays="wss://relay.damus.io,wss://relay.snort.social,wss://nostr.wine,wss://relay.nostr.band">Zap Me ⚡</button><a href="https://twitter.com/TerukoNeriki">@TerukoNeriki</a></div>

|  ![Category](/_images/category.png)  | <!--- 選択したカテゴリslugに対応する名称を入力 ---> |  ![Tag](/_images/tag.png)  | <!--- 選択したタグslugに対応する名称を入力 ---> | ![Time](/_images/timer.png)  | <!--- コンテンツ消費にかかる時間を入力（記事は700文字/分で計算、動画は再生時間） --->分  |
| ---- | ---- | ---- | ---- | ---- | ---- |

<!--- 以下の例のように、オリジナルコンテンツの説明（著作権者、公開日時、公開媒体など）、邦訳文や日本語字幕を作成した場合は訳者、検証者を *斜体* で記載 --->
*本動画は2019年6月にサンフランシスコで開催された Bitcoin 2019 カンファレンスにおける [Edward Snowden](https://twitter.com/Snowden) 氏と [BTC Inc](https://b.tc/) CEO [David Bailey](https://twitter.com/DavidFBailey) 氏の対談を  [@akipponn](https://twitter.com/akipponn) さんが翻訳、[@TerukoNeriki](https://twitter.com/TerukoNeriki) が一部加筆修正したものです。*

<!--- コンテンツの意図や要約文（省略可） --->
「隠すような、やましいことはしてないからプライバシーなんて要らない」と言うのは、「言いたいことがないから言論の自由なんて要らない」と言っているようなもの。プライバシーはあなたが思っている以上に大切なものです。

<!--- 日本語字幕付き動画の場合は以下を挿入 --->
**字幕 CC をクリックして有効化すると日本語字幕が表示されます。**

<!--- 動画の埋め込み法: YouTubeの場合、「共有」→「埋め込む」を選択してコピーしたリンクで、以下の <center></center>の間のリンクを置き換え --->
<center><iframe width="560" height="315" src="https://www.youtube.com/embed/vmRmeBG7ZMI" title="YouTube video player" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen=""></iframe></center>

<!--- 画像の表示法: 画像を /_images/ にアップロード後、alt属性と相対パスを入力 --->
[![](/_images/the_great_plague_of_shitconery_1.webp <!--- 相対パス --->)]
<!--- 画像にリンク先がある場合はalt属性を入力、そうでない場合はalt属性を空欄にする --->
[![Newsletters - Bitcoin Optech <!--- alt属性 --->](/_images/bitcoin_optech_newsletters.png)](https://bitcoinops.org/ja/newsletters/)

<!--- 画像やチャートのキャプション表示法 --->
<figcaption>キャプション</figcaption>

<!--- Tweetの埋め込み法: Tweetの右上にある「•••」→「ツイートを埋め込む」を選択してコピーしたリンクを貼り付けて、末尾の<script>タグを削除 --->
<blockquote class="twitter-tweet"><p lang="en" dir="ltr">Powering the Web3 revolution with <a href="https://twitter.com/Ledger?ref_src=twsrc%5Etfw">@Ledger</a>. Discover the <a href="https://twitter.com/hashtag/FendiXLedger?src=hash&amp;ref_src=twsrc%5Etfw">#FendiXLedger</a> collection, unveiled on the <a href="https://twitter.com/hashtag/FendiFW22?src=hash&amp;ref_src=twsrc%5Etfw">#FendiFW22</a> men’s runway. <a href="https://t.co/BfvZGQvROs">pic.twitter.com/BfvZGQvROs</a></p>&mdash; Fendi (@Fendi) <a href="https://twitter.com/Fendi/status/1482426260676567041?ref_src=twsrc%5Etfw">January 15, 2022</a></blockquote>

### 著作権等について <!--- A、Bのうち該当する利用規約を残し、他方を削除 --->
[利用規約 A](http://lostinbitcoin.jp.testrs.jp/staging/copyright/#uaa) <!--- クリエイター（邦訳コンテンツはオリジナルコンテンツのクリエイター）に利用許可を得ている場合 --->
[利用規約 B](http://lostinbitcoin.jp.testrs.jp/staging/copyright/#uab) <!--- クリエイター（邦訳コンテンツはオリジナルコンテンツのクリエイター）に利用許可を得ていない場合 --->
```

#### 1-2-2. カテゴリ & サブカテゴリの一覧

|  カテゴリ slug | カテゴリ名称 | サブカテゴリ slug  | サブカテゴリ名称 |
|---|---|---|---|
| bitcoin | ビットコイン |   |   |
| bitcoin | ビットコイン | foundation | ビットコインの基礎知識 |
| bitcoin | ビットコイン | money | ビットコインは最強のお金 |
| bitcoin | ビットコイン | hope | ビットコインは希望 |
| bitcoin | ビットコイン | environment | ビットコインとエネルギー・環境問題 | 
| bitcoin | ビットコイン | crypto | ビットコイン ≠ クリプト |
| bitcoin | ビットコイン | blockchain | ブロックチェーンはバズワード |
| bitcoin | ビットコイン | fud | ビットコインよくある誤解 |
| lightning | ライトニング | |   | 
| how-to | ハウツー |  |   | 
| how-to | ハウツー | exchange | ビットコインの入手方法 | 
| how-to | ハウツー | wallet | ビットコインを安全に管理するには |
| how-to | ハウツー | node | ノードを運用してみよう |   |
| how-to | ハウツー | core | ビットコインコア開発に参加するには |
| use-case | 事例 |   |   |

#### 1-2-3. タグの一覧
|  タグ slug | タグ名称 | 
|---|---|
| beginner | 初級 |
| intermediate | 中級 |
| advanced | 上級 |
| tech | 技術 |
| economics | 経済 |
| politics | 政治 |
| humanrights | 人権 |

### 1-3. コンテンツをアップロード
作成したMarkdownファイルをPull Requestとして投稿してください。

（*GitHubの使い方やPull Requestの投稿方法は[こちら](https://lostinbitcoin.jp/other/pr-how-to/)をご参照ください。*）


***

## 2. 用語集の用語説明の提案手順
### 2-1. 用語の選択
用語集トップページに掲載されている用語の中から選択してください。

https://lostinbitcoin.jp/glossary/glossary-index/

* 白色のセルの用語 -> 日本語説明文が既にあるので、置換あるいは一部変更をご提案ください。
* 薄緑色のセルの用語 -> 日本語説明文がまだないので、説明文をご提案ください。

### 2-2. 提案方法

（*GitHubの使い方やPull Requestの投稿方法は[こちら](https://lostinbitcoin.jp/other/pr-how-to/)をご参照ください。*）<br>
※GitHubのブランチ名は英数字にしてください。日本語の場合、予期せぬエラーが発生します。

選択した用語が記載されているMarkdownファイルに変更を加え、Pull Requestをお送りください。<br><br>
整合性、一貫性を保つため、[用語集](https://lostinbitcoin.jp/glossary/glossary-index/)をご参照いただき、なるべく同じ用語を使っていただきたくお願いします。<br>
例：miningはマイニング（x 採掘）、transaction feeは送金手数料（x 取引手数料）<br><br>
Markdownファイルは以下にあります。

https://github.com/lostinbitcoin/categories/tree/master/categories/glossary

※英数頭文字(0-9, a, b, ..., z)のディレクトリ内のMarkdownファイルを編集してください。<br>
glossary-number.md, glossary-a.md ～ glossary-wa.md のファイルは今後廃止しますので編集しないでください。

### 2-3. 報酬の受け取り
Pull Requestがマージされたら、報酬をお支払いします。<br>

受け取り方法<br>
1) Zap<br>
NostrでZapをお使いの方、該当用語のページにZapボタンを設置していただければ、公開した後にZapします。<br>
該当のMarkdownファイルに以下の変更を加えてください。<br>

```
<!--- Zap Me ボタンの設置 --->
<!--- data-npub="～" の値を訳者のnostr pubkeyに置き換えてください --->
<!--- data-relays="～" の箇所は削除しないでください --->
```

2) Lightning Address<br>
Lightning AddressをGitHubのプロファイルあるいはPRリクエストのコメントに含めていただければ、マージ後に送金します。<br>

Lightning Addressをお持ちでない方は、Wallet of Satoshiで取得いただくのが簡単です。<br>
> Wallet of SatoshiでLightning Addressを確認する方法<br>
> 受信をタップすると、Lightning、Bitcoin、Lightning Addressの3つのタブが表示されます。<br>
> Lightning Addressタブをタップすると表示されるメールアドレスのような 123abc@walletofsatoshi.com がLightning Addressです。
<br><br>

### 2-4. コントリビュータに追加
Pull Requestがマージされた方は、トップページ下部のコントリビュータに追加させていただきたく、TwitterプロファイルのリンクをGitHubのプロファイルに掲載していただくか、PRのコメントからお知らせください。<br>
コントリビュータとしての追加を希望されない場合は不要です。