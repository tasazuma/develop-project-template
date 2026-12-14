# 計画JSON v1

正本は実装計画Issue本文のJSON。保存時は対象リビジョンと原文のSHA-256を記録し、旧版を追跡可能にする。機械検証は保存する原文に対して実行する。

スキーマ: plan.schema.json (JSON Schema 2020-12)。検証器: ../scripts/validate-plan.py。

Python 3 と jsonschema 4.x が必要。既存の承認済み環境を使用し、未承認の依存導入は人間に確認する。実行例（リポジトリルート）:

    python3 .agents/skills/implementation-planning/scripts/validate-plan.py PLAN.json

終了コード0は成功、1は不適合、2は実行不能。出力のrevision・sha256・結果を報告する。機械検証は設計の妥当性や外部参照の有効性、人間承認を保証しない。

タスク展開はtasksの各要素を起点に、designIds、acceptanceIds、testGroupIdsで該当要素を抽出する。共通の要求参照・計画リビジョン・ベースラインを付与し、依存先はIDで関連付ける。AIによる再解釈を行わない。実際のIssue生成・Markdown変換は呼び出し元の実装対象とする。

空配列は該当なしの場合に使用し、scopeのnotApplicableReasonや観点別根拠で理由を示す。未確認事項はopenItemsに記録する。approvalRequestsは承認済みとみなさない。再計画時はreplanに旧版と影響評価を記録する。観点IDの網羅、意味上の整合性、実行可能性は計画担当と計画レビューで確認する。
