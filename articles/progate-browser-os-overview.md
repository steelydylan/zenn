---
title: "Progate の演習環境はブラウザーの中の自作 OS で動いている"
emoji: "🖥️"
type: "tech"
topics: ["webassembly", "wasm", "linux", "typescript", "progate"]
published: false
publication_name: "progate"
---

## はじめに

Progate の演習環境は、この 1 年でほぼ作り直しになりました。いま学習者がブラウザーで開いている演習の画面は、ブラウザーの中で動く自作の OS の上で動いています。ターミナルもエディターもプレビューも、全部その OS のプロセスです。

下の画像は、いま開発中のワークスペースの画面です。まだ学習者には公開していません。デスクトップもドックも、ブラウザーや表計算の窓も、どれもブラウザーの中の OS で動いているものです。この記事のスクリーンショットは、すべてこの開発中の画面で撮っています。

![ワークスペースでブラウザーと表計算のアプリを開いたところ](/images/progate-browser-os-overview/sheet.jpg)

この記事では、その OS がどうやって生まれたか、どういう作りになっているか、そして OS にしたことで何ができるようになったかを紹介します。

## もともとはユーザーごとに VM を用意していた

以前の Progate の環境演習（ターミナルを使う演習）は、学習者 1 人ごとにサーバー側で VM を用意し、ブラウザーのターミナルからそこへ繋ぐ作りでした。本物の Linux なので何でも動きますが、次の問題を抱えていました。

- 学習者が増えるほど VM の費用が増える
- 起動に時間がかかり、演習を開いてからしばらく待たされる
- 回線が細いと入力が遅れる
- 言語ごとにイメージを用意し、保守し続ける必要がある

<!-- TODO: 以前の構成の図、または当時のコストや起動時間の数字があれば入れる -->

これを解決したのが、実行環境を丸ごとブラウザーの中へ移すやり方です。ただ、最初から OS を作ろうとしていたわけではありません。少しずつ作っていったものが、気づけば OS の形になっていました。その道のりを、これまでに書いてきた記事と一緒に振り返ります。

## OS ができるまで

### mosya：ブラウザーだけで動く学習サービス

始まりは、私が個人で作っていた Web 制作の学習サービス mosya です。mosya は、ブラウザーのエディターだけで HTML や CSS を学べるサービスです。サーバーで学習者のコードを動かさず、すべてブラウザーの中で完結させています。

mosya はその後、Progate に譲渡しました。ここで育てた「ブラウザーの中だけで学習環境を作る」考え方と仕組みが、そのまま Progate の演習環境へつながっていきます。

https://zenn.dev/steelydylan/articles/mosya-development

React や TypeScript の演習を作るために、ブラウザーの中でコードをコンパイルして動かすツールも作りました。

https://zenn.dev/steelydylan/articles/browser-bundler

### Service Worker をサーバーに見立てる

mosya で React などの演習を作るなかで、プレビューに出すページをどこから配るかという問題が出てきました。そこで、Service Worker をサーバーに見立てることにしました。プレビューからのリクエストを Service Worker が受け取り、レスポンスを返します。ブラウザーの中に「サーバー」がいるように見せるわけです。

この形に Wasm を組み合わせると、PHP のようなサーバーの言語も動かせます。お問い合わせフォームを POST した後の処理まで、ブラウザーの中だけで再現できました。

https://zenn.dev/steelydylan/articles/serviceworker-and-wasm

https://zenn.dev/steelydylan/articles/mosya-react-development

いま振り返ると、OS っぽいものを作り始めたのはここからです。リクエストを受けてレスポンスを返す係がブラウザーの中にいる。それは、OS の上でサーバーのプロセスがポートを待ち受けているのと同じ形でした。

### WebContainers を使わずに Node.js を動かす

ブラウザーの中で Node.js を動かす仕組みとしては、StackBlitz の WebContainers があります。一度はこれを使って開発環境を作りました。

