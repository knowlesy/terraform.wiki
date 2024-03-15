### [List of Providers](https://registry.terraform.io/browse/providers)

### [Explanation of Providers](https://developer.hashicorp.com/terraform/language/providers)

"_Terraform relies on plugins called providers to interact with cloud providers, SaaS providers, and other APIs._

_Terraform configurations must declare which providers they require so that Terraform can install and use them. Additionally, some providers require configuration (like endpoint URLs or cloud regions) before they can be used._"

"_Each provider adds a set of [resource types](https://developer.hashicorp.com/terraform/language/resources) and/or [data sources](https://developer.hashicorp.com/terraform/language/data-sources) that Terraform can manage._"

### [Utilising Providers](https://developer.hashicorp.com/terraform/language/providers#how-to-use-providers  )

To use resources from a given provider, you need to include some information about it in your configuration. See the following pages for details:

[Provider Requirements](https://developer.hashicorp.com/terraform/language/providers/requirements) documents how to declare providers so Terraform can install them.

[Provider Configuration](https://developer.hashicorp.com/terraform/language/providers/configuration) documents how to configure settings for providers.

[Dependency Lock File](https://developer.hashicorp.com/terraform/language/files/dependency-lock) documents an additional HCL file that can be included with a configuration, which tells Terraform to always use a specific set of provider versions.

### [Types of Providers](https://developer.hashicorp.com/terraform/language/providers#how-to-find-providers)


Tier | Description | Namespace
-- | -- | --
Official | Official providers are owned and maintained by HashiCorp | hashicorp
Partner | Partner providers are written, maintained, validated and published by third-party companies against their own APIs. To earn a partner provider badge the partner must participate in the HashiCorp Technology Partner Program. | Third-party organization, e.g. mongodb/mongodbatlas
Community | Community providers are published to the Terraform Registry by individual maintainers, groups of maintainers, or other members of the Terraform community. | Maintainer’s individual or organization account, e.g. DeviaVir/gsuite
Archived | Archived Providers are Official or Partner Providers that are no longer maintained by HashiCorp or the community. This may occur if an API is deprecated or interest was low. | hashicorp or third-party

Tier	Description	Namespace
Official
Official providers are owned and maintained by HashiCorp	hashicorp
Partner
Partner providers are written, maintained, validated and published by third-party companies against their own APIs. To earn a partner provider badge the partner must participate in the [HashiCorp Technology Partner Program](https://www.hashicorp.com/ecosystem/become-a-partner/).	Third-party organization, e.g. mongodb/mongodbatlas
Community
Community providers are published to the Terraform Registry by individual maintainers, groups of maintainers, or other members of the Terraform community.	Maintainer’s individual or organization account, e.g. DeviaVir/gsuite
Archived
Archived Providers are Official or Partner Providers that are no longer maintained by HashiCorp or the community. This may occur if an API is deprecated or interest was low.	hashicorp or third-party