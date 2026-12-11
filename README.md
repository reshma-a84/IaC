# IaC: AWS Infrastructure as Code, Three Ways

Hands-on AWS infrastructure built with **Python (boto3)**, **AWS CloudFormation** and **Terraform**.
The same resource is provisioned with each tool to compare imperative SDK calls, declarative AWS-native
templates and declarative multi-provider IaC. The Terraform side then grows into networking, serverless,
IAM, eventing and module composition.

> Lab and learning code from 2022 to 2024. Each folder is a standalone, disposable stack.
> The notes below include an honest review of what would change before production use.

---

## Repository map

| Path | Tool | What it builds |
|---|---|---|
| [`boto3/sample-sqs.py`](boto3/sample-sqs.py) | Python SDK | SQS queue with a 5 s delivery delay |
| [`boto3/role.py`](boto3/role.py) | Python SDK | IAM role with a trust policy for Kinesis Data Analytics |
| [`cloudformation/sample-sqs.yaml`](cloudformation/sample-sqs.yaml) | CloudFormation | The same SQS queue, declaratively |
| [`terraform/sample-sqs`](terraform/sample-sqs) | Terraform | The same SQS queue, parameterised through variables and `.tfvars` |
| [`terraform/ec2-full`](terraform/ec2-full) | Terraform | VPC baseline: 3 subnets across 3 AZs, Internet Gateway, NAT Gateway with Elastic IP, route tables |
| [`terraform/security_groups`](terraform/security_groups) | Terraform | VPC, subnets created with `count`, and a security group that allows SSH/HTTPS only from inside the VPC |
| [`terraform/api-gateway`](terraform/api-gateway) | Terraform | REST API Gateway → Lambda (Python) with IAM roles, deployment and stage, using a remote S3 backend |
| [`terraform/module-hands-on`](terraform/module-hands-on) | Terraform | Registry modules composed together: S3 bucket + SNS topic + bucket notification on `ObjectCreated` |
| [`terraform/sns`](terraform/sns) | Terraform | SNS topic with email subscriptions generated from a list |
| [`terraform/random`](terraform/random) | Terraform | `random_pet` naming, S3 bucket and a Lambda packaged with `archive_file` |
| [`terraform/latest_ami_*`](terraform), [`dynamic-ami`](terraform/dynamic-ami) | Terraform | EC2 instances from AMIs looked up at plan time (Amazon Linux 2, RHEL 9, CentOS, Ubuntu) instead of hard-coded IDs |
| [`terraform/target-iam`](terraform/target-iam) | Terraform | EC2 IAM role, used to practise `-target` applies |
| [`terraform/tfstate`](terraform/tfstate) | Terraform | Bootstrap S3 bucket for remote state |
| [`terraform/ssh-key`](terraform/ssh-key) | Terraform | EC2 key pair generated with the `tls` provider |

---

## Architecture

### One resource, three tools

```mermaid
flowchart LR
    subgraph Imperative
        PY["boto3<br/>sqs.create_queue()"]
    end
    subgraph Declarative_AWS["Declarative, AWS-native"]
        CFN["CloudFormation<br/>AWS::SQS::Queue"]
    end
    subgraph Declarative_IaC["Declarative, multi-provider"]
        TF["Terraform<br/>aws_sqs_queue"]
    end
    PY --> Q[(SQS queue<br/>DelaySeconds = 5)]
    CFN --> Q
    TF --> Q
```

| | boto3 | CloudFormation | Terraform |
|---|---|---|---|
| Model | Imperative script | Declarative template | Declarative HCL |
| State / drift | None, script is not idempotent | Managed by the stack | State file, `plan` shows drift |
| Re-run behaviour | Fails or duplicates | Update in place | Update in place |
| Best fit | Glue, one-off automation, Lambda logic | AWS-only shops, StackSets | Multi-account, multi-provider estates |

### VPC baseline (`terraform/ec2-full`)

```mermaid
flowchart TB
    Internet((Internet))
    subgraph VPC["VPC 10.0.0.0/16 (ap-south-1)"]
        IGW[Internet Gateway]
        subgraph AZa["ap-south-1a"]
            PUB1["Public subnet 1<br/>10.0.0.0/20"]
            NAT["NAT Gateway + EIP"]
        end
        subgraph AZb["ap-south-1b"]
            PUB2["Public subnet 2<br/>10.0.16.0/20"]
        end
        subgraph AZc["ap-south-1c"]
            PRIV["Private subnet 1<br/>10.0.32.0/20"]
        end
        RT["Route table<br/>0.0.0.0/0 → IGW"]
    end
    Internet <--> IGW
    RT --- PUB1
    RT --- PUB2
    IGW --- RT
    NAT --- PUB1
```

