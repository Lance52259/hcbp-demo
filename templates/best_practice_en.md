# Deploy {Scene}

(H1 must start with `Deploy`. Correct: `# Deploy Basic Instance`, `# Deploy Black/White Lists`. Wrong: `# AAD Black/White Lists`. Do not repeat the service name in the H1.)

## Application Scenario

{Describe the scenario in 2 to 4 sentences using Huawei Cloud product context and this practice goal. The second paragraph should start with `This best practice will introduce how to use Terraform…`. Translate from the Chinese body; do not invent resources, parameters, or steps that are absent from the Chinese document.}

An Elastic Cloud Server (ECS) is a basic computing component that consists of CPUs, memory, OS, and EVS disks. After an ECS is created, you can use it like your local PC or physical server.

This best practice will introduce how to use Terraform to automatically deploy a basic ECS instance, including the creation of a VPC, subnet, and security group.

## Related Resources/Data Sources

(H2 is fixed as `Related Resources/Data Sources`. Do not rename it to `Related Resources`, `Related Data Sources`, or `Related Resources and Data Sources`. Choose one of three lead-ins from the source: when both resources and data sources exist, use `This best practice involves the following main resources and data sources:`; when there is no data source, use `This best practice involves the following main resources:` and delete the `### Data Sources` section; when there are only data sources and no resources, use `This best practice involves the following main data sources:` and delete the `### Resources` section. Do not shorten the lead-in to `main data source`.)

This best practice involves the following main resources and data sources:

### Data Sources

- [Availability Zones Query Data Source (data.huaweicloud_availability_zones)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/availability_zones)
- [ECS Flavors Query Data Source (data.huaweicloud_compute_flavors)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/compute_flavors)
- [IMS Images Query Data Source (data.huaweicloud_images_images)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/data-sources/images_images)

(Data source display names must include the `data.` prefix, for example `data.huaweicloud_availability_zones`.)

### Resources

- [VPC Resource (huaweicloud_vpc)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc)
- [VPC Subnet Resource (huaweicloud_vpc_subnet)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/vpc_subnet)
- [Security Group Resource (huaweicloud_networking_secgroup)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/networking_secgroup)
- [ECS Instance Resource (huaweicloud_compute_instance)](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs/resources/compute_instance)

(Resource display names use `huaweicloud_xxx` and must not include the `data.` prefix.)

### Resource/Data Source Dependencies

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

## Operation Steps

### 1. Script Preparation

Prepare the TF file (e.g., main.tf) in the specified workspace for writing the current best practice script, ensuring that it (or other TF files in the same directory) contains the provider version declaration and Huawei Cloud authentication information required for deploying resources.
Refer to the [Preparation Before Deploying Huawei Cloud Resources](../../introductions/prepare_before_deploy.md) document for configuration introduction.

(Service-level practices use `../../introductions/prepare_before_deploy.md`; nested practices such as `dms/kafka/`, `dms/rabbitmq/`, `dms/rocketmq/`, or `workspace/desktop/` use `../../../introductions/prepare_before_deploy.md`.)

### 2. Query Availability Zones Required for ECS Instance Resource Creation Through Data Source

Add the following script to the TF file (e.g., main.tf) to instruct Terraform to perform a data source query. The query results are used to create ECS instances:

```hcl
# Get all availability zone information under the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block), used to create ECS instances
data "huaweicloud_availability_zones" "test" {}
```

**Parameter Description**:

This data source requires no additional parameters and queries all available availability zone information in the current region by default.

### 3. Create an ECS Instance

Add the following script to the TF file (e.g., main.tf) to instruct Terraform to create an ECS instance resource:

```hcl
variable "instance_name" {
  description = "The name of the ECS instance"
  type        = string
}

# Create an ECS instance resource under the specified region (if the region parameter is omitted, it inherits the region specified in the current provider block)
resource "huaweicloud_compute_instance" "test" {
  name              = var.instance_name
  availability_zone = data.huaweicloud_availability_zones.test.names[0]
  flavor_id         = try(data.huaweicloud_compute_flavors.test.flavors[0].id, "")
  image_id          = try(data.huaweicloud_images_images.test.images[0].id, "")
}
```

(If `region` is omitted, every such block must use the full inheritance sentence: `if the region parameter is omitted, it inherits the region specified in the current provider block`. Do not use `defaults to the region specified`, `defaults to inheriting`, or `inherits the region from`. Declare a variable only when it is first introduced; later steps only reference `var.xxx`.)

**Parameter Description**:

- **name**: The name of the ECS instance, assigned by referencing the input variable instance_name
- **availability_zone**: The availability zone of the ECS instance, assigned from the availability zones query data source (data.huaweicloud_availability_zones)
- **flavor_id**: The flavor ID used by the ECS instance, assigned from the ECS flavors query data source (data.huaweicloud_compute_flavors)
- **image_id**: The image ID used by the ECS instance, assigned from the IMS images query data source (data.huaweicloud_images_images)

### 4. Preset Input Parameters Required for Resource Deployment (Optional)

(`Required` and `(Optional)` are both mandatory in this title. The steps heading is `## Operation Steps`, not `## Implementation Steps`.)

In this practice, some resources and data sources use input variables for assignment, and these input parameters need to be entered manually during later deployment.
Terraform also supports presetting these configurations through a `tfvars` file, which avoids repeated input on each run.

Create a `terraform.tfvars` file in the working directory. Example content:

```hcl
# Fill in values from script variables; use placeholders for sensitive information
vpc_name      = "example-vpc"
subnet_name   = "example-subnet"
instance_name = "example-instance"
```

**Usage**:

1. Save the content above as `terraform.tfvars` in the working directory (this file name lets Terraform automatically import the `tfvars` file; other names need `.auto` before `tfvars`, such as `variables.auto.tfvars`)
2. Modify parameter values as needed
3. When you run `terraform plan` or `terraform apply`, Terraform automatically reads the variable values from this file

In addition to `terraform.tfvars`, you can also set variable values in these ways:

1. Command-line arguments: `terraform apply -var="vpc_name=my-vpc" -var="subnet_name=my-subnet"`
2. Environment variables: `export TF_VAR_vpc_name=my-vpc`
3. A custom-named variable file: `terraform apply -var-file="custom.tfvars"`

> Note: If the same variable is set in multiple ways, Terraform uses this priority: command-line arguments > variable files > environment variables > default values.

### 5. Initialize and Apply Terraform Configuration

After the script configuration is complete, perform the following steps to create resources:

1. Run `terraform init` to initialize the environment
2. Run `terraform plan` to view the resource creation plan
3. After confirming the resource plan is correct, run `terraform apply` to start creating the ECS instance
4. Run `terraform show` to view the created ECS instance

## Reference Information

- [Huawei Cloud ECS Product Documentation](https://support.huaweicloud.com/ecs/index.html)
- [Huawei Cloud Provider Documentation](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)
- [Best Practice Source Code Reference For ECS Basic Instance](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples/ecs/basic)

(The source-code anchor must be `Best Practice Source Code Reference For {ServiceName} {PracticeObject}`, for example `Best Practice Source Code Reference For ECS Basic Instance` or `Best Practice Source Code Reference For DMS Kafka Instance Configuration`. Include the service name and do not include `Deploy`.)
