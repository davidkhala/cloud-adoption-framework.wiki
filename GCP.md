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
0. bootstrap (semi-automate)
  - executes the [CFT Bootstrap module](https://github.com/terraform-google-modules/terraform-google-bootstrap)
## Kubernetes Resource Model (KRM) blueprints
- Not part of landing zone technical best practices
- [Hosted on Github](https://github.com/GoogleCloudPlatform/blueprints)