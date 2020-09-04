this is a wip list of container registries in the landscape

| name                                                                                                                      | supports readme          | docker-pushrm supported                    |
| ------------------------------------------------------------------------------------------------------------------------- | ------------------------ | ----------------------------------------------------------- |
| [Alibaba Cloud Container Registry (ACR)](https://www.alibabacloud.com/zh/product/container-registry)                      |                          |                                                             |
| [Amazon Elastic Container Registry (ECR)](https://aws.amazon.com/ecr/)                                                    | no                       | n/a                                                         |
| [Azure Registry](https://azure.microsoft.com/en-us/services/container-registry/)                                          |                          |                                                             |
| [Docker Hub](https://hub.docker.com)                                                                                      | yes                      | yes (not with 2fa/tokens)                                   |
| [Docker Registry](https://docs.docker.com/registry/)                                                                      | no                       | n/a                                                         |
| [Dragonfly](https://github.com/dragonflyoss/Dragonfly)                                                                    |                          |                                                             |
| [Foreman+Katello](https://theforeman.org) / Red Hat Satellite 6 (pulp based)                                              |                          |                                                             |
| [Github Container Registry (gcr.io)](https://docs.github.com/en/packages/getting-started-with-github-container-registry)  | yes? not yet? *1         | no (candidate? need more infos)                             |
| [Github Packages (docker.pkg.github.com) ](https://docs.github.com/en/packages)                                           | yes                      | no (candidate, but EOL according to docs?)                  |
| [Google Container Registry](https://cloud.google.com/container-registry/)                                                 |                          |                                                             |
| [Harbor](https://goharbor.io/)                                                                                            | yes                      | yes (v2 only, not with OIDC auth (OpenID Connect))          |
| [IBM Cloud Container Registry](https://www.ibm.com/cloud/container-registry)                                              |                          |                                                             |
| [JFrog Artifactory](https://jfrog.com/artifactory/)                                                                       |                          |                                                             |
| [Kraken](https://github.com/uber/kraken)                                                                                  |                          |                                                             |
| [Nexus](https://www.sonatype.com/nexus-repository-oss/)                                                                   |                          |                                                             |
| [Oracle Cloud Infrastructure Registry (OCIR)](https://www.oracle.com/cloud/compute/container-registry.html)               |                          |                                                             |
| [Private Docker Registry (c8n.io)](https://private-docker-registry.com)                                                   |                          |                                                             |
| [Pulp](https://pulpproject.org/content-plugins/#container)                                                                | no                       | n/a                                                         |
| [Quay](https://github.com/quay/quay)                                                                                      | yes                      | yes (with api token)                                        |
| [SuSE Portus](http://port.us.org/)                                                                                        |                          | no (seems EOL?)                                             |
| [bundle.bar](https://bundle.bar)                                                                                          | no                       | n/a                                                         |

*1 the UI has a description section (showing a placeholder) but I couldn't find a way to set/update the description in the UI or API. Maybe this will become available later?

