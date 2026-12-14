---
description: "このプロジェクト（alfred-paste-formatted-date）の AI 向けコンテキスト。参照順、プロジェクト概要、常に守る憲章の要点、アーキテクチャ制約、テスト・コード規約、禁止事項を扱う。タスク開始時に最初に読む。"
---
# AI_CONTEXT.md — alfred-paste-formatted-date

> このファイルは開発憲章（`docs/dev-charter/`）をこのプロジェクト向けにまとめたものです。
> AIツールはセッション開始時にこのファイルを読むことで、憲章全体を参照しなくても
> プロジェクトの方針を把握できます。

## Reference Order

AI はタスク開始時に以下の順で参照する:

1. `README.md`（概要・セットアップ）
2. `DEVELOPING.md`（ビルド・実装規約・命名規則）

必要に応じて以下を参照する（順不同）:
- `CONTRIBUTING.md`（PR・Issue ルール）
- `docs/architecture.md`（モジュール・コンポーネント構造）
- `docs/specification.md`（コマンドの動作）、`docs/ui-design.md`（結果アイテムの表示）
- `docs/configuration-builder.md`（このプロジェクトの Configuration Builder の使い方。型リファレンスは `docs/alfred-workflow-notes/`）
- `docs/alfred-gallery-readiness.md`（Alfred Gallery 提出基準のチェックリストと未対応項目）
- `docs/applied-charter-principles.md`（憲章のまとめ全文）

## Charter Lookup

作業の着手前に、次のいずれかに該当するか確認する。該当する場合は、編集の前に手順に従う。

- UI・ローカライズ・CI/ワークフロー・リリース・依存関係・ライセンス・PR/ブランチ運用を変更する
- 判断に迷う、または憲章に関係する不明点がある

1. `docs/dev-charter/CHARTER_INDEX.md` を読み、該当トピックのファイルを特定する
2. 特定したファイル（原則 1〜2 件）のみを読む
3. 参照後にユーザーへ提案・確認を行う

---

## Project Overview

Alfred 5 Script Filter ワークフロー。今日の日付を複数のフォーマットで生成・貼り付けする。
Go（サードパーティ依存なし）、`cmd/`+`internal/` レイアウト、CI/CD 完備。
対象: 個人〜3人規模の開発チーム。ライセンス: MIT。

```
cmd/paste-formatted-date-alfred/  ← Alfred が実行する唯一のバイナリ
internal/datecmd/                 ← コマンドディスパッチ（date / help）
internal/dateresolve/             ← クエリ → 対象日付の解決（相対オフセット・直接指定）
internal/datefmt/                 ← 日付フォーマット一覧・整形ロジック
internal/scriptfilter/            ← Alfred Script Filter JSON 型
workflow/                         ← Alfred パッケージ（info.plist / icon.png）
scripts/                          ← build-workflow.sh / extract-changelog.sh
```

詳細アーキテクチャ: `docs/architecture.md`

---

## Applied Charter Principles

憲章をこのプロジェクト向けにまとめた全文は [docs/applied-charter-principles.md](docs/applied-charter-principles.md)
（言語・コミット・セキュリティ・UI・マネタイズなどの詳細な規則を確認するときに読む）。常に守る要点:

- 変更範囲は必要最小限（YAGNI）。TODO/FIXME を残さない。不要な依存を足さない（stdlib のみ）
- Scope 厳守。重要な不明点は作業前に 1 回でまとめて質問する
- 仕様・ルール・構成の変更と同じ作業で、関連ドキュメント（`docs/`、`AI_CONTEXT.md`、`README.md` 等）を更新する
- `docs/dev-charter/` は直接編集しない（`git subtree pull` のみ）。憲章に関わる不明点は `CHARTER_INDEX.md` から該当ファイル（原則 1〜2 件）だけを読む
- Issue は、リポジトリオーナーを `assignee` にして作る（`--assignee @me`）
- 公開面（README、コミット、Issue/PR、公開 API の docstring、エラー・ログ）は英語。日本語版が正本（`README-jp.md`）で、英語版は同一コミットで同期する
- Conventional Commits（feat / fix / refactor / docs / chore）、機能単位、WIP 禁止
- Alfred の結果アイテム（`title` / `subtitle`）に Unicode 絵文字を使わない（代替は ASCII 記号）
- シークレットをコミットしない。`--no-verify` を使わない

---

## Project-Specific Rules

### Architecture Constraints

