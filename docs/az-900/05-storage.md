# 05 ストレージ (Storage)

## この章で学ぶこと
- **ストレージアカウント**と、その中の主要サービス: **Blob / File / Queue / Table / Disk**。
- **Blob Storage** の構造（コンテナ / BLOB）とアクセス層（Hot / Cool / Cold / Archive）。
- **冗長性オプション**: LRS / ZRS / GRS / GZRS（とその読み取りアクセス版 RA-GRS など）。
- データ移行の概観（AzCopy、Azure Storage Explorer、Import/Export、Data Box）。

## AZ-900で問われるポイント
- 各サービスの用途: **Blob=非構造化データ/オブジェクト**、**File=SMB/NFS 共有**、**Queue=メッセージ**、**Table=NoSQL キー値**、**Disk=VM のディスク**。
- **アクセス層**: アクセス頻度が高い順に Hot > Cool > Cold > Archive。低頻度ほど保存料金は安く、取り出し料金/レイテンシは上がる。Archive は即時アクセス不可（リハイドレートが必要）。
- **冗長性**:
  - **LRS**: 単一データセンター内で 3 重（最も安いが施設障害に弱い）。
  - **ZRS**: 同一リージョンの複数可用性ゾーンに分散。
  - **GRS**: プライマリ + 別リージョンへ複製（地理冗長）。
  - **GZRS**: ZRS + 地理冗長の組み合わせ（最も堅牢）。
  - **RA- 系**: セカンダリからの**読み取り**が可能。

## Microsoft Learnで確認すべき内容
- ストレージアカウントと各サービス（Blob/File/Queue/Table/Disk）の公式概要。
- 冗長性オプション（LRS/ZRS/GRS/GZRS）の違いと選び方。
- Blob のアクセス層と料金トレードオフ。

## 自分のAzure利用経験との対応
- 研究データを **Blob Storage** に置いた経験そのものがこの章。コンテナ＝フォルダ的、BLOB＝ファイル的な対応で理解。
- 「あまりアクセスしない過去データ」を **Cool/Archive** に移すとコスト削減できる、という実務感覚。
- Azure ML のデータストアが Blob を参照していた点（ML とストレージの接続）。
- 開発経験との対応: S3 / Vercel Blob のようなオブジェクトストレージと同じ発想で整理できる。

## 重要用語
- **ストレージアカウント (Storage Account)**: 各ストレージサービスを束ねる入れ物・名前空間。
- **Blob**: Binary Large Object。非構造化データ。**コンテナ**に格納。
- **アクセス層 (Access Tier)**: Hot / Cool / Cold / Archive。
- **LRS / ZRS / GRS / GZRS**: 冗長性オプション（局所〜地理冗長）。
- **AzCopy / Storage Explorer**: データ転送・閲覧ツール。

## ハンズオン課題
- `docs/hands-on/storage-basics.md` に沿って、ストレージアカウントを作成し、Blob コンテナにファイルを 1 つアップロード/ダウンロードする。
- `az storage account show` で**冗長性 (sku) とアクセス層**を確認し、**削除手順まで**実施。

## 小テスト
1. 非構造化データ（画像・ログ等）を格納するのに適したサービスは何か。
2. 別リージョンにも複製して地理的災害に備える冗長性オプションはどれか（最も基本的なもの）。
3. 即時アクセスできず、取り出しにリハイドレートが必要なアクセス層はどれか。

<details><summary>解答</summary>

1. Blob Storage。
2. GRS（地理冗長ストレージ）。さらに堅牢なのは GZRS。
3. Archive 層。
</details>

## 復習メモ
- （ここに学習中の気づき・間違いを追記）
