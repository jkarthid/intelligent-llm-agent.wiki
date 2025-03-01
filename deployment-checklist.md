# Deployment Checklist

This document provides a checklist for deploying the Intelligent LLM Agent to AWS.

## Pre-Deployment Checks

- [ ] All tests pass (`run_all_tests.bat`)
- [ ] Code is properly formatted (`format_code.bat`)
- [ ] AWS configuration is correct (`check_aws.bat`)
- [ ] Environment variables are set in `.env` file
- [ ] Terraform configuration is correct
- [ ] All required dependencies are installed

## Deployment Steps

1. **Prepare Environment**

   - [ ] Set up virtual environment (`setup_venv.bat`)
   - [ ] Activate virtual environment (`venv\Scripts\activate.bat`)
   - [ ] Install dependencies (`pip install -r requirements.txt`)

2. **Run Tests**

   - [ ] Run all tests (`python -m pytest`)
   - [ ] Verify test coverage (`python -m pytest --cov=src tests/`)

3. **Check AWS Configuration**

   - [ ] Run AWS configuration check (`python check_aws_config.py`)
   - [ ] Ensure AWS credentials are configured
   - [ ] Ensure AWS region is set
   - [ ] Verify permissions for Lambda, DynamoDB, and CloudWatch

4. **Deploy Infrastructure**

   - [ ] Initialize Terraform (`cd infrastructure && terraform init`)
   - [ ] Validate Terraform configuration (`terraform validate`)
   - [ ] Plan Terraform changes (`terraform plan -out=tfplan`)
   - [ ] Apply Terraform changes (`terraform apply tfplan`)

5. **Verify Deployment**

   - [ ] Check Lambda function in AWS console
   - [ ] Check DynamoDB table in AWS console
   - [ ] Check CloudWatch logs in AWS console
   - [ ] Test the Lambda function with sample input

## Post-Deployment Steps

- [ ] Monitor CloudWatch logs for errors
- [ ] Set up CloudWatch alarms for monitoring
- [ ] Update documentation with deployment details
- [ ] Tag the release in Git (`git tag -a v0.1.0 -m "Initial release"`)

## Rollback Procedure

If deployment fails or issues are discovered after deployment, follow these steps to rollback:

1. **Rollback Infrastructure**

   - [ ] Run Terraform destroy (`cd infrastructure && terraform destroy`)
   - [ ] Verify all resources are removed

2. **Fix Issues**

   - [ ] Identify and fix the issues
   - [ ] Run tests to verify fixes
   - [ ] Redeploy when ready

## Deployment Commands

```bash
# Set up virtual environment
setup_venv.bat

# Run all tests
run_all_tests.bat

# Check AWS configuration
check_aws.bat

# Deploy to AWS
deploy_from_venv.bat
```

## Troubleshooting

If you encounter issues during deployment, check the following:

1. **AWS Credentials**: Ensure AWS credentials are correctly configured.
2. **Permissions**: Verify that the AWS user has the necessary permissions.
3. **Region**: Make sure the AWS region is correctly set.
4. **Terraform State**: Check if Terraform state is corrupted.
5. **Dependencies**: Ensure all dependencies are installed.
6. **Environment Variables**: Verify that all required environment variables are set.
