# AWS Lambda Empty Function Project

This starter project consists of:
* Function.cs - class file containing a class with a single function handler method
* aws-lambda-tools-defaults.json - default argument settings for use with Visual Studio and command line deployment tools for AWS

You may also have a test project depending on the options selected.

The generated function handler is a simple method accepting a string argument that returns the uppercase equivalent of the input string. Replace the body of this method, and parameters, to suit your needs. 

## Running Locally with AWS SAM CLI

The easiest way to test your Lambda function locally is using the AWS Serverless Application Model (SAM) CLI.

### Prerequisites
1. Install AWS SAM CLI: https://docs.aws.amazon.com/serverless-application-model/latest/developerguide/install-sam-cli.html
2. Install Docker or Podman (SAM uses containers to run Lambda locally)
3. Have AWS credentials configured (or use `--profile` flag)

### Quick Start

1. **Build the project**:
   ```bash
   sam build
   ```

2. **Start local API Gateway and Lambda**:
   ```bash
   sam local start-api
   ```

3. **Test your function**:
   ```bash
   curl -X POST http://localhost:3000/ -d '{"input":"hello world"}'
   ```

### Invoke Individual Lambda Function

To invoke your Lambda function directly (without API Gateway):

```bash
sam local invoke "Function" -e events/event.json
```

Create an `events/event.json` file with sample Lambda event data:
```json
{
  "input": "hello world"
}
```

### Debugging

Start SAM with debugging enabled:
```bash
sam local start-api -d 5858
```

Then attach your debugger to port 5858.

## Here are some steps to follow from Visual Studio:

To deploy your function to AWS Lambda, right click the project in Solution Explorer and select *Publish to AWS Lambda*.

To view your deployed function open its Function View window by double-clicking the function name shown beneath the AWS Lambda node in the AWS Explorer tree.

To perform testing against your deployed function use the Test Invoke tab in the opened Function View window.

To configure event sources for your deployed function, for example to have your function invoked when an object is created in an Amazon S3 bucket, use the Event Sources tab in the opened Function View window.

To update the runtime configuration of your deployed function use the Configuration tab in the opened Function View window.

To view execution logs of invocations of your function use the Logs tab in the opened Function View window.

## Here are some steps to follow to get started from the command line:

Once you have edited your template and code you can deploy your application using the [Amazon.Lambda.Tools Global Tool](https://github.com/aws/aws-extensions-for-dotnet-cli#aws-lambda-amazonlambdatools) from the command line.

Install Amazon.Lambda.Tools Global Tools if not already installed.
```
    dotnet tool install -g Amazon.Lambda.Tools
```

If already installed check if new version is available.
```
    dotnet tool update -g Amazon.Lambda.Tools
```

Execute unit tests
```
    cd "plants-api/test/plants-api.Tests"
    dotnet test
```

Deploy function to AWS Lambda
```
    cd "plants-api/src/plants-api"
    dotnet lambda deploy-function
```
