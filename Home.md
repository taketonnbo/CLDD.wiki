# CLDD (Collation-Driven Development / 校合駆動開発) Wiki

**CLDD（Collation-Driven Development / 校合駆動開発）** は、AI エージェントとの協働開発において **人間の認知負荷を最小化しつつ、仕様品質と自律開発ループの再現性を担保する** ための、技術スタック非依存・OS 非依存の開発基盤フレームワークです。

> **核心原則**: 「仕様書とソースコードを直接比較する」のではなく、人間が確定する **原典（Canon / To-Be / Read-Only）** と AI エージェントが実コードと自動同期する **異本（Variant / As-Is）** を **校合（Collation）** することで、機能開発・不具合検知・逆輸入（Vibe-to-Canon）を駆動します。

---

## この Wiki の目次

| ページ | 内容 |
| :--- | :--- |
| **[CLDD の概要・思想](CLDD-Overview)** | 原典・異本・原典ドラフトの 3 層構造、3 桁要件 ID、4 分類校合、3 階層自律ループ、日英バイリンガル構成の解説 |
| **[クイックガイド（導入・運用）](Quick-Guide)** | 前提環境、`init_project.py` による新規導入・`--update` 同期、`cldd.yml` カスタムゲート設定、日常の開発フロー・CLI チートシート |
| **[ルール・スキル・ツール一覧](Rules-and-Skills)** | 共通ルール（全 6 ファイル）、共通スキル（全 16 スキル）、汎用 Python ツール群（全 9 ツール）の完全リファレンス |

---

## CLDD の主な特徴

1. **原典（Canon）の厳格な Read-Only 機械保護**
   - 確定済み原典は人間のみが承認・確定し、AI エージェントによる直接編集は `check_canon_guard.py` により機械ブロックします。
   - 改定・新規要件の提案は一時領域（`spec.canon_draft_dir`）へ RFC ドラフトとして出力します。
2. **技術スタック・OS 非依存（Python 3.9+ 標準ライブラリ完結）**
   - Node.js / TypeScript / Python / Go / .NET / Rust など任意の言語・フレームワークで利用可能。
   - 外部パッケージ未導入の Python 環境（Windows / Linux / macOS）で動作し、プロジェクト固有のビルド・テスト・Lint は `cldd.yml` の `gates.custom` へプラグイン登録します。
3. **日英バイリンガル仕様書構成（`cldd.yml` 駆動）**
   - 導入時に `--lang ja`（`設計/原典/` 系）または `--lang en`（`docs/specs/canon/` 系）を選択可能。
4. **Core とプロジェクト固有領域の安全な分離更新**
   - `.cldd/manifest.json`（SHA-256 ハッシュ管理）により、`init_project.py --update` で Core 管理領域（`.cldd/tools/`, `.agents/rules/cldd_*.md`, `.agents/skills/`）のみを最新化し、`cldd.yml`・`AGENTS.md`・`project_rules.md`・仕様書群は一切上書きしません。
5. **3 階層自律開発ループ（Project → Epic → Dev）**
   - 単一 Issue 向けの `run-dev-loop`、複数子 Issue を並列・依存制御する `run-epic-loop`、確定済み原典からプロジェクト完了までを一気通貫で構築する `run-project-loop` を提供します。

---

## リポジトリ全体構成

```text
CLDD/
├── init_project.py             # 対象リポジトリへの新規導入・Core 同期 CLI
├── docs/
│   └── cldd_yml_spec.md        # cldd.yml 設定スキーマ仕様書（全キー・技術別記述例）
├── core/
│   ├── rules/                  # CLDD 共通運用ルール（全 6 ファイル → .agents/rules/）
│   ├── skills/                 # CLDD・開発ループ共通スキル（全 16 スキル → .agents/skills/）
│   ├── tools/                  # 汎用設定ローダー・Verifier・ループ運用ツール（全 9 ツール → .cldd/tools/）
│   └── templates/              # プロジェクト初期化テンプレート（common / ja / en）
└── tests/                      # クロスプラットフォーム単体テスト・移植性検証（CI 実行）
```

---

## 関連ドキュメント・ライセンス

- [README.md](https://github.com/taketonnbo/CLDD/blob/main/README.md)
- [`cldd.yml` 設定仕様書](https://github.com/taketonnbo/CLDD/blob/main/docs/cldd_yml_spec.md)
- [LICENSE（MIT License）](https://github.com/taketonnbo/CLDD/blob/main/LICENSE)
