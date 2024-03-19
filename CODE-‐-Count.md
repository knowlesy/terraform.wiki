Terraform has the ability to deploy multiple of the same thing, to save on code for say 3 x vms you can utilise the likes of the count block ([source](https://developer.hashicorp.com/terraform/language/meta-arguments/count))

The official blurb states 

By default, a [resource block](https://developer.hashicorp.com/terraform/language/resources/syntax) configures one real infrastructure object. (Similarly, a [module block](https://developer.hashicorp.com/terraform/language/modules/syntax) includes a child module's contents into the configuration one time.) However, sometimes you want to manage several similar objects (like a fixed pool of compute instances) without writing a separate block for each one. Terraform has two ways to do this: count and [for_each](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each).

Examples 

![image](https://github.com/knowlesy/terraform/assets/20459678/5ee49e42-9398-4f51-8460-39f6955d4297)


![image](https://github.com/knowlesy/terraform/assets/20459678/62d1058b-8411-4566-bcd1-f478b004ed27)
