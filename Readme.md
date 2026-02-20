# Deploy Lambda function

[![FeatureImage](./image/Architecture-Lambda.svg)]

This example shows how to deploy a Lambda function with Terraform. It includes the following resources:
- `aws_iam_role` - IAM role that the Lambda function assumes when it executes.
[![FeatureImage](./image/iam-role-Lambda.PNG)]
- `aws_iam_role_policy` - IAM policy that grants the Lambda function permissions to write logs to CloudWatch.
[![FeatureImage](./image/Lambda-Role.PNG)]
- `aws_lambda_function` - The Lambda function itself, which is created from a ZIP file containing the function code.
[![FeatureImage](./image/Lambda_function.PNG)]
To deploy this example, follow these steps:
1. Create a ZIP file containing your Lambda function code. In this example, the ZIP file is located at `python/hello-python.zip`.
2. Update the `function_name` in the `aws_lambda_function` resource to a unique name for your Lambda function.
3. Run `terraform init` to initialize the Terraform configuration.
4. Run `terraform apply` to create the resources defined in the configuration.
5. After the resources are created, you can test the Lambda function by invoking it from the AWS Management Console or using the AWS CLI.
6. To clean up the resources, run `terraform destroy` to delete all the resources created by this configuration.
[![FeatureImage](./image/Destroy_Lambda.PNG)]
Note: Make sure you have the necessary permissions to create IAM roles and Lambda functions in your AWS account.


