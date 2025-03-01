# Troubleshooting Guide

This document provides solutions to common issues you might encounter when working with the Intelligent LLM Agent.

## Environment Setup Issues

### Virtual Environment Creation Fails

**Problem**: The `setup_venv.bat` script fails to create a virtual environment.

**Solutions**:
1. Ensure Python 3.9 or higher is installed and in your PATH.
2. Try creating the virtual environment manually:
   ```bash
   python -m venv venv
   venv\Scripts\activate
   pip install -r requirements.txt
   ```
3. Check for permission issues in the project directory.

### Package Installation Fails

**Problem**: Pip fails to install packages from requirements.txt.

**Solutions**:
1. Update pip: `python -m pip install --upgrade pip`
2. Install packages one by one to identify the problematic package.
3. Check internet connectivity and proxy settings.
4. Verify that the package versions in requirements.txt are compatible with your Python version.

## Testing Issues

### Tests Fail

**Problem**: Running `run_tests.bat` results in test failures.

**Solutions**:
1. Check the test output to identify the failing tests.
2. Verify that all required environment variables are set in your `.env` file.
3. Ensure that the AWS credentials are correctly configured if the tests interact with AWS services.
4. Run individual tests to isolate the issue: `python -m pytest tests/test_file.py::TestClass::test_function -v`

### Linting Issues

**Problem**: Linting checks fail when running `run_lint.bat`.

**Solutions**:
1. Run `format_code.bat` to automatically fix formatting issues.
2. Address specific linting errors manually by checking the error messages.
3. If necessary, update the linting configuration in `.flake8` or `pyproject.toml`.

## AWS Configuration Issues

### AWS Credentials Not Found

**Problem**: The `check_aws.bat` script reports that AWS credentials are not found.

**Solutions**:
1. Configure AWS credentials using the AWS CLI: `aws configure`
2. Set AWS credentials as environment variables:
   ```bash
   set AWS_ACCESS_KEY_ID=your_access_key
   set AWS_SECRET_ACCESS_KEY=your_secret_key
   set AWS_REGION=your_region
   ```
3. Create or update the AWS credentials file at `~/.aws/credentials`.

### Insufficient Permissions

**Problem**: The `check_aws.bat` script reports insufficient permissions for AWS services.

**Solutions**:
1. Verify that the AWS user has the necessary permissions for Lambda, DynamoDB, and CloudWatch.
2. Attach the required policies to the AWS user or role.
3. Create a custom policy with the minimum required permissions.

## Deployment Issues

### Terraform Initialization Fails

**Problem**: Terraform initialization fails when running `deploy_from_venv.bat`.

**Solutions**:
1. Ensure Terraform is installed and in your PATH.
2. Check internet connectivity and proxy settings.
3. Delete the `.terraform` directory and try again.
4. Verify that the AWS credentials have permissions to create the required resources.

### Terraform Apply Fails

**Problem**: Terraform apply fails when running `deploy_from_venv.bat`.

**Solutions**:
1. Check the Terraform error message for specific issues.
2. Verify that the AWS credentials have permissions to create the required resources.
3. Check if the resources already exist and need to be imported or removed.
4. Run `terraform plan` to see what changes Terraform will make.

## Runtime Issues

### Lambda Function Errors

**Problem**: The Lambda function returns errors or times out.

**Solutions**:
1. Check the CloudWatch logs for error messages.
2. Verify that the Lambda function has the necessary permissions.
3. Increase the Lambda function timeout if it's timing out.
4. Check if the Lambda function has enough memory.
5. Verify that all required environment variables are set.

### DynamoDB Cache Issues

**Problem**: The DynamoDB cache is not working correctly.

**Solutions**:
1. Verify that the DynamoDB table exists and has the correct schema.
2. Check that the Lambda function has permissions to access the DynamoDB table.
3. Verify that the cache TTL is set correctly.
4. Check the CloudWatch logs for error messages related to DynamoDB.

## LLM Provider Issues

### API Key Issues

**Problem**: The LLM provider API key is not working.

**Solutions**:
1. Verify that the API key is correct and not expired.
2. Check if the API key has the necessary permissions.
3. Verify that the API key is set correctly in the environment variables.
4. Check if the LLM provider is experiencing service issues.

### Rate Limiting

**Problem**: The LLM provider is rate limiting requests.

**Solutions**:
1. Implement retry logic with exponential backoff.
2. Reduce the frequency of requests.
3. Contact the LLM provider to increase your rate limits.
4. Use caching to reduce the number of requests.

## General Troubleshooting Steps

1. **Check Logs**: Always check the CloudWatch logs for error messages.
2. **Verify Configuration**: Ensure all environment variables and configuration settings are correct.
3. **Test Locally**: Run the application locally to isolate issues.
4. **Update Dependencies**: Keep all dependencies up to date.
5. **Restart Services**: Sometimes simply restarting services can resolve issues.

## Getting Help

If you're still experiencing issues after trying the solutions in this guide, please:

1. Create an issue on GitHub with detailed information about the problem.
2. Include steps to reproduce the issue, expected behavior, and actual behavior.
3. Attach relevant logs and error messages.
4. Specify your environment details (OS, Python version, etc.).
