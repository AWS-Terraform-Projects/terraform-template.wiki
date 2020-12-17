# Overview
This wiki page provides instructions on how to initialize a new Terraform repository using this template repository. By using this template repository as a base, the new repository will inherit the following functionalities:

1. A GitHub Actions CI/CD workflow that deploys to AWS
2. A Terraform project structure that follows the best practices as recommended by Hashicorp

## Create a new repository
Start by creating a new GitHub repository by using this template repository. Click on the **Use this template** button as shown below
  
<kbd>![](https://github.com/AWS-Terraform-Projects/terraform-template/blob/master/documentation/use-terraform-template.png)</kbd>

## Configure a remote backend for Terraform
`Terraform` is a stateful build tool that needs to create and access its state across multiple deployments. These state files are used by `Terraform` to manage the resources it has created. While testing on local workstations, this files are created in the developer's workstation. But while running in a CI/CD pipeline on remote servers, these state files have to be persisted in a safe and consistent data store. This template repository supports the following two remote data stores:
1. An AWS S3 bucket
2. A (free) Terraform Cloud workspace

## Configure S3 as an remote back-end for Terraform
*  ### Create a S3 bucket in AWS
Create a new S3 bucket in AWS for storing the state files 'Terraform' creates. The S3 bucket should be private so that only the AWS account with the correct credentials can access the files stored in this bucket.
Once the bucket has been created, create a folder in the bucket. This folder will be used as the **key** by `Terraform` for storing its files. 

Each `Terraform` project should store its files in a separate folder or **key** in this S3 bucket. Turn on versioning for the bucket so that the files in this S3 bucket are version-controlled

At the end of this step, we should have two values needed for the next step:
1. The S3 bucket name
2. The folder or **key** for storing `Terraform` files within the S3 bucket
 
*  ### Edit backend-s3.hcl
*  ### Edit terraform.yml to use the backend-s3.hcl as the remote backend
*  ### Create GitHub Secrets for AWS credentials


## Configure Terraform Cloud as an remote back-end for Terraform
*  ### Create a free Terraform Cloud account
*  ### Create a Terraform organization and workspace 
*  ### Generate a Terraform Team API token
*  ### Add the Terraform Team API token as a GitHub Secret
*  ### Edit backend.hcl with the Terraform organization and workspace details
*  ### Edit terraform.yml to use the backend.hcl as the remote backend
