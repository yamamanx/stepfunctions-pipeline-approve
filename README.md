# Step Functions Pipeline Approval Demo

CodePipelineから呼び出し可能な承認機能付きStep Functionsステートマシンのデモプロジェクトです。

## 機能

- **リンククリック承認**: メール内のリンクをクリックするだけで承認・否認
- **DynamoDB記録**: 承認結果を自動的にDynamoDBテーブルに保存
- **タイムアウト処理**: 1時間以内に承認されない場合は自動的にタイムアウト
- **Web UI**: 承認・否認後にブラウザで結果を表示

## アーキテクチャ

```
CodePipeline → Step Functions → SNS → Email → API Gateway → Lambda → DynamoDB
                     ↓
               承認待ち状態 ← TaskToken ← Lambda
```

## デプロイ方法

### 1. 承認ワークフローのデプロイ

```bash
aws cloudformation deploy \
  --template-file approval-workflow.yaml \
  --stack-name approval-workflow \
  --parameter-overrides ApproverEmail=your-email@example.com \
  --capabilities CAPABILITY_IAM \
  --profile your-profile
```

### 2. Step Functionsの実行

```bash
aws stepfunctions start-execution \
  --state-machine-arn <StateMachineArn> \
  --name "test-execution-$(date +%s)" \
  --input '{"message": "Test approval request"}' \
  --profile your-profile
```

## 使用方法

1. **Step Functions実行**: 手動またはCodePipelineから実行
2. **メール受信**: 承認者にSNS経由でメール通知
3. **リンククリック**: メール内の✅承認または❌否認リンクをクリック
4. **結果確認**: DynamoDBテーブルで承認履歴を確認

## 作成されるリソース

- **Step Functions**: `PipelineApprovalWorkflow-{StackName}`
- **Lambda関数**: `ApprovalHandler-{StackName}`
- **API Gateway**: `ApprovalAPI-{StackName}`
- **DynamoDB**: `ApprovalLogs-{StackName}`
- **SNS Topic**: `ApprovalTopic-{StackName}`

## ファイル構成

- `approval-workflow.yaml`: メインのCloudFormationテンプレート
- `stepfunctions-approval-demo.yaml`: 旧版（CodePipeline含む）
- `README.md`: このファイル

## 注意事項

- SNSトピックの購読確認メールを最初に確認してください
- TaskTokenは1時間で有効期限が切れます
- DynamoDBテーブルはPAY_PER_REQUESTモードで作成されます