# tf-eks

This module provisions an Amazon Elastic Kubernetes Service (EKS) cluster upon its supporting infrastructure, and alongside supporting resources such as IAM roles, node groups, and encryption keys. It is designed to integrate seamlessly with other Terraform modules, such as a VPC module.

---

## Requirements

The following requirements are needed by this module:

- **Terraform**: >= 1.11.0
- **AWS Provider**: 5.93.0

---

## Providers

The following providers are used by this module:

- **AWS**: 5.93.0
- **Terraform**: Latest

---

## Resources

This module provisions the following resources:

- **EKS Resources**:
  - [aws_eks_cluster](https://registry.terraform.io/providers/hashicorp/aws/5.93.0/docs/resources/eks_cluster): Creates the EKS cluster.
  - [aws_eks_node_group](https://registry.terraform.io/providers/hashicorp/aws/5.93.0/docs/resources/eks_node_group): Provisions managed node groups for the EKS cluster.
- **IAM Resources**:
  - [aws_iam_role](https://registry.terraform.io/providers/hashicorp/aws/5.93.0/docs/resources/iam_role): Creates IAM roles for the EKS cluster and worker nodes.
  - [aws_iam_role_policy_attachment](https://registry.terraform.io/providers/hashicorp/aws/5.93.0/docs/resources/iam_role_policy_attachment): Attaches policies to IAM roles for cluster and node permissions.
- **KMS Resources**:
  - [aws_kms_key](https://registry.terraform.io/providers/hashicorp/aws/5.93.0/docs/resources/kms_key): Creates a KMS key for encrypting EKS secrets.
- **Data Sources**:
  - [terraform_remote_state](https://registry.terraform.io/providers/hashicorp/terraform/latest/docs/data-sources/remote_state): Fetches outputs from the VPC module.

---

## Optional Inputs

The following input variables are optional and have default values:

- **`cluster_name`**: The name of the EKS cluster.  
  *Type*: `string`  
  *Default*: `"dco-vf-eks-cluster"`

- **`org_network_ip_range`**: The Organizational CIDR block range.  
  *Type*: `list(string)`  
  *Default*:  
  ```json
  [
    "123.123.123.123/32"
  ]
  ```

- **`region`**: The AWS region to deploy the resources in.  
  *Type*: `string`  
  *Default*: `"eu-west-2"`

---

## Outputs

The following outputs are exported:

- **`eks_cluster`**: Details of the provisioned EKS cluster.

---

## Usage

For an existing EKS cluster, follow the [staged upgrade procedure](#upgrade-an-existing-cluster).

1. **Initialize Terraform**:
   ```sh
   terraform init
   ```

2. **Validate Configuration**:
   ```sh
   terraform validate
   ```

3. **Plan Deployment**:
   ```sh
   terraform plan
   ```

4. **Apply Changes**:
   ```sh
   terraform apply -auto-approve
   ```

## Upgrade an existing cluster

The module defaults to Kubernetes `1.37`. Amazon EKS upgrades an existing control
plane one minor version at a time. For a cluster on `1.35`, pass
`kubernetes_version = "1.36"` to the module in the deployment root for the first
apply. After verifying that stage, change the input to `"1.37"` and create a
fresh plan. Set `TF_VAR_kubernetes_version` instead if deploying this repository
directly as the root module. Terraform updates the control plane first, then
rolls the existing AL2023 managed node group with at most one node unavailable.
[Amazon EKS upgrade procedure](https://docs.aws.amazon.com/eks/latest/userguide/update-cluster.html)

Before each stage, check the live cluster and workload baseline from a network
that can reach the cluster endpoint. Use a `kubectl` client within one minor
version of the control plane.

```sh
aws eks list-insights --region "$region" --cluster-name "$cluster" \
  --filter "categories=UPGRADE_READINESS,kubernetesVersions=$next_version"
aws eks list-addons --region "$region" --cluster-name "$cluster"
kubectl --context "$context" get nodes -o wide
kubectl --context "$context" get deploy,sts,ds,pdb,pvc -A
kubectl --context "$context" -n kube-system get deployment/coredns \
  daemonset/aws-node daemonset/kube-proxy -o wide
helm list --kube-context "$context" -A
```

Set `region`, `cluster`, `context`, and `next_version` to the AWS region, EKS
cluster name, Kubernetes context, and next minor version. Review upgrade insight
findings and check each installed add-on against the target version with
`aws eks describe-addon-versions`. Review Helm charts, CRDs, admission and
conversion webhooks, and any autoscaler against the target version. Before the
1.36 stage, check that the nodes use containerd 2.x. Check that critical services
have ready replicas on separate nodes and can tolerate a node drain under their
disruption budgets. Verify that there is enough subnet and EC2 capacity for surge
nodes, and confirm backups for cluster configuration and persistent data.
[EKS Kubernetes release notes](https://docs.aws.amazon.com/eks/latest/userguide/kubernetes-versions-standard.html)

Run `terraform plan -out=upgrade.tfplan` in the deployment root and review it
with `terraform show upgrade.tfplan`. The upgrade plan should show in-place
updates to the control plane and managed node group. Resolve missing or stale
state, proposed replacements, and unrelated changes before applying the saved
plan with `terraform apply upgrade.tfplan`.

After each stage, verify the control plane and node group are `ACTIVE`, all nodes
are `Ready` and on the target minor, and workload readiness has returned to the
baseline. Update `kube-proxy` to the new minor through its current management
path and update CoreDNS, VPC CNI, and other add-ons if their installed versions
need it. Preserve their existing configuration and check the rollouts. Smoke-test
DNS, ingress, persistent storage, and critical applications before advancing to
the next stage. If an eviction or readiness check fails, pause at the current
stage and resolve it before continuing.
[EKS networking add-ons](https://docs.aws.amazon.com/eks/latest/userguide/eks-networking-add-ons.html)

---

## Deployment branch tag

Set `source_branch` to record the branch of the configuration being applied in the
`GitBranch` AWS resource tag. The tag is added to the EKS cluster, managed node
group, cluster and node IAM roles, and KMS key, alongside the common resource tags.
Existing `Name` tags are preserved. When `source_branch` is omitted, the
`GitBranch` tag is omitted.

For a local deployment, pass the current branch before planning:

```sh
export TF_VAR_source_branch="$(git symbolic-ref --quiet --short HEAD)"
terraform plan -out=deployment.tfplan
terraform apply deployment.tfplan
```

When using this module from another Terraform configuration, declare a
`source_branch` variable in that root configuration and pass it to the module:

```hcl
source_branch = var.source_branch
```

In the GitHub Actions job that runs `terraform plan`, set:

```yaml
env:
  TF_VAR_source_branch: ${{ github.head_ref || github.ref_name }}
```

This uses the pull request's source branch for PR plans and the pushed branch for
branch builds. For tag builds or detached HEAD checkouts, provide the intended
source branch explicitly. Saved plans retain the branch value captured during
planning. This repository's workflow only validates and releases the module;
configure this input in the caller that performs the deployment.

---

## Prerequisites

- A VPC must already be provisioned. This module fetches VPC details using the `terraform_remote_state` data source.
- AWS CLI configured with appropriate credentials.
- Terraform v1.11.0 or later.

---

<!-- BEGIN_TF_DOCS -->
## Requirements

| Name | Version |
|------|---------|
| <a name="requirement_terraform"></a> [terraform](#requirement\_terraform) | >= 1.14.0 |
| <a name="requirement_aws"></a> [aws](#requirement\_aws) | 6.26.0 |

## Providers

| Name | Version |
|------|---------|
| <a name="provider_aws"></a> [aws](#provider\_aws) | 6.26.0 |

## Modules

No modules.

## Resources

| Name | Type |
|------|------|
| [aws_eks_access_entry.cicd_deployer](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_entry.cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_entry.namespace_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_entry.read_only](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_entry.tf_cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_entry) | resource |
| [aws_eks_access_policy_association.cicd_deployer](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_access_policy_association.cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_access_policy_association.namespace_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_access_policy_association.read_only](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_access_policy_association.tf_cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_access_policy_association) | resource |
| [aws_eks_cluster.eks_cluster](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_cluster) | resource |
| [aws_eks_node_group.eks_node_group](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/eks_node_group) | resource |
| [aws_iam_role.eks_cicd_deployer](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role.eks_cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role.eks_cluster_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role.eks_namespace_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role.eks_node_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role.eks_read_only](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role) | resource |
| [aws_iam_role_policy.eks_cicd_deployer](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.eks_cluster_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.eks_namespace_admin](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy.eks_read_only](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy) | resource |
| [aws_iam_role_policy_attachment.eks_cluster_policy](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy_attachment) | resource |
| [aws_iam_role_policy_attachment.eks_worker_node_policies](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/iam_role_policy_attachment) | resource |
| [aws_kms_key.eks_kms_key](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/resources/kms_key) | resource |
| [aws_caller_identity.current](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/caller_identity) | data source |
| [aws_iam_policy_document.eks_cicd_assume_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_cicd_deployer_permissions](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_cluster_admin_assume_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_cluster_admin_permissions](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_namespace_admin_assume_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_namespace_admin_permissions](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_read_only_assume_role](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_iam_policy_document.eks_read_only_permissions](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/iam_policy_document) | data source |
| [aws_region.current](https://registry.terraform.io/providers/hashicorp/aws/6.26.0/docs/data-sources/region) | data source |

## Inputs

| Name | Description | Type | Default | Required |
|------|-------------|------|---------|:--------:|
| <a name="input_cicd_ecr_repository_arns"></a> [cicd\_ecr\_repository\_arns](#input\_cicd\_ecr\_repository\_arns) | ECR repository ARNs that CI/CD can push/pull. | `list(string)` | <pre>[<br/>  "*"<br/>]</pre> | no |
| <a name="input_cluster_name"></a> [cluster\_name](#input\_cluster\_name) | The name of the EKS cluster. | `string` | n/a | yes |
| <a name="input_desired_size"></a> [desired\_size](#input\_desired\_size) | The desired number of worker nodes in the EKS node group. | `number` | `3` | no |
| <a name="input_eks_cicd_access_namespaces"></a> [eks\_cicd\_access\_namespaces](#input\_eks\_cicd\_access\_namespaces) | Namespaces EKS-CICD-Deployer-Role can edit/deploy through EKS access policy association. No access policy association is created when empty. | `list(string)` | `[]` | no |
| <a name="input_eks_cicd_deployer_k8s_group"></a> [eks\_cicd\_deployer\_k8s\_group](#input\_eks\_cicd\_deployer\_k8s\_group) | The name for the Kubernetes Group with CICD Deployer access | `string` | `"eks-cicd-deployers"` | no |
| <a name="input_eks_cicd_principal_arns"></a> [eks\_cicd\_principal\_arns](#input\_eks\_cicd\_principal\_arns) | Additional IAM principal ARNs allowed to assume EKS-CICD-Deployer-Role. | `list(string)` | `[]` | no |
| <a name="input_eks_cluster_admin_k8s_group"></a> [eks\_cluster\_admin\_k8s\_group](#input\_eks\_cluster\_admin\_k8s\_group) | The name for the Kubernetes Group with Cluster Admin access | `string` | `"eks-cluster-admins"` | no |
| <a name="input_eks_cluster_admin_principal_arns"></a> [eks\_cluster\_admin\_principal\_arns](#input\_eks\_cluster\_admin\_principal\_arns) | IAM principal ARNs allowed to assume EKS-ClusterAdmin-Role. Defaults to account root when empty. | `list(string)` | `[]` | no |
| <a name="input_eks_namespace_admin_access_namespaces"></a> [eks\_namespace\_admin\_access\_namespaces](#input\_eks\_namespace\_admin\_access\_namespaces) | Namespaces EKS-NamespaceAdmin-Role can administer through EKS access policy association. | `list(string)` | <pre>[<br/>  "kube-system",<br/>  "default"<br/>]</pre> | no |
| <a name="input_eks_namespace_admin_k8s_group"></a> [eks\_namespace\_admin\_k8s\_group](#input\_eks\_namespace\_admin\_k8s\_group) | The name for the Kubernetes Group with Namespace Admin access | `string` | `"eks-namespace-admins"` | no |
| <a name="input_eks_namespace_admin_principal_arns"></a> [eks\_namespace\_admin\_principal\_arns](#input\_eks\_namespace\_admin\_principal\_arns) | IAM principal ARNs allowed to assume EKS-NamespaceAdmin-Role. Defaults to account root when empty. | `list(string)` | `[]` | no |
| <a name="input_eks_read_only_k8s_group"></a> [eks\_read\_only\_k8s\_group](#input\_eks\_read\_only\_k8s\_group) | The name for the Kubernetes Group with Read Only access | `string` | `"eks-read-only"` | no |
| <a name="input_eks_read_only_principal_arns"></a> [eks\_read\_only\_principal\_arns](#input\_eks\_read\_only\_principal\_arns) | IAM principal ARNs allowed to assume EKS-ReadOnly-Role. Defaults to account root when empty. | `list(string)` | `[]` | no |
| <a name="input_endpoint_private_access"></a> [endpoint\_private\_access](#input\_endpoint\_private\_access) | Whether to enable private access to the EKS cluster endpoint. This allows access to the cluster from within the VPC. | `bool` | `true` | no |
| <a name="input_endpoint_public_access"></a> [endpoint\_public\_access](#input\_endpoint\_public\_access) | Whether to enable public access to the EKS cluster endpoint. It is recommended to set this to false for security reasons, and use a VPN or Direct Connect for secure access. | `bool` | `false` | no |
| <a name="input_environment"></a> [environment](#input\_environment) | The environment name for the EKS cluster. | `string` | n/a | yes |
| <a name="input_github_actions_subject_claims"></a> [github\_actions\_subject\_claims](#input\_github\_actions\_subject\_claims) | Allowed GitHub OIDC subject claims (sub) for EKS-CICD-Deployer-Role, such as repo:org/repo:ref:refs/heads/main. | `list(string)` | <pre>[<br/>  "repo:*"<br/>]</pre> | no |
| <a name="input_github_oidc_provider_arn"></a> [github\_oidc\_provider\_arn](#input\_github\_oidc\_provider\_arn) | Optional IAM OIDC provider ARN for GitHub Actions federation. | `string` | `null` | no |
| <a name="input_instance_type"></a> [instance\_type](#input\_instance\_type) | The instance type for the EKS node group. | `string` | `"t3.small"` | no |
| <a name="input_kubernetes_version"></a> [kubernetes\_version](#input\_kubernetes\_version) | Kubernetes minor version for the EKS control plane and managed node group. Advance one minor at a time on existing clusters. | `string` | `"1.37"` | no |
| <a name="input_max_size"></a> [max\_size](#input\_max\_size) | The maximum number of worker nodes in the EKS node group. | `number` | `3` | no |
| <a name="input_min_size"></a> [min\_size](#input\_min\_size) | The minimum number of worker nodes in the EKS node group. | `number` | `2` | no |
| <a name="input_org_name"></a> [org\_name](#input\_org\_name) | The name of the organization. This is used for tagging resources. | `string` | n/a | yes |
| <a name="input_org_owner_email"></a> [org\_owner\_email](#input\_org\_owner\_email) | The email address of the organization owner. This is used for tagging resources. | `string` | n/a | yes |
| <a name="input_public_access_cidrs"></a> [public\_access\_cidrs](#input\_public\_access\_cidrs) | The CIDR blocks that are allowed to access the EKS cluster's public endpoint. This should be set to the IP ranges of your organization for security purposes. | `list(string)` | n/a | yes |
| <a name="input_source_branch"></a> [source\_branch](#input\_source\_branch) | Branch of the configuration being applied. Sets the GitBranch resource tag when provided. | `string` | `null` | no |
| <a name="input_subnet_ids"></a> [subnet\_ids](#input\_subnet\_ids) | A list of subnet IDs for the EKS cluster to use. These should be private subnets created in the VPC Terraform configuration. | `list(string)` | n/a | yes |

## Outputs

| Name | Description |
|------|-------------|
| <a name="output_certificate_authority_data"></a> [certificate\_authority\_data](#output\_certificate\_authority\_data) | n/a |
| <a name="output_eks_cluster_endpoint"></a> [eks\_cluster\_endpoint](#output\_eks\_cluster\_endpoint) | n/a |
| <a name="output_eks_cluster_identity"></a> [eks\_cluster\_identity](#output\_eks\_cluster\_identity) | n/a |
| <a name="output_eks_cluster_name"></a> [eks\_cluster\_name](#output\_eks\_cluster\_name) | n/a |
<!-- END_TF_DOCS -->
