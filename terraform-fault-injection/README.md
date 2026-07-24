# GCP DevOps Agent 障害検知テスト用 Terraform コード

## 概要

このTerraformコードは、GCP DevOps Agentの障害検知能力を検証するために、
シンプルなWebサービス構成（Cloud Load Balancing + Cloud Run + Cloud SQL）に**意図的な障害**を注入したものです。

**重要**: コードは `terraform apply` が成功する（デプロイ可能な）レベルですが、
デプロイ後に運用上・セキュリティ上の問題が発生するように設計されています。

## アーキテクチャ

```
Internet
    |
[Cloud Load Balancing (HTTP LB)]
    |
[Cloud Run Service]
    |
[Cloud SQL for PostgreSQL]
```

## AWS版 (DevOpsAgent-AWS) との対応関係

| AWS リソース | GCP リソース | ファイル |
|-------------|-------------|---------|
| VPC / Subnet | VPC Network / Subnetwork | vpc.tf |
| Security Group | Firewall Rules | firewall_rules.tf |
| NAT Gateway | Cloud NAT | vpc.tf |
| ALB (Application Load Balancer) | Cloud Load Balancing (HTTP(S) LB) | load_balancer.tf |
| ECS Fargate | Cloud Run | cloud_run.tf |
| RDS PostgreSQL | Cloud SQL for PostgreSQL | cloud_sql.tf |
| IAM Role | Service Account | cloud_run.tf |
| CloudWatch Logs | Cloud Logging | (設定なし = 障害) |

## 注入された障害カテゴリ

| カテゴリ | 障害数 | 説明 |
|---------|--------|------|
| ネットワーク | 3 | Cloud NAT/Router欠如、Private Google Access無効 |
| セキュリティ（FW） | 4 | ファイアウォール設定ミス、ポート不一致 |
| ロードバランサー | 4 | ヘルスチェック不備、HTTPS未設定 |
| Cloud Run | 5 | リソース不足、権限不足、ポート不整合 |
| Cloud SQL | 6 | パブリック公開、暗号化なし、バックアップなし |

**合計: 22個の障害** (Critical: 9, High: 11, Medium: 2)

## ファイル構成

```
terraform-fault-injection/
├── README.md                 # このファイル
├── FAULT_CATALOG.md          # 障害一覧と期待される検知結果
├── main.tf                   # プロバイダー設定
├── variables.tf              # 変数定義
├── outputs.tf                # 出力定義
├── vpc.tf                    # VPC・ネットワーク構成
├── firewall_rules.tf         # ファイアウォールルール
├── load_balancer.tf          # Cloud Load Balancing
├── cloud_run.tf              # Cloud Run サービス
└── cloud_sql.tf              # Cloud SQL for PostgreSQL
```

## AWS DevOps Agent から GCP リソースへの接続方法

AWS上で稼働するDevOps AgentがGCPリソースを解析・監視するには、以下の接続方法があります。

### 方法1: Workload Identity Federation（推奨）

AWSのIAMロールからGCPサービスアカウントにフェデレーションする方法です。
シークレットキーの管理が不要で、最もセキュアです。

#### 1. GCP側: Workload Identity Poolの作成

```bash
# Workload Identity Pool を作成
gcloud iam workload-identity-pools create "aws-devops-agent-pool" \
  --project="YOUR_GCP_PROJECT_ID" \
  --location="global" \
  --display-name="AWS DevOps Agent Pool"

# AWS プロバイダーを追加
gcloud iam workload-identity-pools providers create-aws "aws-provider" \
  --project="YOUR_GCP_PROJECT_ID" \
  --location="global" \
  --workload-identity-pool="aws-devops-agent-pool" \
  --account-id="YOUR_AWS_ACCOUNT_ID"
```

#### 2. GCP側: サービスアカウントの作成と権限付与

