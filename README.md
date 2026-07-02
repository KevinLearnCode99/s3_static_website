# S3 Static Website

Terraform configuration for hosting a simple static website on Amazon S3.

The project creates an S3 bucket with static website hosting enabled, uploads the files in `build/`, and outputs the website endpoint after deployment.

## What It Creates

- An S3 bucket named with a random suffix, such as `static-web-1a2b3c4d`
- Public read access for website objects
- S3 static website hosting
- `index.html` as the default document
- `error.html` as the error document

## Prerequisites

- Terraform installed
- AWS credentials configured locally
- Permission to create and manage S3 buckets in AWS

This configuration uses the `us-east-1` AWS region.

## Project Structure

```text
.
+-- build/
|   +-- error.html
|   +-- index.html
+-- provider.tf
+-- s3.tf
+-- README.md
```

## Deploy

Initialize Terraform:

```sh
terraform init
```

Review the planned changes:

```sh
terraform plan
```

Apply the infrastructure:

```sh
terraform apply
```

After the apply completes, Terraform prints the `website_url` output. Open that endpoint in a browser to view the deployed site.

You can also retrieve it later with:

```sh
terraform output website_url
```

## Update Site Content

Edit the files in `build/`, then run:

```sh
terraform apply
```

Terraform will upload the updated objects to S3.

## Destroy

To remove the S3 website resources:

```sh
terraform destroy
```

