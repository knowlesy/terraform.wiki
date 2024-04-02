### Basics

Input variables let you customize aspects of Terraform modules without altering the module's own source code. This functionality allows you to share modules across different Terraform configurations, making your module composable and reusable. (more [here](https://developer.hashicorp.com/terraform/language/values/variables))

Example 

    variable "user_information" {
      type = string
      default = "John Doe"
    }


    resource "some_resource" "a" {
      name    = var.user_information.name
    }


### TFVARS 

Terraform allows you to define variable files called *.tfvars to create a reusable file for all the variables for a project. 

To set lots of variables, it is more convenient to specify their values in a variable definitions file (with a filename ending in either .tfvars or .tfvars.json) and then specify that file on the command line with `-var-file`

Commandline example

    terraform apply -var-file="testing.tfvars"

 More information from hashicorp [here](https://developer.hashicorp.com/terraform/language/values/variables#variable-definitions-tfvars-files)

File Structure for referencing the tfvars file 

1. main.tf 
2. variables.tf
3. terraform.tfvars

Description

* Main Config file (main.tf)
* Variable definition (string/list variables etc) (variables.tf)
* Variable values (terraform.tfvars)

your terraform.tfvars can be named different for example if you have a typical DEV/UAT/PROD environment you could have 3 sets of `.tfvars` files dev.tfvars/uat.tfvars etc ..... (Note when using a different named file to terraform.tfvars the file needs explicitly referenced as per the command line example above) 

### No Variable defined 

If you specify a variable without a value you will be prompted however if your passing this in as part of the plan via tyhe cli you will ALSO have to do this as part of the apply. 

### Variable locations 

1. variables.tf
1. terraform.tfvars 
1. [command line](https://github.com/knowlesy/terraform/wiki/Commands#variables)
1. Environment Variables 

Order of precedence (first is overuled by the second and so on) 

![image](https://github.com/knowlesy/terraform/assets/20459678/86f043f5-9c46-4425-b247-d300c589c715)
[source](https://developer.hashicorp.com/terraform/language/values/variables#variable-definition-precedence)

### Encironment Variables 

Environment variables can be utilised from wheverve terraform cli is ran, these can be on windows / mac / linux for when a user rexecutes terraform or say a azure devops pipeline. 

Existing terraform environment variables [here](https://developer.hashicorp.com/terraform/cli/config/environment-variables)

to use environment variables you can vist the following sites for more information [here](https://medium.com/codex/how-to-use-environment-variables-on-terraform-f2ab6f95f82d) and [here](https://builtin.com/software-engineering-perspectives/terraform-environment-variables)

TF Documentation on Environment variables is [here](https://developer.hashicorp.com/terraform/language/values/variables#environment-variables)

Terraform searches the environment of its own process for environment variables named TF_VAR_ followed by the name of a declared variable.

This can be useful when running Terraform in automation, or when running a sequence of Terraform commands in succession with the same variables.

On Windows Power Toys for environment variables is a good soloution to manage different sets of environments within terraform. [link](https://learn.microsoft.com/en-us/windows/powertoys/environment-variables)


### Variable Types 

The type argument in a variable block allows you to restrict the [type of value](https://developer.hashicorp.com/terraform/language/expressions/types) that will be accepted as the value for a variable. If no type constraint is set then a value of any type is accepted.

While type constraints are optional, we recommend specifying them; they can serve as helpful reminders for users of the module, and they allow Terraform to return a helpful error message if the wrong type is used.

More [here](https://developer.hashicorp.com/terraform/language/values/variables#type-constraints)

![image](https://github.com/knowlesy/terraform/assets/20459678/184d061d-7445-42f5-b333-9ef7e5dd98d0)

### [Mapped and List Type Variables](https://developer.hashicorp.com/terraform/language/values/variables#complex-typed-values) 


When variable values are provided in a variable definitions file, you can use Terraform's usual syntax for [literal expressions](https://developer.hashicorp.com/terraform/language/expressions/types#literal-expressions) to assign complex-typed values, like lists and maps.

Examples of this can be found [here for maps](https://spacelift.io/blog/terraform-map-variable) and [here for lists](https://terraformguru.com/terraform-certification-using-azure-cloud/25-Input-Variables-Collection-Type-Lists/)

### SET 

as well as the set type there is the set function `toset`

```
 toset(["a", "b", "c"])
```

<img width="248" alt="image" src="https://github.com/knowlesy/terraform/assets/20459678/5ddc0688-e485-4320-b175-6a8084c7cddd">


"Explicit type conversions are rarely necessary in Terraform because it will convert types automatically where required. Use the explicit type conversion functions only to normalize types returned in module outputs." [Source](https://developer.hashicorp.com/terraform/language/functions/toset)