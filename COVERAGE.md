# Previously in IaC: coverage

Tell listeners what changed in infrastructure code, delivery pipelines, live reconciliation, or Kubernetes operations, and give them one practical check to take away. Cover vendor announcements only when they affect that workflow. Keep cloud service news in the corresponding cloud show.

| Beat | First-party sources |
| --- | --- |
| Build and test | [Terraform](https://github.com/hashicorp/terraform/releases), [OpenTofu](https://github.com/opentofu/opentofu/releases), [Bicep](https://github.com/Azure/bicep/releases), [AWS provider](https://github.com/hashicorp/terraform-provider-aws/releases), [AzureRM](https://github.com/hashicorp/terraform-provider-azurerm/releases), [Google provider](https://github.com/hashicorp/terraform-provider-google/releases), [Pulumi](https://github.com/pulumi/pulumi/releases), [AWS CDK](https://github.com/aws/aws-cdk/releases), [Terragrunt](https://github.com/gruntwork-io/terragrunt/releases) |
| Review and ship | [GitHub Actions changelog](https://github.blog/changelog/label/actions/), [GitHub runner images](https://github.com/actions/runner-images/releases), [GitLab releases](https://about.gitlab.com/releases/), [GitLab patch releases](https://docs.gitlab.com/releases/patches/), [Azure DevOps release notes](https://learn.microsoft.com/en-us/azure/devops/release-notes/), [Azure DevOps Server](https://devblogs.microsoft.com/devops/tag/patches/), [Bitbucket Cloud](https://developer.atlassian.com/cloud/bitbucket/changelog/), [Bamboo](https://confluence.atlassian.com/bambooreleases) |
| Keep it in sync | [Argo CD](https://github.com/argoproj/argo-cd/releases), [Flux](https://github.com/fluxcd/flux2/releases), [Crossplane](https://github.com/crossplane/crossplane/releases), [Ansible Core](https://github.com/ansible/ansible/releases) |
| Run Kubernetes | [Kubernetes releases](https://github.com/kubernetes/kubernetes/releases), [Kubernetes deprecation guide](https://kubernetes.io/docs/reference/using-api/deprecation-guide/), [Kubernetes networking](https://kubernetes.io/docs/concepts/services-networking/) |

Cover upgrades, deprecated APIs and networking when they affect a running cluster. Give one operator check, such as finding removed API versions before an upgrade. Keep pipeline changes under Review and ship, reconciliation under Keep it in sync, and provider-specific rollout details in the relevant cloud show.

Azure DevOps includes Pipelines, Repos, Artifacts, and other surfaces when the change affects infrastructure delivery. Bitbucket and Bamboo are occasional coverage. For active incidents, use the vendor status page and advisory; distinguish hosted from self-managed, and tag facts to the time of recording. Link directly to the official source for each story. Keep beta, staged rollout, general availability, and retirement dates distinct.

Prefer a weekly roundup when there are useful changes, with a separate short update for time-sensitive incidents or deadlines. A quiet source does not need filler. If coverage is backfilled, keep the coverage date distinct from the publication date. Generate audio and transcript from the same script and verify both before publishing.
