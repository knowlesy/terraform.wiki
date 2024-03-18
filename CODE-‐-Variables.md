### Variables

Input variables let you customize aspects of Terraform modules without altering the module's own source code. This functionality allows you to share modules across different Terraform configurations, making your module composable and reusable. (more [here](https://developer.hashicorp.com/terraform/language/values/variables))

Example 

    variable "user_information" {
      type = string
      default = "John Doe"
    }


    resource "some_resource" "a" {
      name    = var.user_information.name
    }
