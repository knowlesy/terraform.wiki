List of commands 

### [initialise](https://www.terraform.io/cli/commands/init)

This initializes a working directory containing Terraform configuration files. This is the first command that should be run after writing a new Terraform configuration or cloning an existing one from version control. It is safe to run this command multiple times.

    terraform init 

### [format script](https://www.terraform.io/cli/commands/fmt)

This command is used to rewrite Terraform configuration files to a canonical format and style. Adhering to the TF language style conventions. 
    
    terraform fmt 

### [validate](https://www.terraform.io/cli/commands/validate)
This command validates the configuration files in a directory, referring only to the configuration and not accessing any remote services such as remote state, provider APIs, etc.

    terraform validate

### [plan](https://www.terraform.io/cli/commands/plan)

This command creates an execution plan, which lets you preview the changes that Terraform plans to make to your infrastructure. By default, when Terraform creates a plan it:

* Reads the current state of any already-existing remote objects to make sure that the Terraform state is up-to-date.
* Compares the current configuration to the prior state and noting any differences.
* Proposes a set of change actions that should, if applied, make the remote objects match the configuration.

```
terraform plan
```

Plan output file - which enables to take a copy in which you can apply at a later date of your plan to ensure only the changes shown in the plan are applied

```
terraform plan -out main.tfplan
```

### [deploy the config](https://www.terraform.io/cli/commands/apply)
This command executes the actions proposed in a Terraform plan.

    terraform apply
    terraform apply -auto-approve

Terraform apply plan - this is to apply a specific plan 

```
terraform apply main.tfplan
```
apply command runs 10 opperations in parralell by[default](https://developer.hashicorp.com/terraform/cli/commands/apply#parallelism-n)

### [destroy](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-destroy)

The commands below can destroy but you can always comment out the code to remove or "destroy" the resource/data from the desired state. 

    terraform plan -destroy
    terraform apply -destroy
    terraform apply -destroy -auto-approve

### [variable files](https://developer.hashicorp.com/terraform/language/values/variables)

Input variables let you customize aspects of Terraform modules without altering the module's own source code. This functionality allows you to share modules across different Terraform configurations, making your module composable and reusable.

    terraform plan -var-file values.tfvars
    terraform apply -var-file values.tfvars

### [variables](https://developer.hashicorp.com/terraform/cli/commands/plan#var-name-value)

if you want to pass a variable value into your TF config you can utilise the following commands.... 

    terraform plan -var 'NAME=VALUE'
    terraform apply -var 'NAME=VALUE'


### [refresh](https://developer.hashicorp.com/terraform/cli/commands/refresh)
This command reads the current settings from all managed remote objects and updates the Terraform state to match.

This won't modify your real remote objects, but it will modify the TF STATE! 

    terraform apply -refresh-only -auto-approve

### [taint / replace ](https://developer.hashicorp.com/terraform/cli/commands/taint)
"The terraform taint command informs Terraform that a particular object has become degraded or damaged. Terraform represents this by marking the object as "tainted" in the Terraform state, and Terraform will propose to replace it in the next plan you create." This could because of a faulty resource or modified manually and you want to align with the state.

Taint is now deprecated so use the "[-replace option](https://developer.hashicorp.com/terraform/cli/commands/plan#replace-address) with terraform apply to force Terraform to replace an object even though there are no configuration changes that would require it."

```
terraform apply -replace="aws_security_group.dynamicDemo"
```

### [graph](https://developer.hashicorp.com/terraform/cli/commands/graph)

"The terraform graph command produces descriptions of the relationships between objects in a Terraform configuration"

```
terraform graph -type=plan | dot -Tpng >graph.png

```
[graphviz](https://graphviz.org/download/) required fpr image conversion. [Example](https://github.com/knowlesy/terraform/blob/main/Misc/locals/graph.png)

### [output](https://developer.hashicorp.com/terraform/cli/commands/output)

"The terraform output command is used to extract the value of an output variable from the state file."

```
 terraform output 
 terraform output lb_address
```

[example](https://github.com/knowlesy/terraform/blob/main/Misc/Dates/example-outputs.png), [example2](https://github.com/knowlesy/terraform/blob/main/Misc/Dates/example-outputs2.png) , Note the state can also be used to lookup outputs 

### [refresh](https://developer.hashicorp.com/terraform/cli/commands/plan#:~:text=%2Drefresh%3Dfalse%20%2D%20Disables,the%20planning%20operation.)

"Disables the default behavior of synchronizing the Terraform state with remote objects before checking for configuration changes. This can make the planning operation faster by reducing the number of remote API requests. However, setting refresh=false causes Terraform to ignore external changes, which could result in an incomplete or incorrect plan."

```
 terraform plan -refresh=false
```
### [target](https://developer.hashicorp.com/terraform/cli/commands/plan#target-address)

" Instructs Terraform to focus its planning efforts only on resource instances which match the given address and on any objects that those instances depend on."

```
terraform plan -target=ADDRESS

```

### [state](https://developer.hashicorp.com/terraform/cli/commands/state)

The `terraform state` command is used for advanced state management. As your Terraform usage becomes more advanced, there are some cases where you may need to modify the [Terraform state](https://developer.hashicorp.com/terraform/language/state). Rather than modify the state directly, the terraform state commands can be used in many cases instead.

This command is a nested subcommand, meaning that it has further subcommands. These subcommands are listed to the left.

```
terraform state <subcommand> [options] [args]
```

More [here](https://github.com/knowlesy/terraform/wiki/Terraform-State---Backend)

### [import](https://developer.hashicorp.com/terraform/cli/import)

The `terraform import` CLI command can only import resources into the [state](https://developer.hashicorp.com/terraform/language/state). Importing via the CLI does not generate configuration. If you want to generate the accompanying configuration for imported resources, [use the import block instead](https://developer.hashicorp.com/terraform/language/import).

Before you run terraform import you must manually write a resource configuration block for the resource. The resource block describes where Terraform should map the imported object.

See more on execution [here](https://developer.hashicorp.com/terraform/cli/import/usage)

```
#TF file 
resource "aws_instance" "example" {
  # ...instance configuration...
}

#CLI execution 
terraform import aws_instance.example i-abcd1234

```

NOTE: This command locates the AWS EC2 instance with ID i-abcd1234