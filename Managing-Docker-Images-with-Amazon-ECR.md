## Why use containers?
* Portable 
* Flexible
* Fast
* Efficient

## Registries, repositories, and images 
<TODO: more things>

## How to build an image?
* Dockerfile: https://github.com/yinshiua/socket.io-chat-fargate/blob/master/services/client/Dockerfile
* Build an image: `docker build -t fargate-chat-demo:v1 services/client/`

## Two ways to reference a container image
* Mutable Docker image tag
  * `ubuntu:18.04`
  * `ubuntu:latest`
  * `myimage:dev`
* Immutable SHA256 digest
  * `ubuntu@sha256: de774a3145f7ca4f0bd144c7d4ffb2931e0663…`

## Why use Amazon Elastic Container Registry (ECR)?
* Fully managed - eliminates the need to operate and scale the infrastructure required to power your container registry. There is no software to install and manage or infrastructure to scale.
* Secure - Your container images over HTTPS and automatically encrypts your images at rest. You can configure policies to manage permissions and control access to your images using IAM.
* Highly Available - Your container images are highly available and accessible, allowing you to reliably deploy new containers for your applications.
* Simplified Workflow - Integrated with Amazon ECS and the Docker CLI, allowing you to simplify your development and production workflows.

## How to push an image to ECR?
* Registry login: `$(aws ecr get-login --no-include-email)`
* Tag image: `docker tag fargate-chat-demo:v1 012345678901.dkr.ecr.us-east-2.amazonaws.com/fargate-chat-demo:v1`
* Push image: `docker push 012345678901.dkr.ecr.us-east-2.amazonaws.com/fargate-chat-demo:v1`

## How to automate deployments?
* CodePipeline
* CodeBuild
* CodeDeploy
* CloudFormation

## Setup an application yourself
See [instructions](https://github.com/yinshiua/socket.io-chat-fargate/blob/master/docs/deploy.md).

## Learn more about this app
https://medium.com/containers-on-aws/making-my-socket-io-chat-app-production-ready-with-vue-js-dynamodb-codepipeline-and-codebuild-e6cd24b4b79e