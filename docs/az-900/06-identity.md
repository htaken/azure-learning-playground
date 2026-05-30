# 06 ID とアクセス (Identity, Access, Authentication)

> 注: **Azure Active Directory (Azure AD)** は **Microsoft Entra ID** に名称変更されています。教材により旧名が残るため、MCP で最新名称を確認してください。

## この章で学ぶこと
- **Microsoft Entra ID**（旧 Azure AD）: クラウドの ID 管理基盤。
- **認証 (Authentication) と承認 (Authorization)** の違い。
- **多要素認証 (MFA)** と **条件付きアクセス (Conditional Access)**。
- **シングルサインオン (SSO)**。
- **ロールベースアクセス制御 (RBAC)** による権限付与。
- **Microsoft Entra ID の保護機能**（パスワードレス、Entra ID Protection など概要）。

## AZ-900で問われるポイント
- **認証 = 本人確認 / 承認 = 権限付与** の区別（AuthN vs AuthZ）。
- **MFA** の意味（知識・所持・生体など複数要素）と、なぜ強固か。
- **SSO** の利点（1 度のサインインで複数サービス利用、ID 管理の一元化）。
- **RBAC**: 「誰に・何を・どの範囲で」許可するか（スコープ: 管理グループ/サブスクリプション/リソースグループ/リソース）。
- **条件付きアクセス**: 状況（場所・デバイス・リスク）に応じてアクセス制御。

## Microsoft Learnで確認すべき内容
- Microsoft Entra ID の概要と、Azure AD からの名称変更。
- 認証 vs 承認、MFA、SSO、条件付きアクセスの公式定義。
- RBAC の仕組みとスコープ、組み込みロール（Owner / Contributor / Reader など）。

## 自分のAzure利用経験との対応
- Azure Portal や `az login` でサインインした経験が **Entra ID による認証**。
- 研究室で「自分は VM を作れるが課金設定は触れない」のような権限差があったなら、それが **RBAC**。
- 開発経験との対応: アプリの「ログイン（認証）」と「管理者だけ削除可能（承認）」の分離と同じ。

## 重要用語
- **Microsoft Entra ID**（旧 Azure AD）: クラウド ID/アクセス管理。
- **認証 (Authentication)**: 本人であることの確認。
- **承認 (Authorization)**: 何を許可するかの決定。
- **多要素認証 (MFA)**: 複数の要素で本人確認。
- **シングルサインオン (SSO)**: 1 度の認証で複数サービス利用。
- **条件付きアクセス (Conditional Access)**: 状況に応じたアクセス制御。
- **RBAC (Role-Based Access Control)**: ロールによる権限管理。スコープを指定して割り当てる。

## ハンズオン課題
- **無料/低リスク**の確認中心。`az role assignment list --assignee <自分> -o table` で自分に割り当てられたロールを確認する。
- 自分のサインインに **MFA が有効か**を確認する（組織アカウントの場合は管理者設定に注意し、勝手に変更しない）。

## 小テスト
1. 「本人であることの確認」と「何を許可するか」を、それぞれ何と呼ぶか。
2. 「誰に・何を・どの範囲で」許可するかを管理する仕組みは何か。
3. Azure AD の現在の名称は何か。

<details><summary>解答</summary>

1. 認証 (Authentication) / 承認 (Authorization)。
2. RBAC（ロールベースアクセス制御）。
3. Microsoft Entra ID。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