https://zenn.dev/steelydylan/articles/webcontainers

ただ、Progate の演習に組み込むには、中身に手を入れられる自前の仕組みが欲しくなりました。そこで、WebContainers を使わずにブラウザーの中で Node.js を再現する browser-node を作りました。

https://zenn.dev/progate/articles/browser-node-without-webcontainers

browser-node を作るうちに、ファイルシステム、プロセス、標準入出力、ソケットといった、Node.js の下にあるものが一通り必要になりました。Node.js を動かすために作った土台が、いつの間にかカーネルのようなものになっていたのです。

### C 言語を足そうとして、カーネルを切り出した

次に、C 言語の演習をブラウザーで動かそうとしました。ここで選択肢が 2 つありました。

- browser-node と同じように、C 専用の browser-c を一から作る
- browser-node の中のカーネルの部分を汎用にして、C はその上に載せる

言語ごとに browser-c、browser-python、browser-ruby……と作っていくと、ファイルシステムもプロセスも言語の数だけ作ることになります。そこで後者を選び、browser-node のカーネルの部分を切り出して **browser-os** にしました。それぞれの言語は、browser-os の上で動くプログラムとして作ります。Node.js も、その上に載るプログラムの 1 つになりました。

こうして、言語を足すたびに OS の上のプログラムが増えていく、いまの形ができあがりました。

## ブラウザーの中に OS を作った

いまの演習環境の土台は、弊社では **BrowserOS** と呼んでいる自作の OS です。カーネルは TypeScript で書いてあり、ブラウザーのメインスレッド側で動きます。ファイルシステム、プロセス表、パイプ、シグナル、ソケット、端末（tty）、`/dev` のデバイスなど、Unix のカーネルが持っているものを一通り持っています。

その上で、学習者が使う言語やツールが**普通のプロセス**として動きます。

- C / C++（clang と lld を wasm にしたもの）
- Python、Ruby（Rails も起動します）、PHP、Go、Rust、Java、Kotlin、Swift など
- Node.js（V8 の API を被せて、本物の Node をブラウザーで動かしています）
- git、vim、nginx、sqlite、Redis、gh、Terraform など

ターミナルで `python3 app.py | grep foo > out.txt` と打てば、シェルが fork・exec し、2 つのプロセスがパイプで繋がり、結果がファイルに書かれます。サーバー側には何もありません。全部、学習者のブラウザーのタブの中で起きています。

AI のエージェントも、この OS の上のプロセスとして動きます。下は、開発中のワークスペースのターミナルで Progate のエージェント（Progate Code）を起動し、「python で fizzbuzz を書いて実行して」と頼んだところです。エージェントがファイルを書き、OS の中の python3 で実行しています。

![ターミナルで Progate Code に FizzBuzz を書いて実行してもらったところ](/images/progate-browser-os-overview/agent.jpg)
*開発中のワークスペースで Progate Code を動かしたところ。エージェントも、エージェントが呼ぶ python3 も、ブラウザーの中の OS で動いています*

### OS がクッションになり、その上にプロセスごとの Worker がいる

全体の形はこうなっています。

```mermaid
flowchart TB
  subgraph Tab["ブラウザーのタブ"]
    subgraph Kernel["BrowserOS のカーネル（TypeScript）"]
      FS["ファイルシステム"]
      PT["プロセス表 / シグナル"]
      NET["ソケット表"]
      DEV["/dev（fb0・input・tty …）"]
    end
    W1["Worker: sh"]
    W2["Worker: python3"]
    W3["Worker: node"]
    W4["Worker: blink（x86-64 のプログラム）"]
    W1 <-- "Linux の syscall" --> Kernel
    W2 <-- "Linux の syscall" --> Kernel
    W3 <-- "Linux の syscall" --> Kernel
    W4 <-- "Linux の syscall" --> Kernel
  end
```

