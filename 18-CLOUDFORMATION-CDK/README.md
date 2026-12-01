# AWS CloudFormation and AWS CDK — Infrastructure as Code

## 1. Learning objectives
Create repeatable infrastructure using CloudFormation and CDK; inspect change sets/diffs; manage dependencies, drift, deployment roles and rollback. Prerequisites: YAML/JSON, IAM and AWS resource basics.

## 2. Infrastructure as Code
IaC describes infrastructure in version-controlled definitions so it can be reviewed, tested, reproduced and audited. Treat IaC like application code: peer review, automated validation, security scanning, controlled deployments and rollback planning.

## 3. CloudFormation concepts
A template may contain Parameters, Mappings, Conditions, Resources and Outputs. A stack is a deployed collection of resources. Intrinsic functions include Ref, GetAtt, Sub, Join and ImportValue. Change sets preview modifications, including replacements/deletions. Drift detection compares supported actual properties with expected template state.

## 4. Secure S3 template
    AWSTemplateFormatVersion: '2010-09-09'
    Description: Private learning bucket
    Resources:
      LabBucket:
        Type: AWS::S3::Bucket
        Properties:
          PublicAccessBlockConfiguration:
            BlockPublicAcls: true
            BlockPublicPolicy: true
            IgnorePublicAcls: true
            RestrictPublicBuckets: true
          BucketEncryption:
            ServerSideEncryptionConfiguration:
              - ServerSideEncryptionByDefault:
                  SSEAlgorithm: AES256
    Outputs:
      BucketName:
        Value: !Ref LabBucket
For production consider versioning, lifecycle, access logging, ownership controls, retention and KMS requirements.

## 5. Safe CloudFormation workflow
1. Validate template syntax and run cfn-lint/security checks.
2. Create a change set.
3. Inspect replacements, deletions, IAM capabilities and retention.
4. Execute only after approval.
5. Watch stack events and outputs.
6. Test application behaviour.
7. Detect drift and reconcile through IaC.
8. Delete lab stacks only after reviewing retained data and dependencies.

    aws cloudformation validate-template --template-body file://template.yaml
    aws cloudformation create-change-set --stack-name lab-stack --change-set-name review-001 --change-set-type CREATE --template-body file://template.yaml
    aws cloudformation describe-change-set --stack-name lab-stack --change-set-name review-001
    aws cloudformation execute-change-set --stack-name lab-stack --change-set-name review-001
    aws cloudformation describe-stack-events --stack-name lab-stack
    aws cloudformation detect-stack-drift --stack-name lab-stack

## 6. CDK concepts
CDK defines infrastructure using supported programming languages. An App contains Stacks; Stacks contain Constructs. L1 constructs map directly to CloudFormation resources, L2 provide higher-level abstractions, and L3 provide patterns. Synthesis generates CloudFormation. Bootstrap prepares an account/Region with deployment resources and roles.

## 7. TypeScript CDK example
    import * as cdk from 'aws-cdk-lib';
    import * as s3 from 'aws-cdk-lib/aws-s3';
    const app = new cdk.App();
    const stack = new cdk.Stack(app, 'LearningStack');
    new s3.Bucket(stack, 'PrivateBucket', {
      blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
      encryption: s3.BucketEncryption.S3_MANAGED,
      enforceSSL: true,
      versioned: true,
    });

    npm install
    npx cdk synth
    npx cdk diff
    npx cdk bootstrap aws://ACCOUNT_ID/ap-south-1
    npx cdk deploy

Review synthesized templates and diffs. Pin dependencies and commit lockfiles. Bootstrap only intended accounts/Regions after understanding the resources/permissions created.

## 8. Environments, tests and delivery
Separate reusable constructs from environment configuration. Keep secrets in Secrets Manager/SSM SecureString, never source/context. Use unit tests, template assertions, cfn-lint, policy checks and integration deployments. CI should synthesize/validate pull requests, show diffs, require production approval and deploy reviewed revisions.

## 9. CloudFormation vs CDK vs Terraform
CloudFormation is AWS-native declarative IaC. CDK is a programming abstraction that synthesizes CloudFormation. Terraform supports multiple providers and manages state. Choose based on team skills, ecosystem, multi-cloud needs and governance. Do not let multiple IaC tools own the same resource.

## 10. Security and troubleshooting
Use least-privilege deployment roles, separate deployment/runtime permissions, protect artifacts, use secret references, and avoid plaintext secrets in parameters/outputs/logs. Consider stack policies and termination protection for critical stacks.
- CREATE_FAILED: inspect resource error, IAM, quota, naming and dependencies.
- UPDATE_ROLLBACK_FAILED: follow documented continue-update-rollback recovery; do not randomly delete resources.
- Circular dependency: simplify references or split stacks.
- IAM capability error: declare required capability only after reviewing IAM resources.
- CDK asset publish failure: verify bootstrap, permissions, Region and artifact access.
- Unexpected replacement: inspect immutable property changes in change set/diff.
- Drift: decide whether to import/reconcile or restore template state.

## 11. Cost and interview questions
IaC does not make deployed resources free. Include bootstrap buckets, logs, pipelines, retained snapshots and workload services in cost reviews.
Interview: template vs stack; change set; drift; CDK synth; construct levels; bootstrap; CDK vs Terraform; why console edits create drift.

## 12. Exercises and checklist
Create private S3 bucket in CloudFormation; enable versioning with a change set; detect drift; implement equivalent CDK; write a template assertion; validate in CI.
Checklist: version control; lint/tests; diff review; least-privilege deploy role; secret handling; protected artifacts; rollback; drift process; stack protection; cost cleanup.

Official docs: [CloudFormation](https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/), [CDK](https://docs.aws.amazon.com/cdk/v2/guide/), [CDK API](https://docs.aws.amazon.com/cdk/api/v2/).