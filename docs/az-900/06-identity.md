# 06 ID とアクセス (Identity, Access, Authentication)

> 🎓 AZ-900 スキル領域「**Azure のアーキテクチャとサービス (35–40%)**」の「**Identity, access, and security**」のうち**ID・アクセス**部分に対応（セキュリティ概念は 07 章）。
> ✅ Microsoft Learn の公式トレーニング（Describe Azure identity, access, and security）で裏取り済み。出典は末尾「参照（Microsoft Learn）」。
> 注: **Azure Active Directory (Azure AD)** は **Microsoft Entra ID** に名称変更されています。

## この章で学ぶこと
公式の出題サブ項目（ID・アクセス部分）は次のとおりです。

1. ディレクトリサービス（**Microsoft Entra ID** / **Microsoft Entra Domain Services**）
2. 認証方式（**SSO / MFA / パスワードレス**）
3. **外部 ID** とゲストアクセス
4. **条件付きアクセス (Conditional Access)**
5. **Azure ロールベースアクセス制御 (RBAC)**

---

## AZ-900で問われるポイント

### A. 認証 (Authentication) と承認 (Authorization) ★頻出
- **認証 (AuthN)**: 資格情報で**本人であることを確認**する。
- **承認 (AuthZ)**: 認証済みの相手に**何を許可するか**を決める（Azure では主に **RBAC**）。
- 覚え方: 「**認証＝あなたは誰か / 承認＝何をしてよいか**」。

### B. Microsoft Entra ID（ディレクトリサービス）
- Microsoft の**クラウドベースの ID・アクセス管理**サービス。Microsoft のクラウドアプリや自作アプリへのサインインに使う。
- オンプレ AD に似るが、**ID アカウントは利用者が管理し、可用性は Microsoft が担保**。提供機能:
  - **認証**: セルフサービスパスワードリセット (SSPR)、MFA、禁止パスワードリスト、スマートロックアウト。
  - **SSO（シングルサインオン）**、**アプリケーション管理**（App Proxy、SaaS 連携、My Apps）、**デバイス管理**（Intune、デバイスベースの条件付きアクセス）。
- 利用者: IT 管理者 / アプリ開発者 / 一般ユーザー / Microsoft 365・Azure 等の利用者。

### C. オンプレ連携・Domain Services
- **Microsoft Entra Connect**: オンプレ AD と Entra ID の**ID を同期**。SSO・MFA・SSPR を一貫して提供（ハイブリッド ID）。
- **Microsoft Entra Domain Services**: **ドメインコントローラーを自分で構築/運用せず**、ドメイン参加・グループポリシー・LDAP・Kerberos/NTLM などのマネージドドメイン機能を提供。レガシーアプリのリフト&シフト向け。Entra ID → Domain Services への**一方向同期**。

### D. 認証方式（SSO / MFA / パスワードレス）★頻出
- **SSO**: 一度サインインすれば複数の信頼アプリを利用可。パスワード乱立を防ぐ。⚠️ **最初の認証の強度が全体の強度を決める**。
- **MFA（多要素認証）**: サインインに追加要素を要求。3 カテゴリ:
  - **知っているもの (something you know)**: パスワード等。
  - **持っているもの (something you have)**: スマホに届くコード等。
  - **自分自身 (something you are)**: 指紋・顔などの生体情報。
  - パスワードが漏れても第二要素がないと突破されない。
- **パスワードレス**: パスワードを廃し、信頼デバイス＋生体/PIN で認証。**セキュリティも利便性も高い**。Entra ID の 3 方式:
  - **Windows Hello for Business**（専用 PC・PKI/SSO 連携）
  - **Microsoft Authenticator アプリ**（番号照合＋生体/PIN）
  - **FIDO2 セキュリティキー**（WebAuthn ベースのハードウェアキー・フィッシング耐性）

### E. 外部 ID（External Identities）
- **Microsoft Entra External ID** で外部ユーザーを管理:
  - **B2B コラボレーション/ダイレクト接続**: パートナー/ゲストが**自組織の資格情報**で自社リソースにアクセス。ゲストは UserType=Guest。
  - **B2C（顧客向け）**: 顧客が独自/ソーシャル ID（Google・Facebook 等）でアプリにサインイン。
- 外部ユーザーにも条件付きアクセス・MFA を適用できる。

### F. 条件付きアクセス (Conditional Access)
- **if-then のポリシー**: 「もしユーザーがアプリにアクセスするなら、ある条件を満たす」。
- **第一要素認証の後に評価**される。シグナル（ユーザー・デバイス・場所・リスク）に基づいて、MFA を要求したり、アクセスをブロックしたりする。
- 例: サインインリスクが高い → MFA を要求 / 最も厳しくはアクセスをブロック。