プロセス 1 つにつき Web Worker が 1 つ立ちます。プログラム本体は wasm で、Worker の中で動きます。ファイルを開く、読む、子プロセスを作る、といった操作は、すべて syscall としてカーネルへ届きます。

### syscall は Linux の形にそろえた

言語が増えていくと、次はプロセスとカーネルの間の取り決めが問題になりました。いまの取り決めは、以前の記事で紹介した WALI と同じ考え方で、**Linux の syscall をそのまま wasm の import にしたもの**です。

https://zenn.dev/progate/articles/wali-webassembly-linux-interface

当初は WASI（wasip1）の上に足りないものを継ぎ足していましたが、fork、シグナル、端末の制御、ソケットなど、WASI に無いものが増えるほど独自の継ぎ足しが膨らみました。そこで、プログラムとカーネルの間の取り決めを Linux の syscall に切り替えました。

C のプログラムが `printf` や `fopen` を呼ぶと、libc（C の標準ライブラリ）がそれを syscall に変えてカーネルへ渡します。BrowserOS では、この libc に Alpine Linux などで使われている musl を、改造せずにそのまま使っています。カーネルが Linux と同じ syscall を受け付けるので、libc の側に BrowserOS 向けの手直しが要らないのです。Linux と振る舞いが違うところが見つかったら、libc ではなくカーネルの側を Linux に合わせて直します。

入口は `browser_os_linux.syscall(nr, a0, ..., a5)` の 1 つです。番号と構造体の並びは 32 ビットの Linux（riscv32）を手本にしています。WALI の ABI そのものではないのは、前回の記事に書いたとおり wasm32 向けにすでに組んだ資産が多く、`long` を 32 ビットのまま保ちたかったためです。同じ C のプログラムを Docker の Alpine と BrowserOS の両方で走らせ、出力を突き合わせる試験で、振る舞いが Linux と一致することを確かめています。

この形にしておくと、Linux 向けに書かれたソフトウェアがほぼそのまま動きます。言語のランタイムを移植するときも、「Linux としてビルドする」だけで済むことが増えました。

## 自分たちで用意したプロセスだけでなく、x86 の Linux アプリも動く

ここまでのプロセスは、こちらで wasm にビルドして用意したものです。それに加えて、BrowserOS は **x86-64 の Linux 向けに作られたバイナリも組み直さずに動かせます**。

仕組みは WSL1 に近い形です。ユーザー空間の x86-64 エミュレーター blink を wasm にして、BrowserOS の普通のプロセスとして動かします。blink は x86-64 の命令だけを模し、プログラムが `syscall` 命令で呼んだ Linux の syscall は BrowserOS のカーネルへ渡します。よく通る命令の並びはその場で wasm に変換して（JIT）速くしています。

Linux のカーネルごとエミュレーターで起動するのではなく、カーネルは BrowserOS のものを使うので、x86 のプログラムも wasm のプログラムと同じファイル、パイプ、ソケットを使えます。x86 の bash から wasm の python を呼ぶ、といったことも普通にできます。

その結果、Debian の `apt install` で入れた amd64 のパッケージがそのまま動きます。Inkscape のような GTK の GUI アプリも、Wayland のコンポジターを通して画面に出せます。

- よく使うものは wasm にして用意しておき、速く動かす
- それ以外は x86 のバイナリをそのまま動かして、互換性を取る

この 2 つを同じ OS の上で混ぜられる**ハイブリッド型**になっているのが、BrowserOS の特徴の 1 つです。

<!-- TODO: デスクトップで apt install した x86 のアプリが動いている GIF -->

## 実は、画面は全部 canvas に描いている

演習の画面には、ターミナル、エディター、ファイルの一覧、そして作ったものを確認するプレビューが並んでいます。一見ふつうの Web ページの部品に見えますが、**これらは全部 canvas に描かれています**。