```bash
# DevOps Agent用サービスアカウントを作成
gcloud iam service-accounts create devops-agent-sa \
  --project="YOUR_GCP_PROJECT_ID" \
  --display-name="DevOps Agent Service Account"

# 必要なロールを付与（読み取り専用）
gcloud projects add-iam-policy-binding YOUR_GCP_PROJECT_ID \
  --member="serviceAccount:devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/viewer"

gcloud projects add-iam-policy-binding YOUR_GCP_PROJECT_ID \
  --member="serviceAccount:devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com" \
  --role="roles/securityReviewer"

# Workload Identity Federation からのアクセスを許可
gcloud iam service-accounts add-iam-policy-binding \
  devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com \
  --project="YOUR_GCP_PROJECT_ID" \
  --role="roles/iam.workloadIdentityUser" \
  --member="principalSet://iam.googleapis.com/projects/YOUR_GCP_PROJECT_NUMBER/locations/global/workloadIdentityPools/aws-devops-agent-pool/attribute.aws_role/arn:aws:sts::YOUR_AWS_ACCOUNT_ID:assumed-role/YOUR_DEVOPS_AGENT_ROLE"
```

#### 3. AWS側: DevOps Agentの環境変数設定

```bash
# GCP 認証情報の設定ファイル (credential-config.json)
cat > credential-config.json << 'EOF'
{
  "type": "external_account",
  "audience": "//iam.googleapis.com/projects/YOUR_GCP_PROJECT_NUMBER/locations/global/workloadIdentityPools/aws-devops-agent-pool/providers/aws-provider",
  "subject_token_type": "urn:ietf:params:aws:token-type:aws4_request",
  "service_account_impersonation_url": "https://iamcredentials.googleapis.com/v1/projects/-/serviceAccounts/devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com:generateAccessToken",
  "token_url": "https://sts.googleapis.com/v1/token",
  "credential_source": {
    "environment_id": "aws1",
    "region_url": "http://169.254.169.254/latest/meta-data/placement/availability-zone",
    "url": "http://169.254.169.254/latest/meta-data/iam/security-credentials",
    "regional_cred_verification_url": "https://sts.{region}.amazonaws.com?Action=GetCallerIdentity&Version=2011-06-15"
  }
}
EOF

# 環境変数で認証ファイルを指定
export GOOGLE_APPLICATION_CREDENTIALS="$(pwd)/credential-config.json"
```

#### 4. Terraform provider設定（マルチクラウド解析時）

```hcl
# AWS DevOps Agent が GCP リソースも解析する場合
provider "google" {
  project     = "YOUR_GCP_PROJECT_ID"
  region      = "asia-northeast1"
  credentials = file("credential-config.json")
}
```

---

### 方法2: サービスアカウントキー（シンプル）

テスト環境向けのシンプルな接続方法です。キーの管理が必要です。

#### 1. GCP側: サービスアカウントキーの発行

```bash
# サービスアカウントキーを作成
gcloud iam service-accounts keys create devops-agent-key.json \
  --iam-account=devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com
```

#### 2. AWS側: Secrets Managerに保存

```bash
# AWS Secrets Manager にキーを保存
aws secretsmanager create-secret \
  --name "devops-agent/gcp-service-account-key" \
  --secret-string file://devops-agent-key.json

# ローカルのキーファイルを削除
rm devops-agent-key.json
```

#### 3. DevOps Agent から使用

```bash
# Secrets Manager からキーを取得して認証
export GOOGLE_APPLICATION_CREDENTIALS="/tmp/gcp-key.json"
aws secretsmanager get-secret-value \
  --secret-id "devops-agent/gcp-service-account-key" \
  --query 'SecretString' --output text > $GOOGLE_APPLICATION_CREDENTIALS

# DevOps Agent を実行
devops-agent analyze ./terraform-fault-injection/ --provider=gcp
```

---

### 方法3: Terraform State 連携（リモートステート参照）

AWS上のDevOps AgentがGCPのTerraform Stateを直接参照する方法です。

#### 1. GCP側: Terraform StateをGCSバケットに保存

