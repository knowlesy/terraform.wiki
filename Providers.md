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

### [Configuration](https://developer.hashicorp.com/terraform/language/providers/configuration)

* Provider configurations belong in the root module of a Terraform configuration. 
* Some providers require you to configure them with endpoint URLs, cloud regions, or other settings before Terraform can use them. 

Example:

    provider "google" { 
    project = "acme-app"
    region  = "us-central1"
    }

### [Versioning ](https://developer.hashicorp.com/terraform/language/expressions/version-constraints)

Within terraform you have the ability to specify specific version of each provider 

The following operators are valid:

[=](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#) (or no operator): Allows only one exact version number. Cannot be combined with other conditions.

[!=](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#-1): Excludes an exact version number.

[>](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#-2), >=, <, <=: Comparisons against a specified version, allowing versions for which the comparison is true. "Greater-than" requests newer versions, and "less-than" requests older versions.

[~>](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#-3): Allows only the rightmost version component to increment. This format is referred to as the pessimistic constraint operator. For example, to allow new patch releases within a specific minor release, use the full version number:

[~> 1.0.4](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#1-0-4): Allows Terraform to install 1.0.5 and 1.0.10 but not 1.1.0.
[~> 1.1](https://developer.hashicorp.com/terraform/language/expressions/version-constraints#1-1): Allows Terraform to install 1.2 and 1.10 but not 2.0.


### multiple providers 

"You can optionally define multiple configurations for the same provider, and select which one to use on a per-resource or per-module basis. The primary reason for this is to support multiple regions for a cloud platform; other examples include targeting multiple Docker hosts, multiple Consul hosts, etc." [source](https://developer.hashicorp.com/terraform/language/providers/configuration#alias-multiple-provider-configurations)

Example 

```
provider "aws" {
  region                      = "us-east-1"
  alias                       = "test1"
}
provider "aws" {
  region                      = "us-east-2"
  alias                       = "test2"
}
resource "aws_instance" "myec2-1" {
  ami           = "ami-00c39f71452c08778"
  instance_type = "t2.micro"
  provider      = aws.test1
}
resource "aws_instance" "myec2-2" {
  ami           = "ami-00c39f71452c08778"
  instance_type = "t2.micro"
  provider      = aws.test2
}

```

[full example](https://github.com/knowlesy/terraform/blob/main/Misc/multiple_providers/main.tf)

An alternative way to store secrets for multiple providers is [here](https://github.com/knowlesy/terraform/tree/main/Misc/credentials)