BrowserOS には Linux と同じく `/dev/fb0`（フレームバッファー）と `/dev/input/event0`（入力デバイス）があります。その上で `windowserver` というプロセスが画面と入力を一手に持ち、アプリは windowserver に繋いで窓をもらいます。X や Wayland のサーバーと同じ役割です。ブラウザーの DOM は、最後にフレームバッファーを canvas へ貼るのと、キーやマウスの出来事を入力デバイスへ流すのにしか使っていません。

- **ターミナル**は、端末エミュレーターのプロセスが窓に文字を描いています
- **エディター**は、TypeScript で書いた自前のエディター lite-editor です。React で windowserver の窓に描いています
- **プレビュー**は、Firefox のエンジンである Gecko を wasm にビルドしたブラウザーが、OS の中で動いて窓に描いています。学習者が `localhost:3000` で立てたサーバーへは、OS の中のソケットで繋がります

つまり、ブラウザーの中でもう 1 つのブラウザーが動き、その中で学習者の Web アプリが表示されています。

![OS の中のブラウザー FireDog で progate.com を開いたところ](/images/progate-browser-os-overview/firedog.jpg)
*開発中のワークスペースで、OS の中で動くブラウザー FireDog を開いたところ。この窓も含めて、画面全体が 1 枚の canvas です*

## OS にしたから、GUI を伴う演習もできるようになった

画面が OS のデバイスになり、どのプロセスでも窓を開けるようになったことで、ターミナルとエディターだけでは作れなかった演習が作れるようになりました。ここからは、Progate で公開しているコースの実際の演習画面です。

### Word や Excel のようなオフィスソフト

文書、表計算、スライドのアプリが OS の中のプロセスとして動きます（冒頭の画面の表計算がそれです）。学習者がそこで文書を作り、保存したファイルを判定します。

![Word コースの演習画面](/images/progate-browser-os-overview/word.jpg)
*Word コースの演習。左の手順に沿って、右の文書を直していきます*

![Excel コースの演習画面](/images/progate-browser-os-overview/excel.jpg)
*Excel コースの演習。セルへの入力から関数・グラフまで、表計算のアプリを実際に操作して学びます*

https://progate.com/courses/feature/word

https://progate.com/courses/feature/excel

https://progate.com/courses/feature/powerpoint

### AWS

AWS の API を TypeScript で再現したサーバーと、管理コンソール、`aws` CLI を OS の中で動かしています。学習者はプレビューのブラウザーで管理コンソールを開き、S3 のバケットや EC2 のインスタンスを画面から作れます。同じものを `aws` CLI や Terraform から操作することもできます。本物の AWS のアカウントは要らず、課金の心配もありません。

![AWS コースの演習画面](/images/progate-browser-os-overview/aws.jpg)
*AWS コースの演習。OS の中のブラウザーで管理コンソールを開き、S3 のバケットを作ります。下の CloudShell からはコマンドでも操作できます*

https://progate.com/courses/feature/aws

### GitHub

本物の GitHub CLI（`gh`）と git が OS の中で動き、演習用の GitHub のモックサーバーと話します。リポジトリを作って push し、プルリクエストを出す、といった流れを、ブラウザーの中だけで練習できます。GitHub Actions の workflow を走らせるランナーもあります。

![Git/GitHub コースの演習画面](/images/progate-browser-os-overview/github.jpg)
*Git/GitHub コースの演習。OS の中のブラウザーで GitHub のシミュレーターを開き、リポジトリを作ります*

https://progate.com/courses/feature/git

### Stripe

Stripe の API を模したサーバーと本物の Stripe CLI、公式の SDK を OS の中で動かし、決済まわりの実装を練習できるようにしています。

![Stripe コースの演習画面](/images/progate-browser-os-overview/stripe.jpg)
*Stripe コースの演習。ダッシュボードで商品を登録し、ターミナルで動かしているアプリと結びます*

https://progate.com/courses/feature/stripe

### Swift

SwiftUI のアプリを書くと、ブラウザーの中の iPhone シミュレーターに画面が出ます。このシミュレーターも `/dev/fb0` に描く OS のプロセスです。Mac を持っていなくても SwiftUI の学習ができます。

