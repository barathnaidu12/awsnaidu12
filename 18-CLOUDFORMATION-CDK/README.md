# AWS CloudFormation and AWS CDK

## CloudFormation
CloudFormation is AWS-native infrastructure as code. A template describes resources and parameters; a stack manages their lifecycle. Change sets show proposed changes before execution. Stack drift detection helps identify differences between template expectations and actual resources.

### Workflow
1. Write a template with parameters, resources, outputs and tags.
2. Validate syntax and run lint/security checks.
3. Create a change set and inspect replacements/deletions.
4. Execute in a sandbox account.
5. Review stack events and outputs.
6. Test update, rollback and drift detection.
7. Delete only lab stacks after confirming retained resources and data.

CLI:
```bash
aws cloudformation validate-template --template-body file://template.yaml
aws cloudformation create-stack --stack-name web-lab --template-body file://template.yaml
aws cloudformation describe-stacks --stack-name web-lab
aws cloudformation describe-stack-events --stack-name web-lab
aws cloudformation detect-stack-drift --stack-name web-lab
```

Minimal template:
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Small learning example
Resources:
  LabBucket:
    Type: AWS::S3::Bucket
    Properties:
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
Outputs:
  BucketName:
    Value: !Ref LabBucket
```

## AWS CDK
CDK lets developers define cloud infrastructure using supported programming languages. Constructs are synthesized into CloudFormation templates. Learn app, stack, construct, context, synthesis, bootstrap and asset publishing.

Example TypeScript:
```typescript
import * as cdk from 'aws-cdk-lib';
import * as s3 from 'aws-cdk-lib/aws-s3';

const app = new cdk.App();
const stack = new cdk.Stack(app, 'LearningStack');
new s3.Bucket(stack, 'PrivateBucket', {
  blockPublicAccess: s3.BlockPublicAccess.BLOCK_ALL,
  encryption: s3.BucketEncryption.S3_MANAGED,
  enforceSSL: true,
});
```

Typical workflow:
```bash
npm install
npx cdk synth
npx cdk diff
npx cdk bootstrap
npx cdk deploy
```
Bootstrap only the intended account/Region and review the synthesized template and diff before deployment.

## Comparison with Terraform
CloudFormation/CDK are AWS-native and integrate closely with AWS resource lifecycle. Terraform supports many providers and has its own state model. Tool choice depends on team skills, multi-cloud needs, ecosystem and governance. Do not manage the same resource with multiple IaC tools.

## Security and troubleshooting
Use change sets/diffs, least-privilege deployment roles, protected state/artifacts, secret references rather than plaintext parameters, stack policies where appropriate and rollback monitoring. Diagnose failed resources through stack events, IAM authorization, quotas, dependency ordering, unsupported properties and asset publishing/bootstrap permissions.

## Interview checkpoints
Explain stack vs template, change set, drift, intrinsic functions, nested stacks, CDK constructs, synth vs deploy, bootstrap, Terraform state and safe handling of destructive changes.
