"Each Terraform configuration has an associated [backend](https://developer.hashicorp.com/terraform/language/settings/backends/configuration) that defines how Terraform executes operations and where Terraform stores persistent data, like [state](https://developer.hashicorp.com/terraform/language/state/purpose).

The persistent data stored in the backend belongs to a workspace. The backend initially has only one workspace containing one Terraform state associated with that configuration. Some backends support multiple named workspaces, allowing multiple states to be associated with a single configuration. The configuration still has only one backend, but you can deploy multiple distinct instances of that configuration without configuring a new backend or changing authentication credentials." [source](https://developer.hashicorp.com/terraform/language/state/workspaces)

Terraform starts with a single, default workspace named default that you cannot delete. If you have not created a new workspace, you are using the default workspace in your Terraform working directory.

"Workspaces in the Terraform CLI refer to separate instances of [state data](https://developer.hashicorp.com/terraform/language/state) inside the same Terraform working directory." [source](https://developer.hashicorp.com/terraform/cli/workspaces)

Commands 

```
terraform workspace list
terraform workspace new <name>
terraform workspace delete <name>
terraform workspace select <name>

```

Example Code referring to workpsace types [here](https://github.com/knowlesy/terraform/blob/main/Misc/workspace/main.tf)

Workspace

![image](https://github.com/knowlesy/terraform/assets/20459678/3e826abe-0958-4b53-a00c-815f52c71fb2)


Plan

![image](https://github.com/knowlesy/terraform/assets/20459678/8b0602e6-4474-43d4-9d7a-6f9748c3ffc0)
