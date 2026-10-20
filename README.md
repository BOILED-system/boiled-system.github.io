# boiled-system.github.io

BOILED 公式サイト https://boiled-system.github.io のソース。GitHub Pages で公開している。

## 更新のしかた

1. `main` から作業用のブランチを切る（例：`update-schedule`）
2. ファイルを編集し、ブランチに push する
3. GitHub で `main` 向けの Pull Request を作り、変更内容を確認してマージする
4. マージされると自動で公開される。1〜2分後にサイトに反映される（成否は Actions タブで確認できる）

GitHub 以外のサービスにログインする必要はない。

## ルール

- **`main` に直接 push しない。** `main` への変更はそのまま本番公開になる。必ず Pull Request を経由する（自分でマージしてよい）。
- **このリポジトリは Public。** 中身は誰でも見られる。メールアドレス、パスワード、名簿など公開したくないものは入れない。
- 既存ページのファイル名・パスは変えない。外部（特に LINE 公式アカウント → `line/`）からリンクされている。
- ページを追加・削除したら `sitemap.xml` も更新する。
- 画像は `assets/img/` に置く。ファイル名は英数字にする。

## 手元での確認

`index.html` をブラウザで開くか、次を実行して http://localhost:8000 を開く。

```
python3 -m http.server
```

## 構成

```
index.html ほか   各ページ
style.css         共通スタイル
line/             LINE公式アカウントから開くページ
assets/img/       画像
.nojekyll         GitHub Pages の変換処理を止める（消さない）
```

## 引き継ぎ

GitHub organization `BOILED-system` の Owner 権限を後任に渡せば、それで完了。公開設定はリポジトリの Settings → Pages（Source：Deploy from a branch / `main` / `/(root)`）。
