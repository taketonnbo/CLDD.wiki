# クイックガイド（導入・運用）

[← Home に戻る](Home) | [← CLDD の概要・思想](CLDD-Overview)

---

## 1. 前提環境

- **Python**: `3.9` 以上（標準ライブラリのみで動作。`PyYAML` は任意導入で自動優先利用）
- **Git**: `2.20` 以上（`git worktree` 対応）
- **GitHub CLI (`gh`)**: Issue / PR / Sub-issues / レビュー連携に使用（認証済み: `gh auth status`）
- **OS**: Windows / Linux / macOS クロスプラットフォーム対応

---

## 2. Step 1: 対象リポジトリへの新規導入（`init_project.py`）

CLDD リポジトリをクローンし、`init_project.py` で対象リポジトリへ導入します。

```bash
git clone https://github.com/taketonnbo/CLDD.git
cd CLDD
```

### 対話モードで導入する場合
```bash
python init_project.py --target /path/to/your-repo
```

> **Windows / Git Bash 利用時の注意**: `/path/to/your-repo` はプレースホルダーです。実際の導入先パス（例: `"C:\Users\<user>\repos\my-app"` や相対パス `..`）へ置き換えて指定してください。Git Bash で先頭 `/` のパスをそのまま渡すと `C:\Program Files\Git\...` に自動変換され権限エラーになります。また、CLDD 本体は導入先リポジトリの**外側**にクローンして実行することを推奨します。

### 非対話モードで導入する場合

**日本語仕様書構成（`設計/原典/` 系）:**
```bash
python init_project.py \
  --target /path/to/your-repo \
  --name my-app \
  --lang ja \
  --base-branch main \
  --autonomous-mode epic_manual_merge \
  --non-interactive
```

**英語仕様書構成（`docs/specs/canon/` 系・ドライランで事前確認）:**
```bash
python init_project.py \
  --target /path/to/your-repo \
  --name my-app \
  --lang en \
  --base-branch develop \
  --autonomous-mode full_auto \
  --non-interactive \
  --dry-run
```

### `Autonomous mode`（自律モード）の違いと選び方

`init_project.py` の対話プロンプト（または `--autonomous-mode` オプション）で選択する設定は、`cldd.yml` の `loop.autonomous_mode` に保存されます。違いは **「Epic 統合 PR（`epic/<番号>-...` → ベースブランチ）を自動マージするか、人間の承認を待つか」** です。

| 項目 | `epic_manual_merge`（既定） | `full_auto` |
| :--- | :--- | :--- |
| **Epic 統合 PR のベースブランチマージ** | **自動マージ禁止**（統合 PR 作成後に停止し、人間の確認・承認を待つ） | **条件付き自動マージ**（`run-project-loop` 制御下で下記 5 条件すべてを機械確認後に自動マージ） |
| **マージ後の次工程** | 人間がマージ判断してから次サイクルへ進む | 自動マージ → 完了 Issue・不要ブランチ自動整理 → 中間校合（`collate-specs`）→ 次 Epic へ自律継続 |
| **向いているケース** | 既存プロジェクトや、Epic ごとの節目で人間が内容を確認してから取り込みたい場合 | 確定済み原典の完了後から、システム全体を一気通貫で構築・検証し切りたい場合 |

- **`full_auto` 時に自動マージが許可される必須条件**（1 つでも未達の場合は自動マージ禁止・停止）：
  1. 当該 Epic 配下の全子 Issue が Epic 統合ブランチへマージ済みであること
  2. 統合 PR の独立コンテキストによるレビューが完了し、未解決指摘 0 件かつ `CHANGES_REQUESTED` がないこと
  3. 最新ベースブランチを非破壊同期したうえで `verify_loop.py --full` が終了コード `0` で合格していること
  4. GitHub Actions CI の全必須ステータスチェックが合格し、コンフリクトがないこと
  5. マージ直後に `close-completed-issues`・`cleanup-branches` で整理し、独立コンテキストの中間校合（`collate-specs`）へ進むこと
