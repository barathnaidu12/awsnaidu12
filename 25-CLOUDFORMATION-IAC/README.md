# AWS CloudFormation

## Purpose
CloudFormation provisions AWS resources from declarative templates. A stack is a managed collection of resources. Change sets preview proposed updates; stack policies and rollback controls help protect critical resources.

## Minimal template
```yaml
AWSTemplateFormatVersion: '2010-09-09'
Description: Learning S3 bucket with public access blocked
Resources:
  LearningBucket:
    Type: AWS::S3::Bucket
    Properties:
      PublicAccessBlockConfiguration:
        BlockPublicAcls: true
        BlockPublicPolicy: true
        IgnorePublicAcls: true
        RestrictPublicBuckets: true
Outputs:
  BucketName:
    Value: !Ref LearningBucket
```

## CLI workflow
```bash
aws cloudformation validate-template --template-body file://template.yaml
aws cloudformation create-stack --stack-name learning-stack --template-body file://template.yaml
aws cloudformation describe-stacks --stack-name learning-stack
aws cloudformation delete-stack --stack-name learning-stack
```

For production, add parameters, tags, IAM capabilities when required, change sets, drift detection and deletion protection for critical resources. Never embed credentials in templates.

## Terraform comparison
CloudFormation is AWS-native and integrates deeply with AWS resource types; Terraform uses providers and a broader multi-platform ecosystem. Choose based on team skills, governance, portability and operational requirements.

Interview: stack vs change set; intrinsic functions; nested stacks; drift detection; rollback; deletion policy; stack sets.

Docs: https://docs.aws.amazon.com/AWSCloudFormation/latest/UserGuide/Welcome.html
