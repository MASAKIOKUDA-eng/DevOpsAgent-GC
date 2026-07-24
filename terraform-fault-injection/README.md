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

## AWS DevOps Agent から GCP リソースへの接続方法（MCP連携）

AWS DevOps AgentはMCP（Model Context Protocol）サーバーの接続をサポートしており、
GCPのリモートMCPサーバーを登録することで、GCPリソースの監視・調査が可能になります。

> **参考ドキュメント:**
> - [Connecting MCP Servers - AWS DevOps Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/configuring-integrations-and-knowledge-connecting-mcp-servers.html)
> - [AWS::DevOpsAgent::Association MCPServerConfiguration](https://docs.aws.amazon.com/AWSCloudFormation/latest/TemplateReference/aws-properties-devopsagent-association-mcpserverconfiguration.html)
> - [Cloud Monitoring Remote MCP Server - Google Cloud](https://docs.cloud.google.com/monitoring/docs/use-monitoring-mcp)
> - [Cloud Logging Remote MCP Server - Google Cloud](https://docs.cloud.google.com/logging/docs/use-logging-mcp)

---

### 概要: MCP連携アーキテクチャ

```
┌─────────────────────────────────────┐     ┌──────────────────────────────────────┐
│         AWS Account                  │     │         Google Cloud Project           │
│                                      │     │                                        │
│  ┌─────────────────────────────┐    │     │  ┌──────────────────────────────────┐  │
│  │   AWS DevOps Agent          │    │     │  │  GCP Remote MCP Servers          │  │
│  │   (Agent Space)             │────┼─────┼─▶│  - Cloud Monitoring MCP          │  │
│  │                             │    │     │  │  - Cloud Logging MCP             │  │
│  │   カスタムMCPサーバー登録:   │    │     │  │  - Database Insights MCP         │  │
│  │   - GCP Monitoring          │    │     │  │  - GKE MCP                       │  │
│  │   - GCP Logging             │    │     │  └──────────────────────────────────┘  │
│  │   - GCP DB Insights         │    │     │                                        │
│  └─────────────────────────────┘    │     │  ┌──────────────────────────────────┐  │
│                                      │     │  │  GCPリソース                      │  │
│  ┌─────────────────────────────┐    │     │  │  - Cloud Run                     │  │
│  │  GitHub Repository          │    │     │  │  - Cloud SQL                     │  │
│  │  (DevOpsAgent-GC)           │    │     │  │  - Cloud Load Balancing          │  │
│  └─────────────────────────────┘    │     │  │  - VPC / Firewall                │  │
│                                      │     │  └──────────────────────────────────┘  │
└─────────────────────────────────────┘     └──────────────────────────────────────┘
```

---

### Step 1: GCP側 - リモートMCPサーバーの有効化

Google Cloudは以下のリモートMCPサーバーを公式提供しています。
各APIを有効にすると、対応するMCPエンドポイントが利用可能になります。

```bash
# 必要なAPIを有効化
gcloud services enable monitoring.googleapis.com --project=YOUR_GCP_PROJECT_ID
gcloud services enable logging.googleapis.com --project=YOUR_GCP_PROJECT_ID
gcloud services enable sqladmin.googleapis.com --project=YOUR_GCP_PROJECT_ID
gcloud services enable run.googleapis.com --project=YOUR_GCP_PROJECT_ID
gcloud services enable compute.googleapis.com --project=YOUR_GCP_PROJECT_ID
```

利用可能なGCPリモートMCPサーバー:

| MCP サーバー | 用途 | ドキュメント |
|-------------|------|-------------|
| Cloud Monitoring MCP | メトリクス、アラート、ダッシュボード取得 | [docs](https://docs.cloud.google.com/monitoring/docs/use-monitoring-mcp) |
| Cloud Logging MCP | ログ検索・分析 | [docs](https://docs.cloud.google.com/logging/docs/use-logging-mcp) |
| Database Insights MCP | Cloud SQLクエリ・システムメトリクス | [docs](https://docs.cloud.google.com/sql/docs/postgres/use-database-insights-mcp) |
| GKE MCP | GKE/Kubernetesリソースの読み取り | [docs](https://docs.cloud.google.com/kubernetes-engine/docs/how-to/use-gke-mcp) |

---

### Step 2: GCP側 - 認証用サービスアカウントの作成

AWS DevOps AgentがGCP MCPサーバーにアクセスするための認証を設定します。

```bash
# サービスアカウント作成
gcloud iam service-accounts create devops-agent-mcp \
  --project="YOUR_GCP_PROJECT_ID" \
  --display-name="AWS DevOps Agent MCP Access"

# 必要なロールを付与
ROLES=(
  "roles/monitoring.viewer"
  "roles/logging.viewer"
  "roles/cloudsql.viewer"
  "roles/run.viewer"
  "roles/compute.viewer"
)

for role in "${ROLES[@]}"; do
  gcloud projects add-iam-policy-binding YOUR_GCP_PROJECT_ID \
    --member="serviceAccount:devops-agent-mcp@YOUR_GCP_PROJECT_ID.iam.gserviceaccount.com" \
    --role="$role"
done
```

---

### Step 3: AWS DevOps Agent - MCPサーバーの登録

AWS DevOps AgentのAgent SpaceにGCPのMCPサーバーをカスタムMCPとして登録します。

#### CLI を使用する場合

```bash
# Step 3a: MCPサーバーを登録（アカウントレベル）
aws devops-agent register-service \
  --type MCP \
  --display-name "GCP Cloud Monitoring" \
  --mcp-server-details '{
    "endpointUrl": "https://monitoring.googleapis.com/mcp",
    "serverName": "gcp-cloud-monitoring"
  }'

# register-serviceのレスポンスから service-id を取得
# 例: SERVICE_ID="xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx"

# Step 3b: Agent Spaceにアソシエーション作成
aws devops-agent associate-service \
  --agent-space-id YOUR_AGENT_SPACE_ID \
  --service-id $SERVICE_ID \
  --configuration '{
    "mcpServer": {
      "serverName": "gcp-cloud-monitoring",
      "endpointUrl": "https://monitoring.googleapis.com/mcp",
      "tools": [
        "get_time_series",
        "list_alerting_policies",
        "get_dashboards"
      ]
    }
  }'
```

#### CloudFormation を使用する場合

```yaml
Resources:
  GCPMonitoringMCPAssociation:
    Type: AWS::DevOpsAgent::Association
    Properties:
      AgentSpaceId: !Ref AgentSpaceId
      ServiceId: !Ref GCPMonitoringServiceId
      Configuration:
        MCPServer:
          ServerName: "gcp-cloud-monitoring"
          EndpointUrl: "https://monitoring.googleapis.com/mcp"
          Description: "Google Cloud Monitoring MCP for GCP resource monitoring"
          Tools:
            - "get_time_series"
            - "list_alerting_policies"
            - "get_dashboards"

  GCPLoggingMCPAssociation:
    Type: AWS::DevOpsAgent::Association
    Properties:
      AgentSpaceId: !Ref AgentSpaceId
      ServiceId: !Ref GCPLoggingServiceId
      Configuration:
        MCPServer:
          ServerName: "gcp-cloud-logging"
          EndpointUrl: "https://logging.googleapis.com/mcp"
          Description: "Google Cloud Logging MCP for log analysis"
          Tools:
            - "list_log_entries"
            - "get_log_entry"

  GCPDatabaseInsightsMCPAssociation:
    Type: AWS::DevOpsAgent::Association
    Properties:
      AgentSpaceId: !Ref AgentSpaceId
      ServiceId: !Ref GCPDBInsightsServiceId
      Configuration:
        MCPServer:
          ServerName: "gcp-database-insights"
          EndpointUrl: "https://sqladmin.googleapis.com/mcp"
          Description: "Google Cloud SQL Database Insights MCP"
          Tools:
            - "get_query_insights"
            - "get_system_metrics"
```

#### Terraform (awscc provider) を使用する場合

```hcl
resource "awscc_devopsagent_association" "gcp_monitoring" {
  agent_space_id = var.agent_space_id
  service_id     = awscc_devopsagent_service.gcp_monitoring.service_id

  configuration = {
    mcp_server = {
      server_name  = "gcp-cloud-monitoring"
      endpoint_url = "https://monitoring.googleapis.com/mcp"
      description  = "Google Cloud Monitoring MCP"
      tools        = ["get_time_series", "list_alerting_policies", "get_dashboards"]
    }
  }
}

resource "awscc_devopsagent_association" "gcp_logging" {
  agent_space_id = var.agent_space_id
  service_id     = awscc_devopsagent_service.gcp_logging.service_id

  configuration = {
    mcp_server = {
      server_name  = "gcp-cloud-logging"
      endpoint_url = "https://logging.googleapis.com/mcp"
      description  = "Google Cloud Logging MCP"
      tools        = ["list_log_entries", "get_log_entry"]
    }
  }
}
```

---

### Step 4: GitHub リポジトリの接続

AWS DevOps AgentにこのGitHubリポジトリ（DevOpsAgent-GC）を接続し、
Terraformコードの解析とデプロイ追跡を有効にします。

```bash
# GitHub統合が登録済みの前提で、リポジトリをAgent Spaceに接続
aws devops-agent associate-service \
  --agent-space-id YOUR_AGENT_SPACE_ID \
  --service-id YOUR_GITHUB_SERVICE_ID \
  --configuration '{
    "github": {
      "repositoryName": "DevOpsAgent-GC",
      "ownerName": "MASAKIOKUDA-eng",
      "ownerType": "USER",
      "repositoryId": "YOUR_REPO_NUMERIC_ID"
    }
  }'
```

> **Note**: GitHub統合は2段階のプロセスです:
> 1. アカウントレベルでGitHubを登録（Settings → CI/CD → GitHub → Register）
> 2. 個別リポジトリをAgent Spaceに接続（上記コマンド）
>
> 詳細: [Connecting GitHub - AWS DevOps Agent](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-cicd-pipelines-connecting-github.html)

---

### Step 5: AWS DevOps Agent から MCP 経由でアクセス

IDE（Kiro, Claude Code, Cursor等）からAWS DevOps AgentのリモートMCPエンドポイントに接続し、
GCPリソースの状態を調査できます。

```jsonc
// .kiro/settings/mcp.json or cursor settings
{
  "mcpServers": {
    "aws-devops-agent": {
      "url": "https://devops-agent.YOUR_REGION.api.aws/mcp/YOUR_AGENT_SPACE_ID",
      "auth": {
        "type": "sigv4",
        "region": "ap-northeast-1",
        "service": "devops-agent"
      }
    }
  }
}
```

> **参考**: [Connect to DevOps Agent remote servers](https://docs.aws.amazon.com/devopsagent/latest/userguide/accessing-devops-agent-connect-to-devops-agent-remote-servers.html)

---

### 接続に必要なGCP IAMロール一覧

| ロール | MCP サーバー | 用途 |
|--------|-------------|------|
| `roles/monitoring.viewer` | Cloud Monitoring MCP | メトリクス・アラート読み取り |
| `roles/logging.viewer` | Cloud Logging MCP | ログ読み取り |
| `roles/cloudsql.viewer` | Database Insights MCP | Cloud SQL監視 |
| `roles/run.viewer` | (カスタムMCP) | Cloud Run設定確認 |
| `roles/compute.viewer` | (カスタムMCP) | VPC/FW/LB設定確認 |

---

### 接続確認

```bash
# 1. GCP MCP サーバーへの疎通確認
curl -H "Authorization: Bearer $(gcloud auth print-access-token)" \
  "https://monitoring.googleapis.com/v3/projects/YOUR_GCP_PROJECT_ID/timeSeries"

# 2. AWS DevOps Agent で GCP リソースの調査を実行
#    Agent Space Web App または MCP経由で以下のように質問:
#    「GCPプロジェクトのCloud SQLインスタンスのヘルスチェックを確認して」
#    「Cloud RunサービスのログからエラーをECS障害と比較して」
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
