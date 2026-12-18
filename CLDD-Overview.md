# CLDD の概要・思想

[← Home に戻る](Home)

---

## 1. なぜ CLDD（校合駆動開発）なのか？

AI エージェントを用いたソフトウェア開発では、次の 2 つの課題が頻繁に発生します。

1. **仕様書の陳腐化（ドリフト）**: コード変更のたびに人間が設計書を手動メンテするのは現実的でなく、設計書と実装が乖離する。
2. **人間のレビュー負荷の増大**: AI が大量に生成した詳細設計やコードの細部まで人間が毎回精読すると、ボトルネックになる。

**CLDD（Collation-Driven Development / 校合駆動開発）** は、ドキュメントを「人間が責任を持つべき本質（To-Be）」と「AI が実コードから同期維持する現在姿（As-Is）」に明確分離し、両者を独立コンテキストで **校合（Collation）** することでこの課題を解決します。

---

## 2. 3 層構造と権限分離

CLDD の仕様書ディレクトリは、以下の 3 層で構成されます。

| 層 | 役割 | 編集権限 | 日本語構成（`ja` 既定） | 英語構成（`en` 既定） |
| :--- | :--- | :--- | :--- | :--- |
| **原典（Canon）** | 本来あるべき要件・不変条件（To-Be） | **人間のみ**（AI は Read-Only） | `設計/原典/` | `docs/specs/canon/` |
| **原典ドラフト** | 原典の新規提案・改定 RFC の一時領域 | AI が生成 → 人間が査読・昇格 | `設計/原典_draft/` | `docs/specs/canon_draft/` |
| **異本（Variant）** | 実コードの現在仕様（As-Is：基本設計・詳細設計） | AI が実コードと自動同期 | `設計/基本設計/`・`設計/詳細設計/` | `docs/specs/basic_design/`・`docs/specs/detailed_design/` |

### 一方向依存の原則
- 参照リンクの方向は常に **「異本 → 原典」の一方向** とします。
- 原典から異本への逆向きリンクは禁止され、`check_canon_guard.py --validate` で機械的に検証されます。

---

## 3. 3 桁統一要件 ID 規約

原典内のすべての要件・不変条件には、永続的かつ一意な 3 桁 ID を付与します（欠番の再利用は禁止）。

- **通常要件**: `CN-<AREA>-NNN`（例: `CN-AUTH-001`, `CN-API-012`）
- **不変条件（Invariant）**: `CN-<AREA>-INV-NNN`（例: `CN-DOM-INV-001`）
- **既定正規表現**（`cldd.yml` の `spec.requirement_id_pattern` で変更可能）:
  `^CN-[A-Z0-9]{2,6}-(?:INV-)?[0-9]{3}$`

異本（機能仕様書等）は対応する原典の 3 桁要件 ID へアンカーリンクすることで、要件と実装・テストのトレーサビリティを保ちます。

---

## 4. 4 分類校合（Collation）と Vibe-to-Canon 逆輸入

`collate-specs` スキルでは、まず異本を実コードと同期（As-Is 化）したうえで、**実装時の思い込みを引き継がない独立コンテキスト** で原典と異本を要件 ID 単位で突合し、以下の 4 分類へ判定します。

| 判定 | 意味 | 典型的な次アクション |
| :--- | :--- | :--- |
| **`Matched`** | 原典要件と現行実装（異本）が一致 | 完了（`verified` として記録） |
| **`Missing`** | 原典にある要件が実装・異本に欠落 | 実装漏れ修復 Issue を起票して実装 |
| **`Diverged`** | 原典要件と現行実装（異本）が矛盾・逸脱 | バグ修正 Issue 起票、または仕様変更なら `distill-canon` で RFC 提案 |
| **`Extra`** | 原典にない振る舞いが現行実装（異本）に存在 | 不要実装の削除、または有用なら `distill-canon` で原典へ逆輸入（Vibe-to-Canon） |

---

## 5. 3 階層自律開発ループと安全ガードレール

CLDD は、単一タスクからプロジェクト全体構築までを 3 階層の自律ループで構造化します。

```mermaid
flowchart TD
    CANON["確定済み原典 (spec.canon_dir)<br/>check_canon_guard.py --validate"] --> PROJ["Project Loop: run-project-loop<br/>project_tracker.py で全3桁要件IDを追跡・ロードマップ策定"]
    PROJ --> PLAN["Epic ＆ サブ Issue 自動起票<br/>(generate-detailed-issue)"]
    PLAN --> EPIC["Outer Loop: run-epic-loop<br/>epic_tracker.py + worktree_manager.py で並列・依存制御"]
    EPIC --> DEV["Inner Loop: run-dev-loop<br/>専用 worktree 実装 → verify_loop.py --full → PR作成 → 独立 review-pr 収束"]
    DEV --> MERGE["Epic 統合ブランチへ直列マージ → ベースブランチ統合 PR<br/>(full_auto 時は CI 全合格後に自動マージ＆整理)"]
    MERGE --> COLL["中間校合: collate-specs (独立コンテキスト)<br/>project_tracker.py --record-collation"]
    COLL -->|Missing / Diverged / 未カバー要件あり| PLAN
    COLL -->|全要件 verified ＆ オープン必須 Issue 0件| DONE["プロジェクト完了: 最終全量検証 ＆ レポート出力"]
```

### 必須ガードレール（`cldd_loop_rules.md`）
1. **Verifier 保護**: テスト改ざん、警告の安易な抑制、`verify_loop.py` や `cldd.yml` ゲートの緩和を一切禁止。
2. **コンテキスト分離**: 実装エージェント自身による公式 PR レビューを禁止し、必ず独立したサブエージェント／別セッションで `review-pr` を実施。
3. **専用ワークツリー既定運用**: ベースブランチ直下での作業を禁止し、`.agent_worktrees/` 配下で分離実行（マルチセッション競合防止）。
4. **明確な安全停止・エスカレーション基準**:
   - 確定済み原典の改定・解釈確定判断が必要になった場合
   - 破壊的・不可逆・外部課金／認証情報・重大ライセンスリスクを伴う判断が必要な場合
   - 同一原因の連続失敗（既定 3 回）、実装反復上限（既定 10 回）、レビュー往復上限（既定 5 回）、Epic 内 `blocked` 2 件以上蓄積
   - Verifier 保護違反を検知した場合

---

**次のページ**: [クイックガイド（導入・運用） →](Quick-Guide)
