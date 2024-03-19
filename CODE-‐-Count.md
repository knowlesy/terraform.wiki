Terraform has the ability to deploy multiple of the same thing, to save on code for say 3 x vms you can utilise the likes of the count block ([source](https://developer.hashicorp.com/terraform/language/meta-arguments/count))

The official blurb states 

By default, a [resource block](https://developer.hashicorp.com/terraform/language/resources/syntax) configures one real infrastructure object. (Similarly, a [module block](https://developer.hashicorp.com/terraform/language/modules/syntax) includes a child module's contents into the configuration one time.) However, sometimes you want to manage several similar objects (like a fixed pool of compute instances) without writing a separate block for each one. Terraform has two ways to do this: count and [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each).

Examples 

![image](https://github.com/knowlesy/terraform/assets/20459678/5ee49e42-9398-4f51-8460-39f6955d4297)


![image](https://github.com/knowlesy/terraform/assets/20459678/62d1058b-8411-4566-bcd1-f478b004ed27)

Refereing to individual instances you can do the following ([source](https://developer.hashicorp.com/terraform/language/meta-arguments/count#referring-to-instances))

![image](https://github.com/knowlesy/terraform/assets/20459678/608f3f32-0b1e-4780-9bfb-faf590607811)


Note the count starts at 0 

Example - will create 5 of the below and incriment the name 

    resource "some_resource" "a" {
      name    = "name.${count.index}
      count = 5
    }


Example - will create 3 of the below and incriment the name along the variable


    variable "test"{
    type = list 
    default = ["ben", "jen", "ten"]
    }

    resource "some_resource" "a" {
      name    = var.test[count.index]
      count = 3
    }