### G. Azure RBAC（ロールベースアクセス制御）★頻出
- **最小権限の原則**に沿い、「誰に・何を・どの範囲で」を**ロール**で管理。
- **組み込みロール**（Owner / Contributor / Reader 等）＋**カスタムロール**。個人やグループをロールに割り当てると権限を取得。
- **スコープ**: 管理グループ / サブスクリプション / リソースグループ / リソース。**上位に付与した権限は下位に継承**される。
- **Azure Resource Manager (ARM) を通る操作に適用**（Portal / Cloud Shell / PowerShell / CLI）。⚠️ **アプリやデータレベルの制御ではない**（アプリ側で別途実装）。
- **許可 (allow) モデル**: 複数の割り当ての権限は合算される。
- （補足）RBAC＝Azure リソースへの権限、Conditional Access＝アクセス時の条件、は役割が異なる。

---

## Microsoft Learnで確認すべき内容
- Entra ID の機能（認証/SSO/アプリ管理/デバイス管理）と Azure AD からの名称変更。
- 認証 vs 承認、MFA の 3 要素、パスワードレスの 3 方式。
- Entra Connect（同期）と Entra Domain Services（マネージドドメイン・一方向同期）。
- RBAC のスコープと継承、ARM で適用される点・「アプリ/データには効かない」点。
- 条件付きアクセスが「第一要素認証の後」に評価される点。

> 名称・仕様は改訂されうる。`prompts/mcp-research.md` で最新確認すること。

---

## 自分のAzure利用経験との対応
- Azure Portal や `az login` でサインインした経験 = **Entra ID による認証**。
- 「自分は VM を作れるが課金設定は触れない」のような権限差 = **RBAC**（スコープとロール）。
- 研究室アカウントが大学の ID でログインできるなら、裏に **Entra Connect / フェデレーション**がある可能性。
- 開発経験との対応: アプリの「ログイン（認証）」と「管理者だけ削除可能（承認）」の分離と同じ。GitHub の Org/Team 権限 ≒ RBAC のグループ割り当て。

---

## 重要用語
- **Microsoft Entra ID**（旧 Azure AD）: クラウドの ID/アクセス管理。
- **認証 (AuthN) / 承認 (AuthZ)**: 本人確認 / 権限付与。
- **SSO**: 一度の認証で複数アプリ利用。
- **MFA**: 知っている/持っている/自分自身 のうち複数要素。
- **パスワードレス**: Windows Hello for Business / Authenticator / FIDO2。
- **Microsoft Entra Connect**: オンプレ AD と Entra ID の同期。
- **Microsoft Entra Domain Services**: マネージドドメイン（DC 不要・一方向同期）。
- **External ID（B2B/B2C）**: 外部パートナー/顧客の ID 管理。
- **条件付きアクセス**: if-then のアクセス制御（第一要素認証の後に評価）。
- **RBAC / スコープ / 組み込みロール**: ロール権限管理 / 適用範囲 / Owner・Contributor・Reader。

---

## ハンズオン課題
- **無料/低リスク**中心。`az role assignment list --assignee <自分> -o table` で自分のロール割り当てを確認する。
- `az role definition list --name Reader` などで組み込みロールの権限を眺める。
- 自分のサインインで **MFA が有効か**確認（組織アカウントは管理者設定に注意し、勝手に変更しない）。

---

## 小テスト
1. 「本人確認」と「何を許可するか」をそれぞれ何と呼ぶか。
2. MFA の 3 つの要素カテゴリを挙げよ。
3. Entra ID がサポートするパスワードレス認証を 1 つ挙げよ。
4. RBAC はどのレイヤー（ARM / アプリ / データ）に適用されるか。
5. 条件付きアクセスのポリシーは第一要素認証の前・後どちらで評価されるか。

<details><summary>解答</summary>

1. 認証 (Authentication) / 承認 (Authorization)。
2. 知っているもの / 持っているもの / 自分自身（生体）。
3. Windows Hello for Business / Microsoft Authenticator / FIDO2 セキュリティキー のいずれか。
4. ARM を通る操作に適用（アプリ/データレベルには効かない）。
5. 後（第一要素認証の完了後に評価される）。
</details>

---

## 復習メモ
- （ここに学習中の気づき・間違いを追記）

---

## 参照（Microsoft Learn）
- [Describe Azure directory services（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/2-directory-services) — Entra ID の機能、Entra Connect、Entra Domain Services。
- [Describe Azure authentication methods（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/3-authentication-methods) — SSO / MFA（3要素）/ パスワードレス（3方式）。
- [Describe Azure role-based access control（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/6-role-based-access-control) — スコープ・継承・ARM 適用・allow モデル。
- [Describe Azure external identities（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/4-external-identities) — B2B / B2C / ゲストアクセス。
- [Describe Azure conditional access（training unit）](https://learn.microsoft.com/training/modules/describe-azure-identity-access-security/5-conditional-access) — if-then ポリシー・第一要素認証後の評価。
