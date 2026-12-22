# AGENTS.md — AME Agent Chat

AI エージェント（OpenCode 等）が本リポジトリで作業する際の指針。

## プロジェクト概要

OpenCode（AI Agent）をリッチな UI で安全・低コスト運用する **Windows / Linux / macOS 対応** ローカル開発環境。
pnpm workspace モノレポ。要件は GitHub Issue #1（統合要件書）/ #2（チャット機能要件書）、および分割タスク #3〜#27 を参照。

## パッケージ構成

| パッケージ                   | パス                  | 役割                                                             |
| ---------------------------- | --------------------- | ---------------------------------------------------------------- |
| `@ame-agent-chat/shared`     | `packages/shared`     | 共通型定義（Tier/Effort/Session/SSE/Command 等）                 |
| `@ame-agent-chat/agent-core` | `packages/agent-core` | BFF（Hono）・LLM ルーター・OpenCode SDK 接続（ポート 30010）     |
| `@ame-agent-chat/gatekeeper` | `packages/gatekeeper` | ファイル I/O 制御・承認フロー（Hono+SQLite・ポート 58780）       |
| `@ame-agent-chat/frontend`   | `packages/frontend`   | React PWA（Vite・ポート 51730）                                  |
| `@ame-agent-chat/docs`       | `packages/docs`       | ドキュメントサイト（VitePress・ポート 51740・GitHub Pages 公開） |

## 主要コマンド

```bash
pnpm install            # 依存インストール
pnpm typecheck          # 全パッケージ型チェック（tsc --noEmit）
pnpm lint               # ESLint（フラット設定）
pnpm lint:fix
pnpm format             # Prettier 整形
pnpm format:check
pnpm test               # ユニットテスト（agent-core / frontend / gatekeeper）
pnpm dev                # opencode serve 自動起動 + 全パッケージ並列 dev 起動
pnpm build              # 全パッケージビルド
pnpm start              # ワンコマンド起動（Docker + Gatekeeper + Frontend + ブラウザ）
pnpm stop               # 停止（コンテナ down + プロセス終了）
pnpm docs:dev           # ドキュメントサイト dev（http://localhost:51740）
pnpm docs:build         # ドキュメントサイト ビルド（GitHub Pages 用）
pnpm docs:preview       # ビルド結果のプレビュー
pnpm -r --filter <pkg> <script>  # 個別パッケージ実行
```

**注意**: 変更後は必ず `pnpm typecheck` / `pnpm lint` / `pnpm format:check` を実行して品質を担保すること。

**pre-commit（静的解析）前提**: pre-commit は eslint/prettier を `node_modules/.bin` から直接起動するため、コミット前に `pnpm install` 済みであること。未導入時はフックが案内を出して失敗する。

**Node バージョンの単一情報源**: `.node-version`（CI の実行バージョンをパッチ固定）。Node メジャー昇格時は `.node-version` / `package.json` の `engines.node` / `docker/Dockerfile` の `FROM node:*` を同時に更新する（CI が `.node-version` と Dockerfile のメジャー一致を検証）。

**CI（静的解析）**: `.github/workflows/ci.yml` が push(main) / pull_request で `typecheck`・`lint`（eslint `--max-warnings=0`）・`format:check`・`build` を実行する。

### Docker（Agent Core + OpenCode 同居コンテナ）

```bash
WORKSPACE_DIR=$(pwd) docker compose up -d --build   # 起動
docker compose logs -f agent                         # ログ
docker compose down                                  # 停止
```

Frontend(51730)/Gatekeeper(58780) はホスト起動。コンテナは Agent Core(30010・公開) + OpenCode(40960・非公開) のみ。

**注意**: コンテナは `node`(uid 1000) で実行。Linux ホストでは `WORKSPACE_DIR` の所有 uid を 1000 に合わせること（Windows / macOS の Docker Desktop は自動解決）。

**ログ (Issue #73)**: Agent Core のログは既定で OS 一時ディレクトリ配下（Docker ではコンテナ内 `/tmp`・Linux では tmpfs のことが多い）に書かれるため、コンテナ再作成や OS 再起動で消える可能性がある。恒久的に保持したい場合は `LOG_FILE` をボリュームマウント先（例: `/workspace/logs/agent-core.log`）に設定するか、`LOG_FILE` の親ディレクトリを volume 化すること。

## ポート割当（要件 #1 §2.6）

| コンポーネント   | ポート                                                          |
| ---------------- | --------------------------------------------------------------- |
| Frontend (PWA)   | 51730                                                           |
| Agent Core (BFF) | 30010                                                           |
| OpenCode Server  | 40960（コンテナ内のみ / `pnpm dev` ではホスト自動起動）         |
| Gatekeeper API   | 58780（ホスト OS）※要件 §2.6 の 87880 は TCP 上限超過のため修正 |

## UI 設計

フロントエンド実装時は **ame-ui スキル**（`ame-ui-philosophy` / `ame-ui-typography`）に準拠すること。

- 8px グリッド・`rounded-md/lg`・引き算のデザイン・余白で構造化
- `--color-primary`（1ポイントカラー 5 プリセット）+ ライト/ダークモード
- Google Fonts（Noto 系）必須・i18n(ja/en)・WCAG 2.1 AA

## レビュー（AME AI Review System）

- AI レビューは常駐サーバ（`AME-Team/AME-AI-Review-System` v1.0）が実行する。リポジトリ側に設定・workflow・スキルは置かない。
- PR 作成時（draft を除く）に自動でレビューが投稿される。再レビューは PR コメントに `/request-review` を投稿する。
- 指摘スレッドへの返信には `@ame-ai-reviewer-server` を付けると、AI が最新の diff を確認して返答する。
- 旧 pre-commit の AI レビューフック（Gate 1）と CI ラッパ（`review_command.yml` / `review_reply.yml`）は撤去済み。
- 詳細は hub リポジトリの README / docs を参照。
- **Python/Shell ソース導入時（S2・要件 #3.3.1）は、`.pre-commit-config.yaml` に ruff/mypy/shellcheck を再導入し、`.github/workflows/ci.yml` に該当ステップを追加すること。**

## テスト基盤

- `pnpm test` でユニットテスト実行（agent-core / frontend / gatekeeper）。
- **agent-core**: `node --import tsx --test` で実行。`.mjs`（SDK を変換不要で直接検証）に加え、
  TS ソース（`src/*.ts`）を import するテストも tsx ローダー経由で同一ランナー上で検証できる（Issue #73）。
- **frontend**: `tsx --test "tests/*.test.ts"`（store 等の TS + ブラウザ前提モジュールを TS ローダーで実行）。
  - Node には localStorage が無いため、store を import するテストは `tests/polyfill-localStorage.ts` を先に import する。
- **gatekeeper**: `node --import tsx --test` で実行（起動契約 + ファイル I/O ポリシー分類）。
- テスト追加時は lint（`eslint src tests`）と CI（`.github/workflows/ci.yml` の Test ステップ）に含まれることを確認する。

## コーディング規約

- TypeScript 厳密モード（`tsconfig.base.json`）。`verbatimModuleSyntax` 有効 → 型は `import type`。
- コメントは必要最小限（コード意図が自明なら書かない）。
- 依存ライブラリ追加時は、それが既存スタックと整合するか確認すること。
