# Git講習 練習リポジトリ

このリポジトリでは、cloneからPull Request（PR）の作成までを練習します。`members/` に自分のファイルを1つ作り、PRがマージされると、GitHub Pagesのメンバー一覧に表示されます。

## ルール

- `members/` の中に、**自分の名前のファイルを1つ新しく作ります**（例：`members/taro.md`）
- ファイル名は**半角の英小文字と数字だけ**にします。他の人と同じ名前は使えません
- ファイル名も中身も公開されるので、**名前はニックネーム**にしてください
- 業務に関する情報は書かないでください
- ほかの人のファイルや `index.html` は編集しないでください

## 記入例

`members/taro.md` を作り、次の3行を書きます。

```text
名前：たろう
好きなゲーム：ゼルダの伝説
ひとこと：よろしくお願いします！
```

## 手順

以下は `taro` の例です。`taro` の部分を自分の名前に置き換えてください。

| No | やること | コマンド例 |
|---:|---|---|
| 1 | リポジトリをコピーする | `git clone https://github.com/kosukemiurajp/forPractice.git` |
| 2 | リポジトリに移動して、最新の `main` を取得する | `cd forPractice` → `git switch main` → `git pull` |
| 3 | 自分用のブランチを作る | `git switch -c join/taro` |
| 4 | `members/taro.md` を作って3行を書き、状態を確認する | `git status` |
| 5 | 記録するファイルを選び、内容を確認する | `git add members/taro.md` → `git diff --staged` |
| 6 | コミットする | `git commit -m "taro 参加します"` |
| 7 | ブランチをGitHubに送る | `git push -u origin join/taro` |
| 8 | PRを作成する | GitHubの画面で「Compare & pull request」を選び、PRを作成 |
| 9 | 講師のレビュー後、マージを待つ | マージ後1～2分でページに反映 |