- **共通の安全停止ガード**: `full_auto` であっても、①確定済み原典の改定・解釈確定判断、②破壊的・不可逆・外部課金／認証情報・重大ライセンスリスクを伴う判断、③連続失敗や `blocked` 2 件以上蓄積などの回復不能エラー、④Verifier 保護違反検知、のいずれかに該当した場合は直ちに安全停止してユーザーへ確認を仰ぎます。
- **導入後の変更**: いつでも `cldd.yml` の `loop.autonomous_mode` を書き換えることで切り替え可能です（詳細仕様: [`docs/cldd_yml_spec.md`](https://github.com/taketonnbo/CLDD/blob/main/docs/cldd_yml_spec.md) / [`core/rules/cldd_loop_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_loop_rules.md)）。

### 導入されるファイル構成（Core とプロジェクト固有の分離）

| 区分 | 配置先 | `--update` 時の扱い |
| :--- | :--- | :--- |
| **Core 管理領域** | `.cldd/tools/**`, `.agents/rules/cldd_*.md`, `.agents/skills/**`, `.cldd/manifest.json` | 最新版へ自動同期（ローカル改変ファイルは `--force` なしで保護） |
| **プロジェクト固有領域** | `cldd.yml`, `AGENTS.md`, `.agents/rules/project_rules.md`, 仕様書スケルトン（`設計/**` または `docs/specs/**`） | **一切上書きされない**（`--force` 併用時も含め完全保護） |
| **`.gitignore`** | `.agent_worktrees/`, `.agent_logs/` を重複なく非破壊追記 | 既存行を保持 |

---

## 3. Step 2: `cldd.yml` と `project_rules.md` の設定

導入後、対象リポジトリの 2 つの固有ファイルをプロジェクトに合わせて調整します。

### ① `cldd.yml` に技術固有ゲート（`gates.custom`）を登録

ビルド・型チェック・Lint・単体テストコマンドを `gates.custom` に追加すると、`.cldd/tools/verify_loop.py` が内蔵コアゲートと一括実行します。

<details>
<summary>Python プロジェクトの例</summary>

```yaml
gates:
  custom:
    - id: "ruff"
      name: "Ruff Lint"
      command: "ruff check ."
      timeout_sec: 120
      when_changed: ["**/*.py", "pyproject.toml"]
      skip_in_fast: false
      required: true
    - id: "pytest"
      name: "Pytest Suite"
      command: "python -m pytest"
      timeout_sec: 300
      filter_arg: "-k {filter}"
      skip_in_fast: false
      required: true
```
</details>

<details>
<summary>Node.js / TypeScript プロジェクトの例</summary>

```yaml
gates:
  custom:
    - id: "typecheck"
      name: "TypeScript Typecheck"
      command: "npm run typecheck"
      timeout_sec: 180
      when_changed: ["src/**", "tsconfig.json", "package.json"]
      skip_in_fast: false
      required: true
    - id: "unit-test"
      name: "Unit Tests"
      command: "npm test -- --run"
      timeout_sec: 300
      filter_arg: "-t {filter}"
      skip_in_fast: false
      required: true
```
</details>

Go / .NET を含む全キーの詳細は [`docs/cldd_yml_spec.md`](https://github.com/taketonnbo/CLDD/blob/main/docs/cldd_yml_spec.md) を参照してください。

### ② `.agents/rules/project_rules.md` に固有規約を記載
- 使用技術スタック・ディレクトリ構成
- アーキテクチャ境界・コーディング規約・テスト方針
- プロジェクト固有の禁止事項（機密情報・ライセンス確認等）

---

## 4. Step 3: 確定済み原典の作成（要件定義）

1. 仕様書ディレクトリ内の原典領域（日本語: `設計/原典/`、英語: `docs/specs/canon/`）に、共通原典と機能要件原典を配置します。
   - 既存コードや異本からドラフトを起こす場合は、`distill-canon` スキルで `spec.canon_draft_dir` へドラフト生成し、人間が査読・確定して原典へ昇格させます。
2. 以下のコマンドで原典の整合性（3 桁要件 ID 書式・重複 0 件・逆向きリンク 0 件・ディレクトリ階層）を検証します：

```bash
python .cldd/tools/check_canon_guard.py --validate
```

---

## 5. Step 4: 開発規模に応じた自律ループの実行

| やりたいこと | 使うスキル | 概要 |
| :--- | :--- | :--- |
| **単一 Issue を完遂したい** | `run-dev-loop` | 専用 worktree 作成 → 実装・テスト → `verify_loop.py --full` → 分割コミット・PR 作成 → 独立 `review-pr` → 指摘対応 → 収束 |
| **複数子 Issue を束ねる Epic を完遂したい** | `run-epic-loop` | Epic 統合ブランチ作成 → `epic_tracker.py` で依存・最大 3 並列制御 → 各子 Issue を `run-dev-loop` 実行 → 直列マージ → 統合 PR 作成 |
| **原典完了後からプロジェクト全体を構築し切りたい** | `run-project-loop` | `project_tracker.py` で全要件 ID 追跡 → ロードマップ策定 → Epic/Issue 自動起票 → `run-epic-loop` → 自動マージ（`full_auto` 時）→ 中間校合（`collate-specs`）→ 全要件 `verified` で完了 |
| **既存コードと仕様のズレを調査したい** | `collate-specs` | 異本を実コードと同期後、独立コンテキストで原典と 4 分類校合し原因層を切り分け |

---

## 6. Core のアップデート同期（`--update`）

CLDD 本体に改善が入った際は、以下のコマンドで導入先リポジトリの Core 管理領域のみを安全に最新化できます。

```bash
# 変更内容を事前確認（ファイルは変更されない）
python init_project.py --target /path/to/your-repo --update --dry-run

# Core 管理ファイルのみ更新（ローカル改変のある Core ファイルは自動保護）
python init_project.py --target /path/to/your-repo --update

# ローカル改変された Core ファイルも強制上書き（※プロジェクト固有ファイルは保護維持）
python init_project.py --target /path/to/your-repo --update --force
```

---

## 7. よく使う CLI コマンドチートシート

導入先リポジトリのルート（または専用ワークツリー内）で実行します。

```bash
# cldd.yml のバリデーションと解決済み設定のダンプ
python .cldd/tools/cldd_config.py

# 統合検証（開発途中の高速ループ）
python .cldd/tools/verify_loop.py --fast --filter "<テスト条件>"

# 統合検証（PR 作成前・レビュー対応後の最終フルゲート）
python .cldd/tools/verify_loop.py --full --base main --prefer-origin-base

# 専用ワークツリーの作成・一覧・削除・整理
python .cldd/tools/worktree_manager.py create --issue 12 --branch feat/12-sample --base main --json
python .cldd/tools/worktree_manager.py list --json
python .cldd/tools/worktree_manager.py remove --issue 12 --force --json
python .cldd/tools/worktree_manager.py prune --json

# ベースブランチの非破壊マージ同期（コンフリクト時は exit 2 / --abort でロールバック）
python .cldd/tools/sync_branch.py --base main --json
python .cldd/tools/sync_branch.py --base main --abort --json

# 原典要件トレース・全体進捗確認（Project Loop）
python .cldd/tools/project_tracker.py --scan-canon --status --json
python .cldd/tools/project_tracker.py --sync-github --next --json

# Epic 進捗・並列スロット・次アクション確認（Outer Loop）
python .cldd/tools/epic_tracker.py --epic 1 --next --json
```

---

**次のページ**: [ルール・スキル・ツール一覧 →](Rules-and-Skills)
