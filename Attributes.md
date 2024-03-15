Each resource within TF has a certain set of attributes and will be specific to each provider/resource syntax. You can see the the specific of how it is constructed [here](https://developer.hashicorp.com/terraform/language/attr-as-blocks). 

Example of attributes within the documentation see [here](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/resources/virtual_machine#attributes-reference)

You can also review attributes with each resource you have created when you browse the state file.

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