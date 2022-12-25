# [Landing Zone](https://cloud.google.com/architecture/landing-zones)
Pre-requisite
- complete the foundational setup for your organization. It includes [creating an organization resource](https://cloud.google.com/resource-manager/docs/creating-managing-organization) and [creating a billing account](https://cloud.google.com/billing/docs/how-to/manage-billing-account)


# [GCP blueprints](https://cloud.google.com/anthos-config-management/docs/concepts/blueprints)
A blueprint is a package of deployable, reusable configuration and policy that implements and documents a specific opinionated solution.

- GCP provides blueprints for either Kubernetes or Terraform.

## Terraform blueprints
[Catelog](https://cloud.google.com/docs/terraform/blueprints/terraform-blueprints)
- Part of landing zone technical best practices

### Security Foundation Terraform blueprint 
[The Git repos shows how the CFT Terraform modules can build a secure foundation](https://github.com/terraform-google-modules/terraform-example-foundation)
#### 0. bootstrap (semi-automate)
[terraform-google-bootstrap](https://github.com/terraform-google-modules/terraform-google-bootstrap) (aka CFT Bootstrap module) is to help bootstrap a GCP organization, creating all the required GCP resources & permissions

The bootstrap step includes 2 projects
- `prj-b-seed`: stores Terraform state (in bucket) and has the service accounts that can create or modify infrastructure.
- `prj-b-cicd`: the deployment of that infrastructure is coordinated by your CI/CD tool(Cloud Build or Jenkins)
#### [1. org](https://github.com/terraform-google-modules/terraform-example-foundation#1-org)
Terraform code is deployed by your chosen CI/CI tool in step [0. bootstrap](#0-bootstrap-semi-automate)

## Kubernetes Resource Model (KRM) blueprints
- Not part of landing zone technical best practices
- [Hosted on Github](https://github.com/GoogleCloudPlatform/blueprints)

