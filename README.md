# AWS VPC with Terraform and GitHub Actions

Creates **only networking resources** in `us-east-1`: one VPC (`10.0.0.0/16`), two public subnets, two private subnets, internet gateway, public/private route tables and associations. No EC2 or NAT gateway. Private subnets have no internet egress; public subnets have a default route to the IGW, but instances do not automatically receive public IPs.

## Prerequisites

1. Existing S3 bucket `vipin-terraform-state-bucket`, accessible in `us-east-1` (change backend region if bucket is elsewhere).
2. AWS credentials with the necessary EC2/VPC permissions (CreateVpc, CreateSubnet, CreateInternetGateway, AttachInternetGateway, CreateRouteTable, CreateRoute, AssociateRouteTable, Describe*, CreateTags, and corresponding deletion permissions for cleanup).
3. S3 permissions: `s3:ListBucket` on the bucket; `s3:GetObject` and `s3:PutObject` on `dev/vpc/terraform.tfstate`; `s3:GetObject`, `s3:PutObject`, `s3:DeleteObject` on `dev/vpc/terraform.tfstate.tflock`. If the bucket uses SSE-KMS, appropriate KMS permissions are also required. Enable S3 versioning for recovery.
4. In GitHub repo **Settings > Secrets and variables > Actions**, add `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY`. Never commit access keys.

## Deploy

1. Push this project's contents to a new GitHub repository, with default branch `main`.
2. Go to **Actions > Terraform AWS VPC > Run workflow** and choose `plan` to review the expected resources.
3. After reviewing, run the workflow again with `apply`. Apply is only enabled on `main` and is **not** automatically triggered on push or PR.
4. Pull requests from the same repository run plan only; forked PRs are skipped because credentials are unavailable. Avoid granting untrusted contributors write access, as workflows run with cloud credentials.

## Local usage

```bash
cd environments/dev
terraform init
terraform fmt -check -recursive ../../modules/vpc .
terraform validate
terraform plan
```

Local use requires AWS credentials via a secure profile or environment. The state is stored at `s3://vipin-terraform-state-bucket/dev/vpc/terraform.tfstate`, with S3 lockfile locking. Terraform does not create the bucket.

## Important

- Ensure the S3 bucket exists and permissions are available; VPC-only IAM permissions are **not** enough for S3 state.
- The two AZs are `us-east-1a` and `us-east-1b`; adjust if your account does not offer them.
- Changes to `main` are not automatically applied. Always inspect the plan.
- This is a learning template, not a production-hardened networking design. Restrict GitHub branch access and rotate long-lived access keys.
- To remove infrastructure, run `terraform destroy` manually after reviewing the plan and understanding impact. There is no automated destroy workflow.

## References

- https://developer.hashicorp.com/terraform/language/backend/s3
- https://github.com/aws-actions/configure-aws-credentials
- https://github.com/hashicorp/setup-terraform
