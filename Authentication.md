* AWS
 > * https://banhawy.medium.com/3-ways-to-configure-terraform-to-use-your-aws-account-fb00a08ded5 
* Azure
> * https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/azure_cli


Shared config files is an option however it may be provider specific see the [AWS example](https://registry.terraform.io/providers/hashicorp/awscc/latest/docs#shared-configuration-and-credentials-files)  Note you can also utilise standardised folders within a runner / your machine to minimise code within your provider config and ensure every user has it in a standard location. 

AWS Example again 

he default locations are $HOME/.aws/config and $HOME/.aws/credentials on Linux and macOS, or "%USERPROFILE%\.aws\config" and "%USERPROFILE%\.aws\credentials" on Windows.

Note Azure uses [environment variables](https://registry.terraform.io/providers/hashicorp/azurerm/latest/docs/guides/service_principal_client_secret#configuring-the-service-principal-in-terraform)