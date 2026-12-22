# 华为云最佳实践示例

本项目包含了一系列华为云服务的最佳实践示例，旨在帮助用户更好地使用华为云服务，解决实际业务场景中的问题。通过Terraform实现基础设施即代码（Infrastructure as Code），您可以：
- 使用代码管理云资源，实现基础设施版本控制
- 通过模板化配置，快速复制和部署环境
- 自动化资源的创建、更新和删除，提高运维效率
- 遵循最佳实践，避免常见错误和安全风险

## 使用说明

### 环境要求

- Terraform 1.9.0 或更高版本
- 华为云账号和访问密钥（AK/SK）
- 相关服务的权限和配额

### 快速开始

1. **配置华为云认证信息**

   ```bash
   export HW_ACCESS_KEY="your-ak"
   export HW_SECRET_KEY="your-sk"
   export HW_REGION_NAME="cn-north-4"
   ```

2. **克隆代码仓库**

   ```bash
   git clone https://github.com/chnsz/hcbp-demo.git
   cd hcbp-demo
   ```

3. **查看文档**

   本项目使用GitBook组织文档，您可以：
   - 直接在GitHub上浏览Markdown文档
   - 使用GitBook本地服务器查看文档
   ```bash
   npm install -g gitbook-cli
   gitbook serve
   ```

4. **运行示例**

   每个最佳实践都包含完整的操作步骤，请参考具体文档进行操作。

## 文档约定

- 所有文档均采用Markdown格式编写
- 示例代码采用Terraform HCL语言
- 配置说明包含中英文注释
- 资源命名遵循华为云最佳实践规范

## 贡献指南

本仓库中的最佳实践文档由同步流水线根据华为云官方 Provider 仓库中的 `examples` 自动生成。新增或修改最佳实践时，请向官方仓库提交源码。

1. Fork [huaweicloud/terraform-provider-huaweicloud](https://github.com/huaweicloud/terraform-provider-huaweicloud)
2. 在 [`examples`](https://github.com/huaweicloud/terraform-provider-huaweicloud/tree/master/examples) 下按 `examples/{服务}/{实践}/` 新增或修改实践目录。每个实践目录通常包含 `README.md`、`main.tf`、`variables.tf`、`providers.tf` 和 `terraform.tfvars`
3. 向官方仓库提交 Pull Request
4. 源码合入后，将由 [chnsz/gitbook-practice-synchronization](https://github.com/chnsz/gitbook-practice-synchronization) 对应的流水线自动生成对应的中英文最佳实践文档，并更新至本仓库

对本仓库已生成文档的问题或建议，请到 [GitHub Issues](https://github.com/chnsz/hcbp-demo/issues) 反馈。

## 注意事项

1. **安全性**
   - 不要在代码中硬编码敏感信息
   - 使用环境变量或配置文件管理密钥
   - 遵循最小权限原则配置IAM策略

2. **成本控制**
   - 注意及时清理不再使用的资源
   - 合理设置自动缩放策略
   - 关注资源的计费模式

3. **最佳实践**
   - 参考华为云官方文档
   - 遵循基础设施即代码（IaC）原则
   - 做好资源标签管理

## 相关资源

- [华为云官方文档](https://support.huaweicloud.com/)
- [Terraform华为云Provider](https://registry.terraform.io/providers/huaweicloud/huaweicloud/latest/docs)

## 许可证

本项目采用 [Apache 2.0 许可证](LICENSE)。

## 联系我们

如果您有任何问题或建议，请到 [GitHub Issues](https://github.com/chnsz/hcbp-demo/issues) 提交，我们将认真分析您指出的相关问题以及提出的宝贵意见。
