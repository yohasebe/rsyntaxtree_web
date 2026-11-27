<div class='anchor' id='about'></div>

### 概要

**RSyntaxTree**はRubyプログラミング言語で書かれたグラフィカルな樹形図画像生成ツールです．

RSyntaxTreeの入力テキストの構文とマークアップに関するドキュメントは[英語](https://yohasebe.github.io/rsyntaxtree/documentation)と[日本語](https://yohasebe.github.io/rsyntaxtree/documentation_ja)で利用可能です．また，様々な種類のサンプル入力と結果の樹形図画像については[ギャラリー](https://yohasebe.github.io/rsyntaxtree/examples)をご覧ください．

RSyntaxTreeの[コマンドライン版](http://github.com/yohasebe/rsyntaxtree)はGitHubで利用可能です．[Docker](https://www.docker.com/products/docker-desktop/)を使用してローカルコンピュータ上でWeb版を実行することもできます．

RSyntaxTreeのオリジナルバージョンは，André Esenbachによる[phpSyntaxTree](http://ironcreek.net/phpsyntaxtree/)をもとに開発されました．

### 最新の情報

**2.10.0** 時点（2026 年 11 月）．各リリースの日付と詳細は
[changelog](https://yohasebe.github.io/rsyntaxtree/changelog) にあります．

* `Tidy レイアウト` で，枝が隣のラベルの中を通ったり，囲みのラベルが隣の枠の端に重なったりしないように
* 直線のコネクター（`+->1`）の矢じりを，線の中ほどではなく，指すノードの側の端に描くように
* 2 つのラベルに `+=1` を書くと，その間の木の中の経路を強調の色で太く描きます
* リンクに判定の印などの短い文字を付けられます（`+>1"*"`）
* `縦間隔` と `ラベル間隔` の既定を 1.0 と 0.2 に，`カラー` の既定を Modern にして，木を詰めて描くように
* 折り返したラベルの行間が `ラベル間隔` に合わせて詰まり，子が 1 つの枝と真ん中の子への枝がまっすぐ下りるように
* ノードとノードを結ぶ破線を「リンク」と呼ぶことにしました
* `@red(...)` でラベルの一部に色：語，1 行，図形だけを色付けできます（`look @red(at) it`，`NP\n@gray(___*note*___)`）
* `Tidy レイアウト: High` で，一組の枝が下の段よりずっと狭くならないように
* 移動の線が，端の下に詰め込まれたラベルを避けるように．句へ向かう線は句の端で止まります
* `左右反転（RTL）` は左から右の方向と組み合わせられません（その間は灰色になります）
* `コネクタ形状: 縦線（破線）`：語へ下りる線だけを破線に．`葉の揃え` と組み合わせると一部の生成文法の文献と同じ形になります
* 1 つのラベルで出会う 2 本の移動の線が交差しないように
* `葉の揃え`：語だけ，または部分木ごと下げて，リーフを一列に揃えられます
* 移動の線が途中のラベルを避け，下から上のツリーでは語の上を通るように
* 背の高いラベルと並んでも，短いノードの線は自分のラベルの直下から出るように
* `\'` でまっすぐなアポストロフィ，`\@` でアットマーク，数字の前の `\+` でプラス記号
* 誤りの一括表示：最初の 1 件だけでなく，すべての誤りを直し方とともに表示
* 入力中の検査：誤りをエディタの余白に表示
* JSON 出力の形式名を `lsif` から `json` に変更（`lsif` は 3.0 まで使用可）
* 素性行列を JSON で行とセルとして出力
* シアー：図全体を傾け，`シアーの背景面` で背後の面を描画
* `ラベル間隔`：すべてのラベルの上下に同じ空きを確保
* JPG・GIF 出力を廃止（PNG をお使いください）
* `symmetrize`・`tidy_spacing`・`tidy_nest` を廃止（`Tidy レイアウト` と `横間隔` で代替）
* 導出図：各ノードと娘を 1 本の罫で結び，`方向: btt` で語を上に配置
* 素性構造（AVM）：`\t` で列を揃え，`#(` … `#)` で行列を入れ子に
* 記法の 1 ページリファレンス：[notation.txt](https://yohasebe.github.io/rsyntaxtree/notation.txt)（`rsyntaxtree --notation` でも出力）
* 領域シェード：`%` でノードが支配する部分木全体に面を敷けます．`%@blue:` で色つき
* 左右反転オプション：アラビア語・ヘブライ語のための右から左のツリー
* Tidy レイアウト：symmetric から high までの一つの尺度で木を詰められます
* `@color:` によるノードごとの色，`方向` による左から右のレイアウト，IPA 仮想キーボード

### 引用方法

研究や教材で RSyntaxTree をご利用の際は，ぜひ引用してください．以下の BibTeX エントリが利用できます（`version` はページ上部に表示されているものに合わせてください）．

```
@software{hasebe_rsyntaxtree,
  author  = {Hasebe, Yoichiro},
  title   = {RSyntaxTree: A graphical syntax tree image generator},
  url     = {https://yohasebe.com/rsyntaxtree},
  doi     = {10.5281/zenodo.21916150},
  version = {1.9.0},
  year    = {2026}
}
```

### 関連ブログ記事

[yohasebe.com の RSyntaxTree タグ](https://yohasebe.com/tags/rsyntaxtree/)

### 開発者

長谷部陽一郎 (Yoichiro HASEBE) &nbsp;&nbsp;
<a href='mailto:yohasebe@gmail.com'><i class="fa fa-envelope" aria-hidden="true"></a></i>&nbsp;&nbsp;
<a href='https://twitter.com/yohasebe'><i class="fab fa-twitter" aria-hidden="true"></a></i>&nbsp;&nbsp;
<a href='https://github.com/yohasebe'><i class="fab fa-github" aria-hidden="true"></a></i>

### ライセンス

[The MIT License](http://www.opensource.org/licenses/mit-license.php)
