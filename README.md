# explain-plainly

PR の差分、実装内容、設計上の選択肢を、例え話を使わずに技術用語のままわかりやすく説明する Claude Code プラグインです。

状況: 運用中

## できること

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
```

インストールしたあとは、Claude Code を再起動するか、`/reload-plugins` を実行してください。

## 使い方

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

## ライセンス

MIT
