# 04 — AWS での構築（Cloud Native Qumulo on AWS）

## 概要

CNQ on AWS は「自分の AWS VPC 内にデプロイするセルフマネージド型」のファイルストレージ。
EC2 インスタンス（コンピュート）と Amazon S3（永続ストレージ）を組み合わせる。

```
お客様の VPC
┌────────────────────────────────────────────┐
│                                            │
│  [EC2 インスタンス群（Qumulo ノード）]       │
│         ↑ NFS / SMB / S3 / REST           │
│  [クライアント EC2 / オンプレ（VPN/DX 経由）]│
│                                            │
│  [Amazon S3（永続データ層）]                │
│         ↑ Qumulo が自動管理               │
│                                            │
└────────────────────────────────────────────┘
         ↓ メトリクス送信（NAT GW 経由）
    [Qumulo クラウド監視]
```

---

## 構成要素

| コンポーネント | 役割 |
|-------------|------|
| **EC2 インスタンス（Qumulo ノード）** | ファイルシステムのコンピュート担当。スループットに応じて増減 |
| **Amazon S3** | データの永続層。容量は自動的にスケール |
| **VPC / サブネット** | ネットワーク分離。プライベートサブネット推奨 |
| **NAT ゲートウェイ** | Qumulo へのメトリクス送信に必要（アウトバウンド通信） |
| **IAM ロール** | EC2 が S3 にアクセスするための権限 |

---

## デプロイ方法

### 方法 1：Terraform（推奨）

公式が提供する Terraform テンプレートを使う方法。最も一般的。

```
大まかな流れ：

1. Qumulo Nexus からデプロイパッケージをダウンロード
   └── aws-terraform-cnq-<x.y>.zip

2. AWS CLI で認証
   aws configure

3. 永続ストレージ（S3 バケット）をデプロイ
   terraform -chdir=persistent-storage apply

4. クラスタ（EC2 + ネットワーク）をデプロイ
   terraform -chdir=cluster apply

5. デプロイ後の確認
   - Web UI にアクセス（http://<クラスタIP>）
   - 管理者パスワードを設定

所要時間：3 ノードで約 6 分
```

### 方法 2：AWS CloudFormation

- CloudFormation テンプレートを使ったデプロイ
- 最大 24 ノードまで
- AWS コンソールから GUI 操作でデプロイ可能

### 方法 3：AWS Marketplace（Pay-as-you-go）

- AWS Marketplace で「Cloud Native Qumulo」を検索
- 数クリックで即時デプロイ
- 2025 年 4 月〜 Pay-as-you-go モデルが追加
- 小規模評価・PoC に最適

---

## スケーリングの考え方

```
スループットを増やしたい
  → EC2 ノードを追加（数分で反映、無停止）

容量を増やしたい
  → S3 は自動スケール。追加操作不要

コストを最適化したい
  → S3 Intelligent Tiering を活用
  → アクセス頻度に応じてストレージクラスを自動切り替え
```

---

## ネットワーク接続パターン

| 接続元 | 接続方法 | 備考 |
|--------|---------|------|
| 同一 VPC 内の EC2 | プライベート IP で直接接続 | 最もシンプル |
| 別 VPC の EC2 | VPC ピアリング / Transit Gateway | クロスアカウントも可 |
| オンプレミス | AWS Direct Connect または Site-to-Site VPN | 低遅延ならDX |
| リモートワーカー | Client VPN | OpenVPN ベース |

---

## 前提条件・注意点

- **NAT ゲートウェイまたはファイアウォール** によるアウトバウンドインターネット接続が必要
  （Qumulo へのメトリクス送信のため）
- EC2 インスタンスタイプはワークロードに応じて選択
- **データ圧縮はデフォルト有効**（S3 への書き込みコスト削減）
- バックアップは **Qumulo スナップショット** または **AWS Backup** で対応可

---

## AWS 上での Qumulo の強み

| 比較軸 | Qumulo (CNQ) | FSx for Windows | FSx for NetApp ONTAP | Amazon EFS |
|--------|-------------|-----------------|----------------------|------------|
| **スループット** | **最大 40 GB/s** | 数 GB/s 程度 | 最大 2 GB/s (read) | 自動スケール（低〜中） |
| **スケール方式** | EC2 追加でスケールアウト | マネージド（上限あり） | スケールアップ | 自動 |
| **マルチプロトコル** | NFS / SMB / S3 同時 | SMB のみ | NFS / SMB / iSCSI | NFS のみ |
| **管理コスト** | セルフマネージド | フルマネージド | フルマネージド | フルマネージド |
| **向き先** | HPC・AI・大規模 | Windows 環境 | NetApp 移行案件 | 開発・テスト |

> 詳細比較は [08-vs-other-storage](../08-vs-other-storage/) を参照

---

## 参考リンク

- [CNQ on AWS 公式ドキュメント](https://docs.qumulo.com/cloud-native-aws-administrator-guide/)
- [Terraform デプロイ手順](https://docs.qumulo.com/cloud-native-aws-administrator-guide/getting-started/terraform.html)
- [AWS Marketplace（Pay-as-you-go）](https://aws.amazon.com/marketplace/pp/prodview-j6rjkzxkzyjo6)
- [APN ブログ：CNQ と Amazon S3 の仕組み](https://aws.amazon.com/blogs/apn/building-a-cloud-native-file-system-with-cloud-native-qumulo-and-amazon-s3/)
