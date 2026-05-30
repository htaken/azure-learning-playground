# 09 ガバナンスとコンプライアンス (Governance & Compliance)

## この章で学ぶこと
- **Azure Policy**: リソースをルールに準拠させる（準拠チェック・強制）。
- **リソースロック (Resource Locks)**: 誤削除・誤変更を防ぐ（CanNotDelete / ReadOnly）。
- **タグ (Tags)**: 整理・按分・ポリシー適用の基盤（→ 08 章）。
- **管理グループ (Management Groups)**: 複数サブスクリプションへの一括統制（→ 02 章）。
- **Microsoft Purview**: データガバナンス（データの分類・カタログ・追跡）。
- **Service Trust Portal / コンプライアンス**: 監査・認証情報の参照。

## AZ-900で問われるポイント
- **Azure Policy vs RBAC** の違い: **Policy = リソースの「状態/構成」を統制**（例: 許可リージョン制限、必須タグ）、**RBAC = 「人の操作権限」を統制**（→ 06 章）。両者は補完関係。
- **リソースロック**: `CanNotDelete`（削除禁止）と `ReadOnly`（変更禁止）。RBAC とは独立に効く。
- **管理グループ**: ポリシーや RBAC をサブスクリプション横断で一括適用。
- **タグ**: ガバナンス（必須タグの強制）とコスト按分の両方で活躍。
- **Microsoft Purview**: データのガバナンス（分類・系譜）。

## Microsoft Learnで確認すべき内容
- Azure Policy の概要（イニシアチブ、準拠/非準拠、効果 effect）。
- リソースロックの種類と挙動。
- 管理グループによる階層的ガバナンス。
- Microsoft Purview の概要。

## 自分のAzure利用経験との対応
- 「許可されたリージョンだけ使わせたい」「全リソースに owner タグを必須にしたい」というニーズが **Azure Policy**。
- 研究の重要リソースを誤って消さないために **リソースロック（CanNotDelete）** が有効。
- 開発経験との対応: GitHub のブランチ保護ルール ≒ Policy/ロックの「ルールで守る」発想。

## 重要用語
- **Azure Policy**: リソース構成をルールに準拠させる仕組み。
- **イニシアチブ (Initiative)**: 複数ポリシーの束。
- **リソースロック (Resource Lock)**: `CanNotDelete` / `ReadOnly`。
- **タグ (Tags)**: リソースのメタデータ。
- **管理グループ (Management Group)**: サブスクリプション横断の統制単位。
- **Microsoft Purview**: データガバナンスサービス。

## ハンズオン課題
- **低リスク**。学習用リソースグループに **`CanNotDelete` ロック**を付けて削除を試し、ブロックされることを確認 → ロック解除 → 削除、まで実施。
  - `az lock create` / `az lock list` / `az lock delete`。
- 既存リソースに**タグを 1 つ付与**し、`az tag list` 等で確認する。

## 小テスト
1. 「許可されたリージョン以外でのリソース作成を禁止する」のに使うのは Policy / RBAC のどちらか。
2. 削除を防ぎたいリソースに付けるロックの種類は何か。
3. 複数サブスクリプションにまたがってポリシーを一括適用する単位は何か。

<details><summary>解答</summary>

1. Azure Policy（RBAC は人の操作権限の管理）。
2. `CanNotDelete` ロック。
3. 管理グループ (Management Group)。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
