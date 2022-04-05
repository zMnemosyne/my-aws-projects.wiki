# AWS - ECS and Fargate
I was recently tasked with finding a way to support a new application that would connect to an external database, download images and documents to be stored on S3 and accessed by a different application. Having recently passed the AWS Solutions Architect exam, I knew that ECS or Fargate was the direction I wanted to go in. We run a lean IT team internally and the idea of getting away from managing unnecessary and outsized EC2 instances for this simple application made it even more appealing. Today, I was able to successfully implement AWS Fargate and deploy that application.

Basic steps:
1. Setup a **private** repository in Amazon ECR.