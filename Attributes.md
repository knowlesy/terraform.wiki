Each resource within TF has a certain set of attributes and will be specific to each provider/resource syntax. You can see the the specific of how it is constructed [here](https://developer.hashicorp.com/terraform/language/attr-as-blocks). 

Example of attributes within the documentation see [here](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine#attributes-reference)

You can also review attributes with each resource you have created when you browse the state file. (terraform.tfstate)

<img width="924" alt="image" src="https://github.com/knowlesy/terraform/assets/20459678/39802a88-d0bc-48de-ad77-0f0b2c979946">


Attributes can also be cross referenced the documentation can be found [here](https://developer.hashicorp.com/terraform/language/expressions/references#references-to-resource-attributes)

Example - Creating a Azure RG 

    # Create a Resource Group if it doesn’t exist
    resource "azurerm_resource_group" "LinuxVM" {
      name     = "my-linux-rg"
      location = "West Europe"
    }


Then referencing that when creating a Virtual Network

    # Create a Virtual Network
    resource "azurerm_virtual_network" "LinuxVM" {
      name                = "my-linux-vnet"
      location            = azurerm_resource_group.LinuxVM.location
      resource_group_name = azurerm_resource_group.LinuxVM.name
      address_space       = ["10.0.0.0/16"]} 

Note the cross referenced attribute `location` and `resource_group_name`

Reminder that when referencing resources that may require to exist prior before another resource [depends_on](https://developer.hashicorp.com/terraform/language/meta-arguments/depends_on) code should be considered.   

Formatting for cross referencing `<RESOURCE TYPE>.<NAME>.<ATTRIBUTE>`

### String Interpolation 

String literals are the most complex kind of literal expression in Terraform, and also the most commonly used.

Terraform supports both a quoted syntax and a "heredoc" syntax for strings. Both of these syntaxes support template sequences for interpolating values and manipulating text. ([source](https://developer.hashicorp.com/terraform/language/expressions/strings))

**example**


    resource "aws_eip" "pip" {
       vpc      = true
    }

    resource "aws_security_group" "tcp" {
      name        = "tcp-443"


      ingress {
        from_port         = 443
        ip_protocol       = "tcp"
        to_port           = 443
        cidr_blocks = ["${aws_eip.pip.public_ip}/32"]
      }
    }

### Outputs

Output values make information about your infrastructure available on the command line, and can expose information for other Terraform configurations to use. Output values are similar to return values in programming languages. more [here](https://developer.hashicorp.com/terraform/language/values/outputs)

Example

    output "api_base_url" {
      value = "https://${aws_instance.example.private_dns}:8433/"
    }

Examples of dealing with sensitive outputs [here](https://github.com/knowlesy/terraform/blob/main/Outputs/sensitive_info/main.tf)

