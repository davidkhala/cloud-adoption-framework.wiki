[CAF white-paper](https://services.google.com/fh/files/misc/google_cloud_adoption_framework_whitepaper.pdf)

Cloud Maturity Scale
![image](https://user-images.githubusercontent.com/7227589/209492878-66bb1704-cb48-4648-9dc6-5559439c5cac.png)

4 themes(realms)： 
- Learn
- Lead
  - The extent to which IT teams are supported by a mandate from leadership to 
migrate to cloud, and the degree to which the teams themselves are cross-functional, 
collaborative, and self-motivated.
- Scale
- Secure


## Tactical phase
- Individual workloads are in place
- Quick wins

Focus
- Reducing the cost of discrete systems
- getting to the cloud with minimal disruption

Boundary
- no coherent plan encompassing all of workloads with a strategy for building out to the future.
- no provision for scale. 
## Strategic phase
- A broader vision governs individual workloads
- begin to embrace change
Focus
- IT teams are increasing the value of harnessing the cloud for your business operations
- designed and developed with an eye to future needs and scale

## Transformational phase
- cloud operations functioning smoothly
- Your people and processes are being transformed
- Existing data is transparently shared. New data is collected and analyzed.
- The predictive and prescriptive analytics of machine learning applied.

Focus
- integrating the data and insights garnered from working now in the cloud
- Transform IT from a cost center to a partner to the business.

# [Landing Zone](https://cloud.google.com/architecture/landing-zones)
Pre-requisite
- complete the foundational setup for your organization. It includes [creating an organization resource](https://cloud.google.com/resource-manager/docs/creating-managing-organization) and [creating a billing account](https://cloud.google.com/billing/docs/how-to/manage-billing-account)


# [GCP blueprints](https://cloud.google.com/anthos-config-management/docs/concepts/blueprints)
A blueprint is a package of deployable, reusable configuration and policy that implements and documents a specific opinionated solution.

- GCP provides blueprints for either Kubernetes or Terraform.

## [Cloud Foundation Toolkit (CFT)](https://github.com/davidkhala/cloud-adoption-framework/blob/main/gcp/CFT.md)

- Part of landing zone technical best practices

### Security Foundation Terraform blueprint 
It consists of step [0](https://github.com/davidkhala/cloud-adoption-framework/edit/main/gcp/CFT.md#0-bootstrap) and [1](https://github.com/davidkhala/cloud-adoption-framework/edit/main/gcp/CFT.md#1-org) of Cloud Foundation Toolkit

## Kubernetes Resource Model (KRM) blueprints
- Not part of landing zone technical best practices
- [Hosted on Github](https://github.com/GoogleCloudPlatform/blueprints)

