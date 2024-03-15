List of commands 

### [initialise](https://www.terraform.io/cli/commands/init)

    terraform init 

### [format script](https://www.terraform.io/cli/commands/fmt)
    
    terraform fmt 

### [Validate](https://www.terraform.io/cli/commands/validate)

    terraform validate

### [plan](https://www.terraform.io/cli/commands/plan)

    terraform plan

### [deploy the config](https://www.terraform.io/cli/commands/apply)

    terraform apply
    terraform apply -auto-approve

### [destroy](https://developer.hashicorp.com/terraform/tutorials/aws-get-started/aws-destroy)

    terraform plan -destroy
    terraform apply -destroy
    terraform apply -destroy -auto-approve

### [variables](https://developer.hashicorp.com/terraform/language/values/variables)

    terraform plan -var-file values.tfvars
    terraform apply -var-file values.tfvars