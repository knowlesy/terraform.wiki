"By default, a [resource block](https://developer.hashicorp.com/terraform/language/resources/syntax) configures one real infrastructure object (and similarly, a [module block](https://developer.hashicorp.com/terraform/language/modules/syntax) includes a child module's contents into the configuration one time). However, sometimes you want to manage several similar objects (like a fixed pool of compute instances) without writing a separate block for each one. Terraform has two ways to do this: [count](https://developer.hashicorp.com/terraform/language/meta-arguments/count) and for_each." [source ](https://developer.hashicorp.com/terraform/language/meta-arguments/for_each)

![image](https://github.com/knowlesy/terraform/assets/20459678/1509f40a-c87b-450b-a4a3-a2ee6a6e188c)


EXAMPLE


<img width="638" alt="image" src="https://github.com/knowlesy/terraform/assets/20459678/28b002c9-6907-43aa-8c29-8a36ef6bb07f">


[example code](https://github.com/knowlesy/terraform/tree/main/Misc/for_each)