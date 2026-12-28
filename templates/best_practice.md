# 部署{场景简述}

（H1 必须以「部署」开头，且不以「最佳实践」结尾。正确：`# 部署基础实例`、`# 部署黑白名单`；错误：`# AAD黑白名单最佳实践`。H1 不要重复堆砌服务名称。）

## 应用场景

{结合华为云产品说明与本实践目标，用 2～4 句说明场景。第二段起句用「本最佳实践将介绍如何使用Terraform…」。}

弹性云服务器（Elastic Cloud Server，ECS）是由CPU、内存、操作系统、云硬盘组成的基础计算组件。弹性云服务器创建成功后，您就可以像使用自己的本地PC或物理服务器一样，在云上使用弹性云服务器。

本最佳实践将介绍如何使用Terraform自动化部署一个基础的ECS实例，包括VPC、子网和安全组的创建。

## 相关资源/数据源

（H2 固定为「相关资源/数据源」，不要改成「相关资源」或「相关数据源」。按源码实际情况三选一：同时有资源和数据源时，导语写「本最佳实践涉及以下主要资源和数据源：」；无 data source 时，导语改为「本最佳实践涉及以下主要资源：」，并删除「### 数据源」整节；仅有 data source、没有 resource 时，导语改为「本最佳实践涉及以下主要数据源：」，并删除「### 资源」整节。）

本最佳实践涉及以下主要资源和数据源：

### 数据源

- [可用区列表查询数据源（data.huaweicloud_availability_zones）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/availability_zones)
- [ECS规格列表查询数据源（data.huaweicloud_compute_flavors）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/compute_flavors)
- [IMS镜像列表查询数据源（data.huaweicloud_images_images）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/images_images)

（数据源显示名必须带 `data.` 前缀，例如 `data.huaweicloud_availability_zones`。数据源排序与对应参考脚本保持一致。）

### 资源

- [VPC资源（huaweicloud_vpc）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc)
- [VPC子网资源（huaweicloud_vpc_subnet）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc_subnet)
- [安全组资源（huaweicloud_networking_secgroup）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/networking_secgroup)
- [ECS实例资源（huaweicloud_compute_instance）](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/compute_instance)

（资源显示名使用 `huaweicloud_xxx`，不要加 `data.` 前缀。）

### 资源/数据源依赖关系

```
data.huaweicloud_availability_zones
    └── data.huaweicloud_compute_flavors
        └── data.huaweicloud_images_images
            └── huaweicloud_compute_instance

huaweicloud_vpc
    └── huaweicloud_vpc_subnet
        └── huaweicloud_compute_instance

huaweicloud_networking_secgroup
    └── huaweicloud_compute_instance
```

（依赖关系块须包含本实践全部数据源和资源。无显式或隐式依赖时，不要虚构依赖边。）

## 操作步骤

### 1. 脚本准备

在指定工作空间中准备好用于编写当前最佳实践脚本的TF文件（如main.tf），确保其中（也可以是其他同级目录下的TF文件）包含部署资源所需的provider版本声明和华为云鉴权信息。
配置介绍参考[部署华为云资源前的准备工作](../../introductions/prepare_before_deploy.md)一文中的介绍。

（服务级实践使用 `../../introductions/prepare_before_deploy.md`；含中间目录的实践，如 `dms/kafka/`、`dms/rabbitmq/`、`dms/rocketmq/`、`workspace/desktop/`，使用 `../../../introductions/prepare_before_deploy.md`。）

### 2. 通过数据源查询ECS实例资源创建所需的可用区

在TF文件（如main.tf）中添加以下脚本以告知Terraform进行一次数据源查询，其查询结果用于创建ECS实例：

```hcl
# 获取指定region（region参数缺省时默认继承当前provider块中所指定的region）下所有的可用区信息，用于创建ECS实例
data "huaweicloud_availability_zones" "test" {}
```

**参数说明**：

该数据源无需额外参数，默认查询当前region下所有可用的可用区信息。