![Swift コースの演習画面](/images/progate-browser-os-overview/swift.jpg)
*Swift コースの演習。コードを書き換えて「再コンパイル」を押すと、右の iPhone の画面が変わります*

https://progate.com/courses/feature/swift

このほかにも、Android（Kotlin と Jetpack Compose）、Docker、Kubernetes、Jupyter など、OS があるからこそ置けるものが増えています。

## unkernel との違い

最近、ブラウザーの中で Linux を動かす unkernel が話題になりました。

https://github.com/pithings/unkernel

Linux のカーネルそのものを wasm にコンパイルし、利用者のプログラムは aarch64 のバイナリをエミュレーター（インタープリターと wasm への JIT）で動かす、という作りです。本物のカーネルなので互換性が非常に高く、Alpine の apk のパッケージがそのまま入ります。

正直に言うと、これを見たときはかなり悔しかったです。ここまで書いてきたとおり、BrowserOS はずっと前から作り続けてきたものです。それなのに「ブラウザーの中の Linux」として先に世に出て、話題になったのは向こうでした。

とはいえ、中身を比べてみると BrowserOS は全然負けていません。見た目は似ていても、全く違う仕組みで動いています。

| | unkernel | BrowserOS |
| --- | --- | --- |
| カーネル | Linux そのものを wasm に | TypeScript で自作 |
| プログラムの形 | aarch64 のバイナリをエミュレート | wasm にビルドしたものを直に実行（x86-64 のバイナリはエミュレートも可） |
| プロセス | カーネルの中で管理 | プロセスごとに Web Worker |

一番の違いは、プログラムを **wasm として直に動かすかどうか**です。BrowserOS では Python や Node は wasm にビルドしてあるので、ブラウザーの JIT がそのまま効きます。手元で同じ処理を比べたところ、Node のループは約 14 倍、Python のループは約 7 倍、BrowserOS の方が速く終わりました。

また、本物の Linux であるぶん、unkernel では Python や Ruby を使うにも、まず apk でパッケージを入れ、そのバイナリをエミュレーターの上で動かす必要があります。手元で試したときは、Rust を入れるだけで 600MB を超えるパッケージを取ってきました。入れる手間に加えて、インストールとエミュレーターでの実行の分だけ CPU とメモリを使います。BrowserOS では、演習で使う言語のランタイムを wasm にして最初から用意してあるので、その分がかかりません。

これがハイブリッド型の強みです。よく使う言語やツールは wasm にして用意しておき、インストールなしで速く、軽く動かす。用意していないものが必要になったときだけ、x86 のバイナリを apt で入れてエミュレーターで動かす。すべてをエミュレーターに任せる作りでは、どちらか一方しか選べません。

<!-- TODO: 比べた条件（版・処理の中身）を載せるか、数字は出さず傾向だけにするか決める -->

学習の環境としては、学習者が実際に使う言語が速く動き、画面を持つアプリまでフレームレートを落とさずに扱えることが大事なので、BrowserOS はこの形を選んでいます。用意していないソフトウェアも、x86 のバイナリを動かす仕組みで apt から入れて動かせます。

言語の速さでも、画面を持つアプリをなめらかに動かせることでも、BrowserOS には BrowserOS の強みがあります。先を越された悔しさは、これから BrowserOS を世に出していくことで晴らしたいと思っています。

## おわりに

ユーザーごとの VM から、ブラウザーの中の自作 OS へ。サーバー側に実行環境を持たないので、演習を開けばすぐに動き、学習者が何人増えても実行の費用は増えません。そして OS にしたことで、ターミナルの演習の枠を超えて、GUI のアプリやクラウドのサービスまで演習の題材にできるようになりました。

Progate では、こうした基盤を一緒に作る仲間を募集しています。興味を持った方はぜひ声をかけてください。

<!-- TODO: 採用ページのリンク -->
