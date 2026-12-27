# explain-plainly

PR の差分、実装内容、設計上の選択肢を、例え話を使わずに技術用語のままわかりやすく説明する Claude Code プラグインです。身近なたとえを使って説明する explain-like-im-middle-school プラグインも、同じリポジトリから配布しています。

状況: 運用中

## 2 つのプラグインの違いと選び方

- explain-plainly は、例え話を使わずに、技術用語のまま説明します。コード上の名前と実際の挙動を対応させて理解したいときに向いています。「わかりやすく説明して」「噛み砕いて説明して」のように頼むと使われます。
- explain-like-im-middle-school は、身近なたとえを使って、中学生にもわかるように説明します。予備知識がない分野の全体像をつかみたいときに向いています。「中学生にもわかるように」「身近なたとえで説明して」のように頼むと使われます。

どちらか一方だけをインストールすることも、両方をインストールすることもできます。

## explain-plainly でできること

次の対象を説明します。

- PR（URL または番号）
- ブランチの差分
- ファイルやディレクトリの実装
- 設計上の選択肢などのテーマ

説明では、次の方法で理解を助けます。

- 本題の前に、必要な用語や仕組みを短く説明します
- 何がどの順で起きるかを、番号付きの箇条書きで示します
- どの操作で何が起きるかを、変更前と変更後で並べます
- 専門用語は言い換えずに使い、初めて登場するときに説明を添えます

コードや資料から確かめられなかったことは「確認できていない」と書きます。

## インストール

ターミナルで、次の 2 つのコマンドを実行します。

```sh
claude plugin marketplace add kikeda1102/explain-plainly
claude plugin install explain-plainly@explain-plainly
claude plugin install explain-like-im-middle-school@explain-plainly
```

必要なプラグインの `install` コマンドだけを実行してください。マーケットプレイスを以前に追加していて explain-like-im-middle-school が見つからない場合は、次のコマンドで一覧を更新してからインストールします。

```sh
claude plugin marketplace update explain-plainly
```

インストールしたあとは、Claude Code を再起動するか、`/reload-plugins` を実行してください。

## explain-plainly の使い方

Claude Code で「わかりやすく説明して」「どう挙動が変わるか教えて」「メリット・デメリットを教えて」のように頼むと使われます。

```
この PR をわかりやすく説明して
```

スキル名を指定して呼び出すこともできます。引数には、PR の URL や番号、ブランチ名、パス、テーマを渡せます。

```
/explain-plainly:explain-plainly 123
/explain-plainly:explain-plainly src/auth
/explain-plainly:explain-plainly キャッシュを更新するきっかけについて
```

引数を省くと、現在のブランチと `origin/master` の差分を説明します。

## explain-like-im-middle-school の使い方

Claude Code で「中学生にもわかるように説明して」「身近なたとえで教えて」のように頼むと使われます。コード以外の話題にも使えます。

```
DNS は何のためにあるのか、中学生にもわかるように教えて
```

スキル名を指定して呼び出すこともできます。引数には、PR の URL や番号、ブランチ名、パス、用語を渡せます。

```
/explain-like-im-middle-school:explain-like-im-middle-school 123
```

PR を説明する場合は、GitHub CLI（`gh`）で対象の PR を閲覧できるようにしてください。

## ライセンス

MIT