### 3. 创建ECS实例

在TF文件（如main.tf）中添加以下脚本以告知Terraform创建ECS实例资源：

```hcl
variable "instance_name" {
  description = "ECS实例的名称"
  type        = string
}

# 在指定region（region参数缺省时默认继承当前provider块中所指定的region）下创建ECS实例资源
resource "huaweicloud_compute_instance" "test" {
  name              = var.instance_name
  availability_zone = data.huaweicloud_availability_zones.test.names[0]
  flavor_id         = try(data.huaweicloud_compute_flavors.test.flavors[0].id, "")
  image_id          = try(data.huaweicloud_images_images.test.images[0].id, "")
}
```

（未声明 `region` 时，每一处注释都必须使用完整缺省继承句：`region参数缺省时默认继承当前provider块中所指定的region`。同一 `variable "name"` 全文只声明一次；后续步骤只引用 `var.xxx`。）

**参数说明**：

- **name**：ECS实例的名称，通过引用输入变量instance_name进行赋值
- **availability_zone**：ECS实例所在的可用区，根据可用区列表查询数据源（data.huaweicloud_availability_zones）的返回结果进行赋值
- **flavor_id**：ECS实例所使用规格的ID，根据ECS规格列表查询数据源（data.huaweicloud_compute_flavors）的返回结果进行赋值
- **image_id**：ECS实例所使用镜像的ID，根据IMS镜像列表查询数据源（data.huaweicloud_images_images）的返回结果进行赋值

### 4. 预设资源部署所需的入参（可选）

（标题中的「（可选）」不可省略。）

本实践中，部分资源、数据源使用了输入变量对配置内容进行赋值，这些输入参数在后续部署时需要手工输入。
同时，Terraform提供了通过`tfvars`文件预设这些配置的方法，可以避免每次执行时重复输入。

在工作目录下创建`terraform.tfvars`文件，示例内容如下：

```hcl
# 根据脚本变量填写；敏感信息使用占位符
vpc_name      = "example-vpc"
subnet_name   = "example-subnet"
instance_name = "example-instance"
```

**使用方法**：

1. 将上述内容保存为工作目录下的`terraform.tfvars`文件（该文件名可使用户在执行terraform命令时自动导入该`tfvars`文件中的内容，其他命名则需要在tfvars前补充`.auto`定义，如`variables.auto.tfvars`）
2. 根据实际需要修改参数值
3. 执行`terraform plan`或`terraform apply`时，Terraform会自动读取该文件中的变量值

除了使用`terraform.tfvars`文件外，还可以通过以下方式设置变量值：

1. 命令行参数：`terraform apply -var="vpc_name=my-vpc" -var="subnet_name=my-subnet"`
2. 环境变量：`export TF_VAR_vpc_name=my-vpc`
3. 自定义命名的变量文件：`terraform apply -var-file="custom.tfvars"`

> 注意：如果同一个变量通过多种方式进行设置，Terraform会按照以下优先级使用变量值：命令行参数 > 变量文件 > 环境变量 > 默认值。

### 5. 初始化并应用Terraform配置

完成以上脚本配置后，执行以下步骤来创建资源：

1. 运行 `terraform init` 初始化环境
2. 运行 `terraform plan` 查看资源创建计划
3. 确认资源计划无误后，运行 `terraform apply` 开始创建ECS实例
4. 运行 `terraform show` 查看已创建的ECS实例

## 参考信息

- [华为云ECS产品文档](https://support.huaweicloud.com/ecs/index.html)
- [华为云Provider文档](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [ECS基础实例最佳实践源码参考](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/ecs/basic)

（源码锚文本必须含服务名，格式为 `{服务名}{场景}最佳实践源码参考`，例如 `ECS基础实例最佳实践源码参考`、`Anti-DDoS基础防护最佳实践源码参考`、`DMS Kafka实例配置最佳实践源码参考`。源码 URL 指向真实 `examples/` 路径。）
