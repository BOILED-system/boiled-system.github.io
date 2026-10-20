# CLAUDE.md

BOILED（東大のダンスサークル）の公式サイト。ビルド工程のない静的サイト（HTML/CSS/画像）。

## 前提

- リポジトリ直下がそのまま GitHub Pages（https://boiled-system.github.io）で公開される。`main` への push = 本番公開。
- リポジトリは Public。個人情報・秘密情報を入れない。
- `line/` は LINE 公式アカウントのリッチメニュー等からリンクされているページ。URLを変えるとLINE側のリンクが切れる。
- 既存ページのURL（ファイル名・パス）は外部からリンクされている可能性があるので、変更する場合はユーザーに確認する。
- `.nojekyll` は消さない。

## ルール

- 共通スタイルは `style.css`、LINE用は `line/style_line.css`。
- ページを追加・削除したら `sitemap.xml` も更新する。
- `main` に直接 push しない。作業ブランチ → Pull Request → マージの順で反映する（ブランチ保護は Free プランで使えないため運用ルール）。
- `main` へのマージ・push はユーザーに確認してから行う（= 本番公開）。
