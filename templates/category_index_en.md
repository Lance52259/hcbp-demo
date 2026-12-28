# Introduction

## What is {ServiceName}

{Two to three paragraphs of product introduction aligned with Huawei Cloud Supports docs and docs/en-us/best-practices/anti-ddos/index.md. Do not compress into a single sentence.}

Anti-DDoS (Anti-Distributed Denial of Service) is a distributed denial-of-service attack protection service provided by Huawei Cloud, which can effectively protect public IPs from DDoS attacks and ensure stable business operations. Anti-DDoS Basic Protection provides free DDoS attack protection for Huawei Cloud users. When a DDoS attack is detected, the system automatically starts traffic cleaning, filters attack traffic, and forwards only normal traffic to the origin server.

Anti-DDoS Basic Protection supports protection against common attack types such as SYN Flood and UDP Flood, and provides attack alarms and protection statistics to help users understand the attack situation of their services in time.

## Best Practices Overview

This section provides best practice examples for using Terraform to automatically deploy and manage Huawei Cloud Anti-DDoS, helping you understand how to efficiently manage cloud Anti-DDoS protection resources using Infrastructure as Code (IaC).

Through the best practices in this section, you can learn the main deployment processes for Anti-DDoS protection resources. These best practices will help you quickly get started with automated Anti-DDoS deployment and lay a solid foundation for subsequent Anti-DDoS management and operation work.

## Best Practices List

This section contains the following best practices:

* [Deploy Basic Protection](basic.md) - Introduces how to use Terraform to automatically deploy Anti-DDoS Basic Protection, including Elastic IP and protection configuration.

(New category pages must use `## Best Practices Overview`, `## Best Practices List`, and `## Reference Materials`. Do not write `Best Practice List`, `Best Practice Overview`, `References`, or `Reference Information`. List titles must match the body H1 and start with `Deploy`. One-sentence descriptions use product language only; do not include `huaweicloud_` or `data.`. Nested practices keep the middle directory in the link, e.g. `kafka/instance_configuration.md`. Order the list by English H1 alphabetically, case-insensitive. Do not sort by `{practice}.md` filename. Keep Introduction/`index.md` out of this list. When a service has sub-products, use `###` groups named after the sub-product, e.g. `### Kafka Best Practices`; keep existing groups and insert new items into the matching group.)

## Reference Materials

- [Huawei Cloud Anti-DDoS Product Documentation](https://support.huaweicloud.com/antiddos/index.html)
- [Terraform Official Documentation](https://www.terraform.io/docs/index.html)

(The second reference is always Terraform Official Documentation, not Provider documentation.)
