### State
"A backend defines where Terraform stores its [state](https://developer.hashicorp.com/terraform/language/state) data files.

Terraform uses persisted state data to keep track of the resources it manages. Most non-trivial Terraform configurations either [integrate with Terraform Cloud](https://developer.hashicorp.com/terraform/language/settings/terraform-cloud) or use a backend to store state remotely. This lets multiple people access the state data and work together on that collection of infrastructure resources.

Despite the state being stored remotely, all Terraform commands such as terraform console, the terraform state operations, terraform taint, and more will continue to work as if the state was local." [source](https://developer.hashicorp.com/terraform/language/state/backends)

### Locking

Beaware of state locks 

"If supported by your [backend](https://developer.hashicorp.com/terraform/language/settings/backends/configuration), Terraform will lock your state for all operations that could write state. This prevents others from acquiring the lock and potentially corrupting your state." [source](https://developer.hashicorp.com/terraform/language/state/locking)

<img width="610" alt="image" src="https://github.com/knowlesy/terraform/assets/20459678/992277e1-0fba-4da8-8012-2d7fdf525ead">

Testing state lock tf [here](https://github.com/knowlesy/terraform/blob/main/Misc/Sleep/main.tf)

NOTE: You may need to relese the state lock either utilising the [`force-unlock`](https://developer.hashicorp.com/terraform/cli/commands/force-unlock) command or manually by going to where the state is stored. 

### Remote state

This page describes how to configure a backend by adding the [`backend ` block](https://developer.hashicorp.com/terraform/language/settings/backends/configuration#using-a-backend-block) to your configuration." [Source](https://developer.hashicorp.com/terraform/language/settings/backends/configuration)

"Backends are responsible for storing state and providing an API for [state locking](https://developer.hashicorp.com/terraform/language/state/locking). State locking is optional.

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

### state commands

"The terraform state command is used for advanced state management. As your Terraform usage becomes more advanced, there are some cases where you may need to modify the [Terraform state](https://developer.hashicorp.com/terraform/language/state)."

`terraform state`

sub commands

* [show](https://developer.hashicorp.com/terraform/cli/commands/state/show) - used to show the attributes of a single resource in the [Terraform state](https://developer.hashicorp.com/terraform/language/state).
* [list](https://developer.hashicorp.com/terraform/cli/commands/state/list) - used to list resources within a [Terraform state](https://developer.hashicorp.com/terraform/language/state).
* [mv](https://developer.hashicorp.com/terraform/cli/commands/state/mv) -  where you wish to retain an existing remote object but track it as a different resource instance address in Terraform.
* [pull](https://developer.hashicorp.com/terraform/cli/commands/state/pull) - used to manually download and output the state from [remote state](https://developer.hashicorp.com/terraform/language/state/remote).
* [push](https://developer.hashicorp.com/terraform/cli/commands/state/push) - The terraform state push command is used to manually upload a local state file to [remote state](https://developer.hashicorp.com/terraform/language/state/remote). typically used if your manually editing your state
* [rm](https://developer.hashicorp.com/terraform/cli/commands/state/rm) -  used to remove a binding to an existing remote object without first destroying it, which will effectively make Terraform "forget" the object while it continues to exist in the remote system.
* [backup](https://developer.hashicorp.com/terraform/cli/commands/state#backups) - All terraform state subcommands that modify the state write backup files. The path of these backup file can be controlled with -backup.

### datasource

"The terraform_remote_state data source uses the latest state snapshot from a specified state backend to retrieve the root module output values from some other Terraform configuration." [source](https://developer.hashicorp.com/terraform/language/state/remote-state-data)

Example use for referencing a seperate state to influce creation of another resource 

```
# Terraform >= 0.12
resource "aws_instance" "foo" {
  # ...
  subnet_id = data.terraform_remote_state.vpc.outputs.subnet_id
}
```
