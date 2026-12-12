# kk2a-blog での作業

## 依頼から PR まで

- 機能追加、修正、記事や文書の変更を頼まれたら、追加の指示を待たずに PR を作成する。既存 PR の修正は同じブランチに反映する。相談、調査、レビュー、構成案や文案の提示だけならファイルを変更しない。作業範囲の指定を優先する。
- 利用できる場合は共通スキル `pr-development` を使う。新規の変更は最新の `origin/main` から作業ブランチを切り、別件の変更を含めない。
- 検証後、対象ファイルだけをコミットする。末尾には空行を挟んで `Co-authored-by: Codex <codex@openai.com>` を入れる。作業ブランチを push し、[テンプレート](.github/pull_request_template.md) に沿って日本語で PR を作成または更新する。最新の CI を確認し、PR の URL と検証結果を報告する。

## 記事と公開範囲

- 記事の執筆、加筆、推敲、MDX 化、記事レビューには [kk2a-blog-writing](.agents/skills/kk2a-blog-writing/SKILL.md) を使う。スキル一覧に出ない場合もリンク先を読む。
- このリポジトリは公開されている。記事や PR が下書きでも、push した原稿や画像は誰でも読める。非公開の資料を含む場合や公開してよいか判断できない下書きはローカルに留め、push 前に確認する。
- `main` への反映で本番デプロイが始まる。直接 push しない。マージ、自動マージの有効化、本番 D1 の更新、記事の公開、デプロイはそれぞれ明示的に依頼された場合に限る。

## ローカルでの検証

Node.js は `.nvmrc`、pnpm は `package.json` の指定に合わせる。依存関係の管理とスクリプトの実行には pnpm を使う。初回は `pnpm install --frozen-lockfile` を実行する。

変更箇所のテストに加え、CI と同じ順に次のコマンドを実行する。表示を変えたら PC とスマートフォンの幅で確認する。

```sh
pnpm check
D1_DATABASE_LOCATION=local pnpm prepare-content
pnpm build
```
