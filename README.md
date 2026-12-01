# mulesoft-orders-api-azure-devops

Sample code for the Azure DevOps delivery articles on [brunosouzas.com](https://brunosouzas.com): a small Mule 4 application delivered with **GitFlow**, the **maven-release-plugin** and the **Azure Pipelines** templates of [azure-devops-mulesoft-pipelines](https://github.com/brunosouzas/azure-devops-mulesoft-pipelines), to **CloudHub 2.0**.

## Run it in your account

Follow the step by step ([English](https://brunosouzas.com/blog/mulesoft-pipeline-templates#step-by-step-run-it-in-your-account), [português](https://brunosouzas.com/pt/blog/mulesoft-pipeline-templates#passo-a-passo-rodar-na-sua-conta)). Fork this repository and [the templates](https://github.com/brunosouzas/azure-devops-mulesoft-pipelines), with **Copy the `main` branch only** cleared so `develop` comes along, then change:

| File | What to change |
|---|---|
| `azure-pipelines.yml` | `endpoint`: the name of your GitHub service connection; `name`: your fork of the templates |
| `pom.xml` | `groupId`: your Anypoint organization ID; `<scm>`: your fork |
| `deployment/test.yaml`, `uat.yaml`, `prod.yaml` | `applicationName` and `target`; delete `healthUrl` until you know your application's URL |

The application that delivers with GitHub Actions today is [mulesoft-orders-api](https://github.com/brunosouzas/mulesoft-orders-api).

## Endpoints

| Method | Path | Result |
|---|---|---|
| GET | `/api/health` | `{ status, application, environment }` — confirms which environment answered |
| GET | `/api/orders/{orderId}` | An order, or 404 |
| POST | `/api/orders` | 201 with the total, or 400 for invalid input |

## Delivery flow

```
feature/* ──PR──▶ develop ──▶ SNAPSHOT to Exchange ──▶ test
                     │
                release/x.y.z ──PR──▶ main ──▶ Maven release (tag vx.y.z) ──▶ uat ──▶ prod (approval)
                                        ▲
hotfix/x.y.z ──────────────PR───────────┘
```

Branch rules are in [CONTRIBUTING.md](CONTRIBUTING.md). The pipeline is a thin [`azure-pipelines.yml`](azure-pipelines.yml) that extends the shared templates in [azure-devops-mulesoft-pipelines](https://github.com/brunosouzas/azure-devops-mulesoft-pipelines), pinned to a tag. The reasoning behind each choice is recorded as ADRs in that repository.

## Configuration

| File | Purpose |
|---|---|
| `src/main/resources/config/config-<env>.yaml` | Application properties per environment (selected by `mule.env`) |
| `deployment/<env>.yaml` | CloudHub 2.0 sizing per environment (application name, target, runtime, replicas, vCores) and the `healthUrl` used by the post-deployment smoke test |

Secrets never live in the repository: the pipeline receives the Anypoint Connected App credentials from an Azure DevOps variable group and writes `settings.xml` at runtime.

## Tests

```bash
mvn clean test
```

MUnit needs the MuleSoft Enterprise repository (customer credentials in `~/.m2/settings.xml`). The public pipeline does not have them, so it builds with `-DskipMunitTests` and MUnit runs locally before each pull request — see [ADR 4](https://github.com/brunosouzas/azure-devops-mulesoft-pipelines/blob/main/docs/adr/0004-munit-not-in-public-ci.md).

## Licence

[MIT](LICENSE) © Bruno Pinto de Souza
