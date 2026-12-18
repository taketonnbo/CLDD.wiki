# ルール・スキル・ツール一覧

[← Home に戻る](Home) | [← クイックガイド](Quick-Guide)

本ページでは、CLDD に収録されている **共通ルール（全 6 ファイル）**・**共通スキル（全 16 スキル）**・**汎用 Python ツール群（全 9 ツール）** の完全一覧をまとめています。

---

## 1. 共通ルール一覧（`core/rules/` → 導入先 `.agents/rules/`・全 6 ファイル）

導入先では、以下の 6 つの共通ルールとプロジェクト固有ルール（`.agents/rules/project_rules.md`）を組み合わせて運用します。

| ファイル | タイトル | 主な規定内容 |
| :--- | :--- | :--- |
| [`cldd_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_rules.md) | CLDD（校合駆動開発）運用ルール | 3 層構造（原典／原典ドラフト／異本）、原典 Read-Only 権限分離、3 桁要件 ID（`CN-*-*` / `CN-*-INV-*`）、粒度判定 3 試験、異本カテゴリ作成基準、日英パス設定と原典機械保護 |
| [`cldd_loop_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_loop_rules.md) | ループエンジニアリング運用ルール | 統合検証ハーネス（`verify_loop.py`）、Verifier 保護、停止条件・エスカレーション基準、専用ワークツリー既定運用、コンテキスト分離原則、改善ループ、Epic 運用（Outer Loop）、Project 運用（`full_auto` 条件含む） |
| [`cldd_branch_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_branch_rules.md) | ブランチ運用ルール | `cldd.yml` の `project.default_branch` 基準のブランチ命名規則（`<Type>/<Issue番号>-<説明>`）、派生元、Epic 統合ブランチ（`epic/<Epic番号>-<説明>`）、マージフロー |
| [`cldd_git_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_git_rules.md) | Git 操作ルール | Semantic Commit 規約（`<Type>: <Emoji> #<Issue番号> <Subject>`）、レイヤー・責務ごとの分割コミット粒度、`.gitignore` 保護、コミット前チェック |
| [`cldd_issue_pr_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_issue_pr_rules.md) | Issue / PR 作成ルール | Issue 5 セクション必須構成、ラベル運用（`cldd.yml` 連携）、GitHub Sub-issues 紐づけ、PR 記述・セルフレビュー観点、レビュー重要度 4 段階（Critical/Major/Minor/Nit）、`gh` UTF-8 文字化け防止規約 |
| [`cldd_ui_spec_rules.md`](https://github.com/taketonnbo/CLDD/blob/main/core/rules/cldd_ui_spec_rules.md) | UI 仕様書・デザインシステム運用ルール | UI を持つプロジェクト（Web / Mobile / Desktop）向け任意適用ルール。画面設計 UI 仕様書、デザイントークン、状態表現、Mermaid 規約 |

---

## 2. 共通スキル一覧（`core/skills/` → 導入先 `.agents/skills/`・全 16 スキル）

### 2.1 CLDD 仕様管理系（6 スキル）

| スキル名 | 概要 | 主な利用シーン・同梱資産 |
| :--- | :--- | :--- |
| **[`collate-specs`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/collate-specs/SKILL.md)** | 異本（As-Is）を実コードと同期したうえで、独立コンテキストで原典（To-Be）と 3 桁要件 ID 単位に突合し、4 分類校合レポート出力・原因層切り分け・次アクション分岐を実施 | バグ調査、機能追加の実装漏れ確認、Epic 完了後の中間校合、定期的な仕様ドリフト監査 |
| **[`sync-specs`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/sync-specs/SKILL.md)** | 実コードと異本仕様書（As-Is）の乖離を検出・棚卸しし、異本を直接書き換えて最新化（確定済み原典は一切変更しない） | 仕様書の陳腐化解消、直近 Issue・特定機能の異本同期 |
| **[`distill-canon`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/distill-canon/SKILL.md)** | 異本やバイブコーディング成果から、人間が数分で本質を把握できる軽量な原典ドラフトまたは改定 RFC を `spec.canon_draft_dir` へ抽出・蒸留 | 既存異本からの原典化・改定提案（モード A）、バイブコーディング成果の逆輸入（モード B）。日英標準テンプレート 4 種同梱 |
| **[`create-functional-spec`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/create-functional-spec/SKILL.md)** | 原典の領域 `<AREA>` と 1 対 1 で校合できる 2 セクション構成・原典リンク・3 桁要件 ID アンカー付きの機能仕様書（異本 / As-Is）を作成 | 新規機能の基本設計（機能仕様書）作成 |
| **[`create-detailed-design`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/create-detailed-design/SKILL.md)** | 3 種別（機能別・アーキテクチャ・非機能設計）、コンポーネント依存フローチャート必須、クラス図禁止、最大 6 アクター固定順シーケンス図の詳細設計書を作成 | 技術設計・アーキテクチャ設計・データモデル／永続化設計の作成 |
| **[`create-ui-spec`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/create-ui-spec/SKILL.md)** | 任意の UI フレームワーク（Web / Mobile / Desktop）で利用できる 3 分類・6 セクション構成・トークン名と適用箇所のみの画面設計 UI 仕様書を作成 | UI 画面を持つプロジェクトの画面設計作成 |

### 2.2 GitHub Issue / PR・自律開発ループ系（10 スキル）

| スキル名 | 概要 | 主な利用シーン・同梱資産 |
| :--- | :--- | :--- |
| **[`run-project-loop`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/run-project-loop/SKILL.md)** | **【Project Loop】** 確定済み原典完了後からプロジェクト完了まで、ロードマップ策定・Epic/Issue 起票・`run-epic-loop` 実行・自動マージ（`full_auto` 時）・中間校合・最終全量校合レポートまでを原則フルオートで推進 | 要件定義（確定済み原典）完了後のシステム全体構築・全要件消化 |
| **[`run-epic-loop`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/run-epic-loop/SKILL.md)** | **【Outer Loop】** Epic 配下の複数子 Issue を依存関係・並列グループ（最大 3 並列）に従って順次・並列に完遂させ、Epic 統合ブランチへ直列マージ・統合 PR 作成まで統括 | 複数子 Issue を束ねる Epic 単位の自律開発 |
| **[`run-dev-loop`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/run-dev-loop/SKILL.md)** | **【Inner Loop】** 単一 Issue 着手から専用 worktree 実装・`verify_loop.py --full`・修正反復・分割コミット・PR 作成・独立 `review-pr`・指摘対応・再レビュー収束・振り返りまでを一気通貫反復 | 単一 Issue の標準自律開発 |
| **[`generate-detailed-issue`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/generate-detailed-issue/SKILL.md)** | コードベース・原典・異本・既存 Issue の事前調査、5 セクション必須構成、ラベル選定、Epic の GitHub Sub-issues 紐づけ、UTF-8 文字化け防止手順に従い Issue を作成・更新 | 機能追加・バグ報告・Epic および子 Issue 群の起票 |
| **[`create-pr-from-issue`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/create-pr-from-issue/SKILL.md)** | Issue 読込・実装・`verify_loop.py --full` 検証・適切な粒度での分割コミット・セルフレビュー・命名規約に従った PR 作成を一貫実行 | Issue からの PR 作成 |
| **[`review-pr`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/review-pr/SKILL.md)** | 独立コンテキストによる GitHub PR コードレビューおよび PR 作成前セルフレビューを実施し、重要度基準に沿ってインライン／総括レビューコメントを投稿 | 実装とは独立したエージェントによる公式 PR レビュー・再レビュー収束確認 |
| **[`address-pr-review`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/address-pr-review/SKILL.md)** | PR レビュー指摘コメントを取得し、妥当性判定・修正・`verify_loop.py --full` 再検証・分割追加コミット＆通常 Push・各コメント個別返信を一貫実行 | PR レビュー指摘対応サイクル |
| **[`close-completed-issues`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/close-completed-issues/SKILL.md)** | オープン中 Issue を全件棚卸しし、対応済み通常 Issue を安全クローズ・オープン中 Epic の進捗本文を最新化 | マイルストーン区切り・Epic 完了後の Issue 整理。[`audit_open_issues.py`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/close-completed-issues/scripts/audit_open_issues.py) 同梱 |
| **[`cleanup-branches`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/cleanup-branches/SKILL.md)** | `project.default_branch`・worktree・GitHub PR 状態と照合し、マージ済み不要ローカル／リモートブランチを安全削除＆ベースブランチ最新化 | PR マージ後・定期メンテナンス時のブランチ整理。[`audit_branches.py`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/cleanup-branches/scripts/audit_branches.py) 同梱 |
| **[`audit-loop-infra`](https://github.com/taketonnbo/CLDD/blob/main/core/skills/audit-loop-infra/SKILL.md)** | `AGENTS.md`・`cldd.yml`・ルール・スキル・ツール・`spec_map.json` の定期棚卸しを実施し、陳腐化・重複・肥大化を監査してスリム化提案を出力 | ループ基盤の定期メンテナンス・節目棚卸し |

---

## 3. 汎用 Python ツール一覧（`core/tools/` → 導入先 `.cldd/tools/`・全 9 ツール）

すべてのツールは Python 3.9+ 標準ライブラリのみで動作し、`cldd.yml` の設定（言語・仕様書パス・ベースブランチ・ゲート等）を動的に読み込みます。

| ツール | 役割 |
| :--- | :--- |
| [`cldd_config.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/cldd_config.py) | `cldd.yml`（`schema_version: 1`）の読み込み・日英既定値解決・厳密バリデーション（PyYAML 優先＋標準ライブラリフォールバック YAML パーサ内蔵） |
| [`verify_loop.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/verify_loop.py) | 内蔵コアゲート（`canon-guard` / `spec-sync` / `commit-messages`）＋ `gates.custom` プラグインゲートの一括実行、プロセスツリータイムアウト終了、OS 互換ファイルロック、構造化 JSON 出力 |
| [`check_canon_guard.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/check_canon_guard.py) | 確定済み原典（`spec.canon_dir`）の無断改変ブロック（`--allow-canon-edit` 除く）、3 桁要件 ID 書式・重複・逆向きリンク・許可サブディレクトリ階層整合検証 |
| [`check_spec_sync.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/check_spec_sync.py) | 実コード変更に対する Primary 異本仕様書の更新確認、`spec_map.json` 実在性検証、相対 Markdown リンク切れ検証（`toc.yml` は存在時のみ任意チェック） |
| [`check_commit_messages.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/check_commit_messages.py) | `cldd.yml` の `commit_types` / `require_issue_number` / `max_subject_length` に基づく Semantic Commit Message 規約検証（日英 Subject 対応） |
| [`worktree_manager.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/worktree_manager.py) | 専用ワークツリー（`.agent_worktrees/`）の作成・一覧・削除・整理、最大並列数制御、親リポジトリ競合ガード（`.git/MERGE_HEAD` 等）、ブランチ命名検証 |
| [`sync_branch.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/sync_branch.py) | ベースブランチの非破壊マージ同期（`git merge --no-edit origin/<base>`）、コンフリクト検知時の exit `2` ＋構造化 JSON 出力、`--abort` ロールバック |
| [`epic_tracker.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/epic_tracker.py) | Epic 本文および GitHub PR / ワークツリー状態から子 Issue の依存関係・並列スロット・統合ブランチ／統合 PR 状態・次アクションを追跡・永続化 |
| [`project_tracker.py`](https://github.com/taketonnbo/CLDD/blob/main/core/tools/project_tracker.py) | 確定済み原典から全 3 桁要件 ID を抽出し、GitHub Issue/PR・校合結果（`Matched`/`Missing`/`Diverged`/`Extra`）と突合して進捗永続化・完了判定・次アクション提案を実施 |
