# Introduction

## What is Virtual Private Cloud (VPC)

Virtual Private Cloud (VPC) allows you to provision logically isolated virtual private networks for cloud resources, such as cloud servers, containers, and databases. You can create subnets, security groups, network ACLs, route tables, and more to manage cloud resources flexibly. You can also use EIPs to connect cloud resources in VPCs to the Internet, and use Direct Connect and VPN to connect on-premises data centers to VPCs to build a hybrid cloud network.

A VPC is a logically isolated virtual private network on the cloud. You can define a CIDR block for each VPC and create one or more subnets in the VPC. You can also configure VPC route tables to control where traffic is directed. VPCs are logically isolated from each other, but subnets in a VPC can communicate with each other by default. Instances, such as cloud servers, containers, and databases, must be deployed in subnets. Private IP addresses are then assigned to your instances from the subnets where they are running. Security groups protect instances, and network ACLs protect associated subnets. The VPC service uses network virtualization technologies, such as link redundancy, distributed gateway clusters, and multi-AZ deployment, to ensure network security, stability, and availability.

## Best Practices Overview

This section provides best practice examples for using Terraform to automatically deploy and manage Huawei Cloud VPC, helping you understand how to efficiently manage cloud network resources using Infrastructure as Code (IaC).

Through the best practices in this section, you can learn the main deployment processes for network resources. These best practices will help you quickly get started with automated VPC deployment and lay a solid foundation for subsequent VPC management and operation work.

## Best Practices List

This section contains the following best practices:

* [Deploy Basic Network](basic.md) - Introduces how to use Terraform to automatically deploy basic VPC and subnets.
* [Deploy Peering Connection](peering.md) - Introduces how to use Terraform to automatically deploy two VPCs and their subnets, and establish VPC Peering connections and routes.
* [Deploy Security Group](security_group.md) - Introduces how to use Terraform to automatically deploy security groups and their rule configurations.
* [Deploy VIP and Associate Instance](vip_associate.md) - Introduces how to use Terraform to automatically deploy VIP associations, implementing high availability deployment.

## Reference Materials

- [Huawei Cloud VPC Product Documentation](https://support.huaweicloud.com/vpc/index.html)
- [Terraform Official Documentation](https://www.terraform.io/docs/index.html)
