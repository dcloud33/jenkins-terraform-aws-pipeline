# Jenkins Terraform AWS Pipeline

## Overview

This project demonstrates a Jenkins CI/CD pipeline that automates Terraform infrastructure deployment to AWS.

The pipeline performs formatting checks, initializes Terraform, validates the configuration, generates a Terraform plan, and requires manual approval before applying infrastructure changes.

## Architecture

GitHub Repository
→ Jenkins Pipeline
→ Terraform
→ AWS

## Tools Used

- Jenkins
- Terraform
- AWS
- GitHub
- AWS CLI
- Jenkins Credentials Manager

## What This Project Builds

This lab creates AWS infrastructure using Terraform. The example configuration deploys an S3 bucket, but the pipeline can be reused for larger AWS infrastructure projects such as VPCs, EC2 instances, ALBs, Auto Scaling Groups, and RDS databases.

## Repository Structure

```text
jenkins-terraform-aws-pipeline/
├── Jenkinsfile
├── README.md
├── .gitignore
└── terraform/
    ├── main.tf
    ├── variables.tf
    ├── outputs.tf
    └── terraform.tfvars.example