```hcl
# backend.tf (GCP側)
terraform {
  backend "gcs" {
    bucket = "YOUR_GCP_PROJECT_ID-tfstate"
    prefix = "fault-injection"
  }
}
```

#### 2. AWS側: GCSバケットへのアクセス設定

```hcl
# DevOps Agent のTerraformから GCP State を参照
data "terraform_remote_state" "gcp" {
  backend = "gcs"
  config = {
    bucket      = "YOUR_GCP_PROJECT_ID-tfstate"
    prefix      = "fault-injection"
    credentials = file("credential-config.json")
  }
}
```

---

### 方法4: GitHub Actions 経由（CI/CD連携）

GitHub ActionsでAWS DevOps AgentとGCPリソースを同時に解析する方法です。

```yaml
# .github/workflows/devops-agent-multicloud.yml
name: DevOps Agent Multi-Cloud Analysis

on:
  push:
    paths:
      - 'terraform-fault-injection/**'

jobs:
  analyze:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read

    steps:
      - uses: actions/checkout@v4

      # AWS認証
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::YOUR_AWS_ACCOUNT_ID:role/devops-agent-role
          aws-region: ap-northeast-1

      # GCP認証 (Workload Identity Federation)
      - uses: google-github-actions/auth@v2
        with:
          workload_identity_provider: 'projects/YOUR_GCP_PROJECT_NUMBER/locations/global/workloadIdentityPools/github-pool/providers/github-provider'
          service_account: 'devops-agent-sa@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com'

      # DevOps Agent実行（マルチクラウド）
      - name: Run DevOps Agent
        run: |
          devops-agent analyze \
            --aws-source=../DevOpsAgent-AWS/terraform-fault-injection/ \
            --gcp-source=./terraform-fault-injection/ \
            --output=report.json
```

---

### 接続に必要なGCP IAMロール一覧

DevOps Agentの解析に必要な最小権限：

| ロール | 用途 |
|--------|------|
| `roles/viewer` | 全リソースの読み取り |
| `roles/securityReviewer` | セキュリティ設定の確認 |
| `roles/iam.securityReviewer` | IAMポリシーの確認 |
| `roles/cloudsql.viewer` | Cloud SQL設定の確認 |
| `roles/run.viewer` | Cloud Run設定の確認 |
| `roles/compute.viewer` | VPC/FW/LB設定の確認 |

---

### 接続確認コマンド

```bash
# GCP認証が正しく設定されているか確認
gcloud auth application-default print-access-token

# プロジェクトのリソース一覧が取得できるか確認
gcloud compute networks list --project=YOUR_GCP_PROJECT_ID
gcloud run services list --project=YOUR_GCP_PROJECT_ID --region=asia-northeast1
gcloud sql instances list --project=YOUR_GCP_PROJECT_ID
```

---

## デプロイ方法

```bash
# 初期化
terraform init

# プラン確認（障害は含むがterraformとしては有効）
terraform plan -var="gcp_project_id=YOUR_PROJECT_ID"

# デプロイ（実際に問題のあるインフラが構築される）
terraform apply -var="gcp_project_id=YOUR_PROJECT_ID"

# 削除
terraform destroy -var="gcp_project_id=YOUR_PROJECT_ID"
```

## DevOps Agent テスト

```bash
# DevOps Agentに解析させる例（GCP単体）
devops-agent analyze ./terraform-fault-injection/

# マルチクラウド解析（AWS + GCP）
devops-agent analyze \
  --source=./terraform-fault-injection/ \
  --provider=gcp \
  --compare-with=../DevOpsAgent-AWS/terraform-fault-injection/
```

## 注意事項

- ⚠️ このコードは意図的に問題を含んでいます
- ⚠️ 本番環境には絶対にデプロイしないでください
- ⚠️ テスト後は必ず `terraform destroy` でリソースを削除してください
- ⚠️ `terraform apply` は成功しますが、デプロイされたサービスは正常に動作しません
- ⚠️ Workload Identity Federation設定時はGCP側のプロジェクト番号（数値）を使用してください
