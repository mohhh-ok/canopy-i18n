# Canopy i18n
i18nライブラリです。

## Package Manager
bun

## Examples
できるだけコード量は少なく、シンプルなデザインにしてください。

- examples/react
- examples/ai

## バージョン管理
バージョンは手動で管理します。

## 秘密情報の検査（gitleaks）
- コミットの前: lefthook の pre-commit（`lefthook.yml`）が、stage した変更を `gitleaks git --staged` で調べ、秘密が見つかったときと gitleaks が入っていないときはコミットを止めます。
- CI: `.github/workflows/gitleaks.yml` が push と pull request のたびに履歴全体を調べます。`GITLEAKS_VERSION` はローカルの gitleaks の版とそろえてください。
- 入れ方: `brew install gitleaks` で gitleaks を入れ、リポジトリのルートで `bun install` を実行します（ルートの `prepare` が hook を入れます）。
- 本物の秘密でないと確かめた検出は、`.gitleaksignore` に Fingerprint を足します。ルールの無効化やパスの除外はしません。

## ドキュメント
ユーザーに公開しているドキュメントは複数あります。機能を変更したときは README.md と skills/SKILL.md の両方を更新してください。

- README.md
- skills/SKILL.md
  - AI assistant 向けの軽量リファレンスです。冗長にしないでください (目安: 250 行前後)。重複する例や詳細な型列挙は README.md 側に寄せます。

## 他要望

コードやコメント、ドキュメントを書く際は、一般的な言葉遣いを使用してください。
