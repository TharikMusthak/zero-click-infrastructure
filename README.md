# Zero-Click Infrastructure

## Project Overview

This project demonstrates Infrastructure as Code (IaC) using Terraform and Docker.

The project provisions a local Nginx web server using Terraform without requiring paid cloud services.

## Technologies Used

- Linux Mint
- Terraform
- Docker
- Nginx
- Git

## Architecture

Terraform → Docker Provider → Nginx Docker Image → Docker Container

## Application Details

- Container Name: `terraform-web-server`
- Docker Image: `nginx:alpine`
- Container Port: `80`
- Local Port: `8080`
- Application URL: http://localhost:8080

## Prerequisites

- Linux system
- Docker
- Terraform
- Git

## Deployment Instructions

Clone this repository and enter the project directory.

```bash
terraform init
terraform fmt
terraform validate
terraform plan
terraform apply
```

Open the application:

http://localhost:8080

## Verify Deployment

```bash
docker ps
curl -I http://localhost:8080
```

## Cleanup

To remove the Terraform-managed resources:

```bash
terraform destroy
```

## Learning Objectives

- Understand Infrastructure as Code.
- Configure Terraform Docker Provider.
- Provision Docker images and containers using Terraform.
- Deploy and test a local web server.

## Cost

This project runs locally and does not require paid AWS or other cloud infrastructure.
