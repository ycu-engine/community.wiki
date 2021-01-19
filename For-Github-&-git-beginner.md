# Github & git の初心者向けページ

EngineではGithub（ギットハブ）をふんだんに利用して活動をしていきます。そして、そのためにはある程度Githubとgit(ギット)についての知識がなくてはいけません。
このページを読むことでGithubとgitについて簡単に知りましょう！

# Githubについて

みなさんが今利用しているWebサイトは[Github](https://github.com/)というサイトで、このサイトは一言で表すと`人々がソフトウェアを構築するための手段`です。

Githubには様々な機能があります。その中の主な機能として以下の3つを紹介します。

- プログラムのソースコードをサーバーにアップロードし、他人と共同に編集したりすることができる。（gitプロバイダーとしての機能）
- 他の人のソースコードを修正したりして、世界中のソフトウェアをより良いものへとしていく。（OSSプラットフォーム）
- プログラミングに関わること以外についてでもタスクを整理したり、資料（まさに今見ているWiki）を作成したりと、組織管理としての機能

## gitプロバイダーとは

gitプロバイダーとは、ソースコードをサーバーにアップロードしたり、それをダウンロードしたり、他の人と共有できるようにしたりできるようにする機能を提供するサービスのことです。

有名どころでは Github以外に

- [Bitbucket](https://bitbucket.org/)
- [Gitlab](https://about.gitlab.com/)
- などなど...

があります。これらはどれも前述のgitプロバイダーとしての機能を持っています。感覚的にはGoogleドキュメントのプログラミング版だと思っていただいても差し支えないかと思います。

## OSSとは

OSS(オーエスエス)とはオープンソースソフトウェア(Open Source Software)の略でプログラムのソースコードを公開していることを表します。また、中には世界中のコントリビューター（協力者）にプログラムのバグ報告や修正プログラムなどを出してもらって管理されているものもあります。EngineでもPython版Linebotにコントリビュートしたことがあります。OSSのプラットフォームはgitプロバイダーであれば兼ね合わせていることが多いです。

## 組織管理機能

Githubには組織管理機能があり、Engineはまさにその組織となっています。組織の中でも様々なことができますが、知っておいて欲しいこととして、組織内にチームを作ることができます。Engineのチームとは違いますが、Engineのチームと対応しているものもあるはずです。
具体的には`@ycu-engine/core`のようにすると`core`チームに所属しているチームのことを示すことができます。オリエンテーションで説明した質問の作成の仕方でも関係者に`@ycu-engine/core`があったはずです。`@ycu-engine/core`にはEngineの中でのプログラムリーダー的な人が所属していて、受け取った質問を適切な人に割り振ったりするための役割などを持っています。

そのほかにもいろいろ機能はありますが、今回はここまででいいでしょう。

# gitについて

gitとはソースコードなどの変更履歴などを管理する***バージョニングソフトウェア***です。つまり、いつどこで誰が何をどのように変更したのかというのを記録・管理してくれます。これによって複数人で共同に開発することが容易になります。

gitにはリモートとローカルの2つの世界が存在しています。リモートとはGithubのようなサーバー上のソースコードのことで、ローカルとはあなたのPCの中にあるソースコードのことです。リモートのソースコードをローカルにダウンロード（`pull`）したり、ローカルのソースコードをリモートに（`push`）したりすることができるようになります。

## gitを使ってみる

それでは実際にリモートにあるソースコードを`pull`して、そのファイルを編集した後にリモートへ`push`してみましょう！
今回編集するのは[Engineの公式HP](https://ycu-engine.github.io/)です。ここにあなたの情報を反映させましょう。

### ステップ0 もろもろ準備

#### 準備1 `Github Desktop`のインストール

Githubでgitを利用するには主に2通りの方法があります。

1. `Github Desktop`を利用して視覚的にgitの操作をする
2. gitコマンドを入手してターミナル（黒い画面）からgitの操作をする

2の方法は追加のアプリなどが不要で中級者〜上級者以上は主に2の方法を使いますが、初心者が使うには少し難しいのではじめのうちは1の`Github Desktop`を利用することをお勧めします。

以下のURLから`Github Desktop`を入手してください！

- https://desktop.github.com/

#### 準備2 Githubアカウントの作成

まだGithubのアカウントを持っていない場合は、以下のURLからGithubのアカウントを作成してください！Githubは社会に出た後も利用するサービスになる場合がほとんどなので、メールアドレスは学校メールではなく個人メールがお勧めです。

- https://github.com/join

#### 準備3 Engineのチームメンバーになる

アカウントが作成できた場合は、「自分のアカウント名」と共にSlackで管理者に連絡してください。
Engineへの招待を送ります！

#### 準備4 プログラムを書くためのエディターを入手する

プログラムは普通のメモ帳などでも書くことができますが、プログラムを書くための専用のエディターを使うことをお勧めします。

エディターは色々なものがありますが、Engineでは[Visual Studeio Code(略してVSCode)](https://azure.microsoft.com/ja-jp/products/visual-studio-code/)の利用を推奨しています。ほかに好きなエディターがある場合は構いませんが、理由がない場合はVSCodeを利用するといいでしょう。

#### 準備5 リモートのソースコードを覗いてみよう

EngienのHPのソースコードは https://github.com/ycu-engine/ycu-engine.github.io にあります。EngineのHPは[Gatsbyjs](https://www.gatsbyjs.com/)という`JavaScript`のフレームワークで作成されており、細部を変更するには`JavaScript`の知識が必要です。今回は自分の情報を追加するだけなので、手順通りに行えば問題ありません。

メンバーの情報がある場所は、`src > data > members.ts`というファイルです。このファイルをみると他のメンバーの情報があることがわかるでしょう。今回はここに自分の情報を付け足します。

#### 準備6 Node.jsとyarn

Node.jsとは、JavaScriptという言語をパソコンで動作させるためのソフトウェアです。インストールについてはProgateのインストール方法がわかりやすいのでそれを参考にしてみてください。

- [Windowsの方](https://prog-8.com/docs/nodejs-env-win)
- [MacOSの方](https://prog-8.com/docs/nodejs-env)

手順通りにして、Node.jsがPCにインストールされた後は`yarn`というソフトウェアを入手します。EngineのHPは`yarn`というツールを利用しています。

ターミナル or コマンドプロンプトで以下を実行してください。

```shell
npm install -g yarn
```

その後
```shell
yarn -v
```

として`1.22.10`などと表示されれば問題ありません。

### ステップ1 リモートのソースコードをローカルに`clone`する。

あれ、さっきはリモートのソースコードをローカルにダウンロードすることを`pull`って言わなかったっけ？と思った君、正解です。正解なんですが、一番初めにソースコードをダウンロードするときは*そっくりそのまま*`clone`するという意味で、最初は`clone`という動作を行います。

準備段階でインストールした`Github Desktop`を開いてください。

以下の画像のようにすると`clone`することができます。URLには`https://github.com/ycu-engine/ycu-engine.github.io`を入力してください。

![Github Desktopでクローンする方法](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/github_desktop_how_to_clone.png?raw=true)

### ステップ2 新しいbranchを作成し切り替える

gitにはbranch(ブランチ)という概念があります。

![git:branchのイメージ](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/open_terminal_and_install_with_yarn.png?raw=true)

branchはそれぞれの作業を同じ別の軸として切り離して、作業が完了したりした段階で元の軸に合わせることを可能にすることができます。こうすることで、それぞれが同時にソースコードを変更しても他の人に上書きされるといったことをなくすことができるようになります。

`Github Desktop`を使うと簡単にbranchを作成することができます。したの画像の指示に従って、branch名を入力する箇所には`feature/add-member-<自分の名前>`としてください。

![branchの作り方](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/how-to-create-branch.png?raw=true)

`create branch`を押せばbranchが作成され、自動的にそのbranchに切り替わります。

### ステップ3 サイトを動かすために必要なものをインストールする

その後したの画像の通り、`Open in Visiaul Studio Code`を押すことでエディターが開きます

![Visual Studio Codeで開く](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/where_is_open_in_vscode.png?raw=true)

すると`Visual Studio Code`が開くので、画像のようにターミナルを開いて`yarn`と入力し実行してください。

![ターミナルを開いてyarnと実行する](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/open_terminal_and_install_with_yarn.png?raw=true)

すると、自動でインストールが進むのでそのまましばらく待ちましょう。

### ステップ4 自分の情報を付け加える

`src/data/member.ts`を開いてください。

![ファイルを開く](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/open-src_data_member.ts.png?raw=true)

#### ステップ4.1 自分の名前を名前一覧に追加する

Engineのサイトでは名前の不適切な名前をできないようにメンバーの名前一覧とメンバーの情報は分けて保存されています。まずは、自分の名前を名前一覧に追加しましょう！

![名前一覧に追加](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/add_memebr_name.png?raw=true)

#### ステップ4.2 自分の情報をメンバー一覧に加える

次はメンバー一覧に自分の名前を含めその他の情報なども加えましょう。ファイル下部の`members`という場所に自分の情報を付け加えてください。

![メンバー情報の追加](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/add_member_info.png?raw=true)

また、画像の内容以外にも`Twitter`や`Github`などのソーシャルアカウントの紐付けや、自己申告で自身のスキルセットを書いたりすることができます。具体的にどうゆう情報を加えられるかについては、`export interface Member {`で始まる箇所を確認してみてください。

#### ステップ4.3 ファイルを保存する

ここまでできたらファイルを保存しましょう。

- MacOSの方は`⌘ + S`
- Windowsの方は`Ctrl + S`
- もしくは、下の画像のようにやっても構いません。

![ファイルの保存](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/save_file.png?raw=true)

### ステップ5 変更内容をcommitしてpushする

ここまでの変更をgitの変更履歴に追加しましょう。gitの変更履歴に追加することをcommit（コミット）するといいます。`Github Desktop`を開いてください。

![commitする](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/commit_file_change.png?raw=true)

![pushする](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/publich_branch.png?raw=true)

### ステップ6 Pull Requestを作成する

`push`が完了すると、`Create Pull Request`というボタンに変わるので、ボタンを押してPullRequest（プルリクエスト、PRと略されることもある）を作成する。

Pull Requestとは、自分が新しいブランチで行った変更を元のブランチに取り込んでもらうための依頼のことです。EngineのHPではPull Requestを送ったあとに変更内容についてレビューしてもらう必要があります。レビューすることで既存のHPが壊れてしまうことをできる限り防ぐことができます。

ボタンを押すと、ブラウザが立ち上がるので画像のように適宜変更してください。

![PRを作成する](https://github.com/ycu-engine/community/blob/main/image/git_github_tutorial/create_pr.png?raw=true)

### ステップ7 レビューしてもらう

レビューしてもらうまでしばし待ちましょう。

### ステップ8 mergeする

レビューでOKをもらった後はmerge(マージ)しましょう！mergeとは変更内容をもとのソースコードに取り込むことです。

### おわり

今回のGithubとgitを利用した流れはその他のプロジェクトについても同様なので、是非覚えていってください！

今後自身の情報を変更したい場合は今回と同じ手順で自分の情報を書き換えてPull Requestを作成しましょう！