### Serverless API (`terraform/api-gateway`)

```mermaid
sequenceDiagram
    participant C as Client
    participant G as API Gateway (REST, Regional)
    participant R as IAM role (apigateway.amazonaws.com)
    participant L as Lambda (Python 3.9)
    C->>G: GET /{prefix}-api-resource
    G->>R: assume role for integration
    G->>L: POST invoke (AWS integration)
    L-->>G: 200 {"Hello World!!"}
    G-->>C: 200
```

The deployment is redeployed automatically when the API, resource, method or integration changes,
using a `sha1(jsonencode(...))` trigger on `aws_api_gateway_deployment`.

### Event-driven storage (`terraform/module-hands-on`)

```mermaid
flowchart LR
    U[Upload] --> S3[(S3 bucket<br/>terraform-aws-modules/s3-bucket)]
    S3 -- "s3:ObjectCreated:*" --> SNS[SNS topic<br/>terraform-aws-modules/sns]
    SNS --> SUB[Subscribers]
```

---

## Design decisions

- **Dynamic AMI lookup.** `data "aws_ami"` filters (owner alias, name pattern, virtualisation,
  architecture, root device type) replace hard-coded AMI IDs, so stacks stay current and portable
  across regions.
- **Random suffixes for global names.** S3 bucket and Lambda names use `random_string` / `random_pet`
  prefixes to avoid global name collisions between repeated lab runs.
- **Remote state.** A dedicated bootstrap module creates the state bucket; later stacks such as
  `api-gateway` use the `s3` backend and pin `required_version`.
- **Default tags at the provider.** `default_tags` stamps `Environment` and `Service` on every
  resource, which is the cheapest way to keep cost allocation and ownership consistent.
- **Modules over copy-paste.** The S3 + SNS stack composes public registry modules rather than
  hand-writing every resource.
- **Packaging inside Terraform.** `archive_file` zips Lambda code and `source_code_hash` makes
  code changes trigger a new deployment.

---

## Security review

An architect's read of this code, including what I would change before production:

| Area | Current lab code | Production change |
|---|---|---|
| Lambda permissions | `AmazonSNSFullAccess`, `AmazonKinesisFullAccess`, `AmazonSQSFullAccess` attached | Customer-managed policy scoped to the specific topic, stream and queue ARNs |
| API Gateway role | `AWSLambda_FullAccess` | `lambda:InvokeFunction` on the one function ARN only |
| API authorisation | `authorization = "NONE"` | IAM auth, Cognito or a Lambda authoriser, plus a WAF web ACL and throttling |
| Private subnet routing | The IGW route table is set as the VPC **main** table, so the private subnet inherits a route to the IGW; the NAT Gateway is created but not routed | A separate private route table with `0.0.0.0/0 → NAT Gateway` |
| Security group | SSH/HTTPS limited to the VPC CIDR, egress open | Replace SSH with SSM Session Manager; restrict egress to required endpoints |
| SSH keys | Key pair generated by Terraform and written to disk with a `local-exec` | Use SSM Session Manager instead, or generate keys outside Terraform; private keys never belong in git or state |
| State | `.gitignore` excludes `*.tfstate` and `*.tfvars` | Versioned, encrypted S3 state with locking and blocked public access |
| Credentials | Named AWS CLI profiles, no keys in code | Short-lived credentials via SSO / OIDC in CI |

---

## Running a stack

Prerequisites: Terraform `>= 1.5`, Python 3 with `boto3`, and an AWS CLI profile (the code uses a
profile named `aws-terraform`; change it in `providers.tf` / `variables.tf`).

```bash
# Terraform
cd terraform/sample-sqs
terraform init
terraform plan  -var-file=sqs.tfvars
terraform apply -var-file=sqs.tfvars
terraform destroy -var-file=sqs.tfvars

# boto3
python3 boto3/sample-sqs.py

# CloudFormation
aws cloudformation deploy --template-file cloudformation/sample-sqs.yaml --stack-name sample-sqs
```

Stacks such as `ec2-full` create a NAT Gateway, which is billed hourly: destroy them after use.

---

## Tech

Terraform · AWS CloudFormation · Python boto3 · AWS (VPC, EC2, Lambda, API Gateway, SQS, SNS, S3, IAM)

## Author

**Reshma A.** Senior Cloud Security Engineer: AWS, Terraform, network security and DevSecOps.
More work: [github.com/reshma-a84](https://github.com/reshma-a84)
