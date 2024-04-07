"A backend defines where Terraform stores its [state](https://developer.hashicorp.com/terraform/language/state) data files.

Terraform uses persisted state data to keep track of the resources it manages. Most non-trivial Terraform configurations either [integrate with Terraform Cloud](https://developer.hashicorp.com/terraform/language/settings/terraform-cloud) or use a backend to store state remotely. This lets multiple people access the state data and work together on that collection of infrastructure resources.

This page describes how to configure a backend by adding the [`backend ` block](https://developer.hashicorp.com/terraform/language/settings/backends/configuration#using-a-backend-block) to your configuration." [Source](https://developer.hashicorp.com/terraform/language/settings/backends/configuration)

"Backends are responsible for storing state and providing an API for [state locking](https://developer.hashicorp.com/terraform/language/state/locking). State locking is optional.

Despite the state being stored remotely, all Terraform commands such as terraform console, the terraform state operations, terraform taint, and more will continue to work as if the state was local." [source](https://developer.hashicorp.com/terraform/language/state/backends)

<img width="610" alt="image" src="https://github.com/knowlesy/terraform/assets/20459678/992277e1-0fba-4da8-8012-2d7fdf525ead">

Testing state lock tf [here](https://github.com/knowlesy/terraform/blob/main/Misc/Sleep/main.tf)

NOTE: You may need to relese the state lock either utilising the `[force-unlock](https://developer.hashicorp.com/terraform/cli/commands/force-unlock)` command or manually by going to where the state is stored. 

Example remote backends = of course there is local (list of backends and their documentation [here](https://developer.hashicorp.com/terraform/language/settings/backends/azurerm))

* S3
* Consul
* Azure Storage Account
* k8s

NOTE: whichever you choose you need to ensure that the state can be locked to ensure no conflicts whilst terraform is running / planning / executing the code 

Example backend Code 

```
terraform {
  backend "remote" {
    organization = "example_corp"

    workspaces {
      name = "my-app-prod"
    }
  }
}

```

REMIDER : always think about credentials when using this - who has access / levels of access etc .... 