- `cmd/paste-formatted-date-alfred/main.go` は Alfred が実行する**唯一のバイナリ**。ビジネスロジックを書かない
- `internal/datecmd/` はディスパッチ・引数解析・結果組み立てのみ — 日付解決は `internal/dateresolve/`、フォーマットは `internal/datefmt/` に置く
- `internal/dateresolve/`・`internal/datefmt/` は Alfred 非依存の純粋ロジック — stdlib のみ使用し、単体でテスト可能に保つ
- すべての応答は `internal/scriptfilter.Response.Write()` を経由する
- `main()` は panic を `recover()` でラップする（未捕捉 panic = Alfred が空白表示になる）

### Testing Conventions

- `internal/dateresolve/`・`internal/datecmd/` をテスト対象とする（`go test ./...`）
- 外部 I/O は行わない
- 日付・時刻に依存するテストは `time.Now()` からの相対比較で書く（固定日付とのハードコード比較を避ける）

詳細な開発フロー・命名規則・コードレビュー手順は `DEVELOPING.md` を参照する。

### Go Development Environment (GO_TOOLCHAIN)

Go のバージョン管理方針・lint/format ツール選定・テスト方針・依存関係ポリシーは
Alfred/Go ワークフロー共通の一般方針であり、二重管理しないため
[`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Version Policy" / "Toolchain" / "Dependency Policy" を参照する。
新しい Go コードを追加する場合、または依存関係を変更する場合はこれに従う。

### Alfred Runtime (RUNTIME)

ユニバーサル（amd64+arm64）バイナリのビルド方針（インタプリタ不要、`lipo` でのマージ）は
一般方針のため [`docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md`](docs/dev-charter/topics/alfred/ALFRED_DEV_ENV.md)
の "Alfred Runtime" を参照する。

`workflow/info.plist` の Script Filter ノードの `script` キー（このプロジェクト固有のバイナリ名）:

```bash
./paste-formatted-date-alfred "$1"
```

### Configuration Management (CONFIG_BUILDER)

- **ユーザーが設定する値はすべて Config Builder に入れる** — `workflow/info.plist` の `userconfigurationconfig` 配列に追加する
- Alfred の `variables` キー（environment variable）は使わない。Config Builder で代替できる場合は必ず Config Builder を使う
- Config Builder の値は Alfred がスクリプト実行時に環境変数として自動で渡すため、スクリプト側では `os.Getenv()` で読める
- 新しい設定項目を追加するときは以下の型から選ぶ: `textfield` / `checkbox` / `select` / `file` / `password`
- 現時点でこのワークフローは Config Builder 変数を宣言していない（Python 版の `Use uv` / `Log Level` はテンプレート由来の未使用機能で、Go 移行時に廃止した）

### Code Style

- コメントは **「なぜそうするか」のみ** 書く。コードから自明な処理には書かない
- `gofmt` + `go vet`。CI で強制する
- すべての exported 関数・型に doc コメントを検討する（自明でないもののみ）

命名規則・コミットメッセージ形式・PR チェックリストは `CONTRIBUTING.md` を参照する。

### Performance

- Script Filter のレスポンスタイム目標: **100ms 未満**（コンパイル済みバイナリのため通常余裕がある）

依存関係ポリシー（サードパーティ依存を追加しない方針）は上記「Go Development Environment
(GO_TOOLCHAIN)」が参照する `ALFRED_DEV_ENV.md` の "Dependency Policy" を参照する
（二重管理しない）。

---

## AI Tool Assignments

- **使用ツール**: Claude Code、GitHub Copilot
- **標準担当の正本**: `docs/dev-charter/AI_COLLABORATION_RULES.md` の「AI Tool Responsibilities」と「Rules for Multi-AI Usage」
- **プロジェクト固有の上書き**: なし

---

## Prohibited Actions

- シークレット・認証情報・`.env` ファイルのコミット
- pre-commit フックのスキップ（`--no-verify` 禁止）
- `cmd/paste-formatted-date-alfred/main.go` へのビジネスロジックの追加
- テストでの実際の HTTP 通信
- デバッグ用 `fmt.Print*` 文の本番コードへの残置
- Alfred 結果アイテムへの Unicode 絵文字の使用
- ハードコードされた絶対パス（`$HOME` を使う）
- Config Builder で代替できる設定を Alfred の `variables` キー（environment variable）に直接書くこと
- AI に秘密情報を含むファイルやコードを渡すこと
- AI との会話ログのリポジトリへのコミット

---

## Development Commands and Release Process

開発フロー・コマンド一覧・リリース手順は `CONTRIBUTING.md` を参照する。

---

*このファイルは `docs/dev-charter/` の内容をプロジェクト向けにまとめたものです。
憲章が更新された場合（`git subtree pull` 後）は、このファイルも更新してください。*
