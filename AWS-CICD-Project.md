# AWS DevOps End-to-End CI/CD Project

GitHub + CodePipeline + CodeBuild + S3 + CodeDeploy + EC2

Complete hands-on guide, including troubleshooting. Region: Mumbai (`ap-south-1`).

## 1. Architecture

```mermaid
flowchart TD
 A[Developer] --> B[GitHub main branch]
 B -->|Push trigger| C[CodePipeline Source]
 C --> D[S3 SourceArtifact]
 D --> E[CodeBuild: buildspec.yml]
 E --> F[S3 BuildArtifact]
 F --> G[CodeDeploy]
 G --> H[EC2: CodeDeploy agent and Apache]
 H --> I[Browser: HTTP port 80]
```

| Component | Configuration |
|---|---|
| OS | Amazon Linux 2023 |
| Application | Static HTML |
| Web server | Apache httpd |
| Deployment | In-place |
| Branch | main |
| Artifact storage | Private S3 bucket |

# Phase 1 — Infrastructure setup

## Step 1: Create EC2 IAM role

IAM → Roles → Create role. Trusted entity: AWS service; use case: EC2; policy: `AmazonS3ReadOnlyAccess`; role name: `EC2-DevOps-Role`.

Purpose: EC2 agent S3 nunchi artifacts download cheyadaniki. Production lo specific artifact bucket ki matrame read permission ivvali.

## Step 2: Create CodeDeploy IAM role

IAM → Roles → Create role. Trusted entity: AWS service; use case: CodeDeploy; policy: `AWSCodeDeployRole`; name: `CodeDeploy-Role`.

Purpose: CodeDeploy EC2 instances identify chesi deployment manage chestundi.

## Step 3: Launch EC2

| Setting | Value |
|---|---|
| Name tag | DevOps-Demo |
| AMI | Amazon Linux 2023 |
| Instance type | t3.micro or suitable low-cost type |
| Key pair | Select or create |
| Public IP | Enable |
| Storage | 8 GB or AMI minimum |
| IAM instance profile | EC2-DevOps-Role |

Security group inbound: SSH TCP 22 from My IP; HTTP TCP 80 from My IP. Public website kavali ante HTTP source `0.0.0.0/0`. Ensure outbound connectivity to AWS services and package repositories. Connect using SSH.

## Step 4: Install CodeDeploy agent

```bash
sudo su -
dnf update -y
dnf install ruby wget -y
cd /home/ec2-user
wget https://aws-codedeploy-ap-south-1.s3.ap-south-1.amazonaws.com/latest/install
chmod +x ./install
./install auto
systemctl enable --now codedeploy-agent
systemctl status codedeploy-agent
```

Expected: `active (running)`. Agent deployment instructions receive chesi artifact download chestundi.

# Phase 2 — GitHub setup

## Step 5: Create repository

Repository: `Rajesh1828/aws-cicd-demo-cp-cb-cd`, branch `main`.

```text
aws-cicd-demo-cp-cb-cd/
└── cp-cb-cd/
    ├── index.html
    ├── buildspec.yml
    ├── appspec.yml
    └── scripts/
        ├── install.sh
        └── start.sh
```

## Step 6: index.html

Path: `cp-cb-cd/index.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>AWS DevOps Project</title>
    <style>
        body { background-color: #0f172a; color: white; text-align: center; font-family: Arial, sans-serif; padding-top: 100px; }
        h1 { color: #ff9900; }
        p { color: #4ade80; }
    </style>
</head>
<body>
    <h1>Welcome to AWS DevOps</h1>
    <h2>Application Version 1.0</h2>
    <h3>CodePipeline + CodeBuild + CodeDeploy</h3>
    <p>Successfully deployed on Amazon EC2</p>
</body>
</html>
```

## Step 7: buildspec.yml

Path: `cp-cb-cd/buildspec.yml`

```yaml
version: 0.2

phases:
  install:
    commands:
      - echo "Install phase"
  pre_build:
    commands:
      - echo "Pre-build phase"
  build:
    commands:
      - echo "Build started"
      - test -s cp-cb-cd/index.html
  post_build:
    commands:
      - echo "Build completed"

artifacts:
  base-directory: cp-cb-cd
  files:
    - index.html
    - appspec.yml
    - scripts/**/*
```

| Section | Purpose |
|---|---|
| install | Install build dependencies |
| pre_build | Prepare build |
| build | Build and test |
| post_build | Post-build operations |
| artifacts | Select deployment files |
| base-directory | Folder from which artifacts are collected |

`test -s` checks that a file exists and is non-empty. Static HTML ki compilation avasaram ledu. CodeBuild working directory repository root, not buildspec folder.

## Step 8: appspec.yml

Path: `cp-cb-cd/appspec.yml`

```yaml
version: 0.0
os: linux

files:
  - source: index.html
    destination: /var/www/html

file_exists_behavior: OVERWRITE

hooks:
  BeforeInstall:
    - location: scripts/install.sh
      timeout: 300
      runas: root
  ApplicationStart:
    - location: scripts/start.sh
      timeout: 300
      runas: root
```

| Field | Purpose |
|---|---|
| version | AppSpec format |
| os | Target OS |
| source | File in artifact |
| destination | EC2 deployment location |
| OVERWRITE | Replace existing destination files |
| BeforeInstall | Install Apache |
| ApplicationStart | Restart Apache |
| timeout | Maximum script execution time |
| runas | Linux user executing script |

## Step 9: Shell scripts

`cp-cb-cd/scripts/install.sh`

```bash
#!/bin/bash
set -e
dnf install -y httpd
```

`cp-cb-cd/scripts/start.sh`

```bash
#!/bin/bash
set -e
systemctl enable httpd
systemctl restart httpd
systemctl is-active httpd
```

Use LF line endings. If using local Git:

```bash
chmod +x cp-cb-cd/scripts/*.sh
git add .
git commit -m "Add CI/CD project files"
git push origin main
```

# Phase 3 — CodeDeploy

## Step 10: Create application

CodeDeploy → Applications → Create application. Name: `cicd-demo-app`; compute platform: EC2/On-premises.

## Step 11: Create deployment group

| Setting | Value |
|---|---|
| Name | cicd-demo-dg |
| Service role | CodeDeploy-Role |
| Deployment type | In-place |
| Environment | Amazon EC2 instances |
| Tag key/value | Name / DevOps-Demo |
| Agent installation | Never (already installed) |
| Deployment configuration | CodeDeployDefault.OneAtATime |
| Load balancer | Disable |
| Rollback | Enable on deployment failure |

Verify one matching instance. Tag must match actual EC2 tag.

# Phase 4 — CodePipeline and CodeBuild

## Step 12: Create pipeline

CodePipeline → Create pipeline → Build custom pipeline.

| Setting | Value |
|---|---|
| Name | cicd-pipiline |
| Type | V2 |
| Execution mode | Superseded |
| Service role | New service role |
| Artifact store | Default location |
| Encryption | Default AWS managed key |

## Step 13: Source stage

Provider: GitHub (via GitHub App). Create and authorize connection. Repository: `Rajesh1828/aws-cicd-demo-cp-cb-cd`; branch `main`; output: CodePipeline default ZIP; change detection enabled. Use default change detection or valid custom Push filter with branch `main`. Avoid incomplete custom filters.

## Step 14: Build stage

Provider: AWS CodeBuild → Create project.

| Setting | Value |
|---|---|
| Project name | cicd-demo-build |
| Source | CodePipeline (configured through pipeline) |
| Image | Managed Linux standard image |
| Compute | EC2 On-demand, Small |
| Privileged mode | Disable |
| Service role | New service role |
| Buildspec | Use a buildspec file |
| Buildspec name | cp-cb-cd/buildspec.yml |
| Logs | CloudWatch enabled |
| Input artifact | SourceArtifact |
| Output artifact | BuildArtifact |

No leading slash in buildspec path. Leave service role override blank unless needed.

## Step 15: Test stage

Skip separate test stage; basic validation already in buildspec.

## Step 16: Deploy stage

Provider: AWS CodeDeploy; region Mumbai; application `cicd-demo-app`; deployment group `cicd-demo-dg`; input `BuildArtifact`. Enable rollback where offered. Review and create pipeline.

# Phase 5 — Execution

## Step 17: Execution flow

1. Source fetches GitHub code and stores SourceArtifact in S3.
2. CodeBuild downloads source and executes buildspec.yml.
3. CodeBuild packages deployment files and uploads BuildArtifact to S3.
4. CodeDeploy creates deployment; EC2 agent downloads artifact.
5. Agent executes AppSpec instructions, installs Apache, copies HTML and restarts service.

## Step 18: Deployment lifecycle

| Event | Purpose |
|---|---|
| ApplicationStop | Previous revision stop hook if configured; skipped on first deployment |
| DownloadBundle | Download artifact from S3 |
| BeforeInstall | scripts/install.sh |
| Install | Copy index.html to /var/www/html |
| AfterInstall | Optional hook |
| ApplicationStart | scripts/start.sh |
| ValidateService | Optional validation hook |

## Step 19: Verify S3 artifacts

S3 → Buckets → CodePipeline artifact bucket. Exact name in pipeline artifact store configuration. Example prefix structure (actual names may be shortened/generated):

```text
codepipeline-ap-south-1-.../
  cicd-pipiline/
    SourceArtifact/  (source ZIP)
    BuildArtifact/   (deployment ZIP)
```

BuildArtifact extracted contents:

```text
index.html
appspec.yml
scripts/
    install.sh
    start.sh
```

AppSpec must be at ZIP root. Keep S3 private; IAM provides access.

# Phase 6 — Access application

## Step 20: Verify EC2

```bash
systemctl status codedeploy-agent
systemctl status httpd
ls -l /var/www/html/
curl http://localhost
```

## Step 21: Browser access

EC2 → Instances → Public IPv4 address. Open `http://YOUR-EC2-PUBLIC-IP` in browser. Ensure port 80 is allowed. Expected: Welcome to AWS DevOps, Application Version 1.0.

# Phase 7 — Test automatic CI/CD

## Step 22: Update application

Edit `cp-cb-cd/index.html` on GitHub:

```html
<h2>Application Version 2.0</h2>
```

Commit to main. GitHub push → pipeline trigger → Source → Build → S3 artifact → Deploy → EC2. Refresh browser after deployment succeeds. Version 2.0 should appear without manually copying files to EC2. If no automatic execution starts, check trigger configuration or use Release change for manual testing.

# Phase 8 — Troubleshooting

## Error 1: iam:PassRole AccessDeniedException

CodePipeline role lacks permission to pass CodeBuild service role when required. First remove unnecessary service role override if configured. Otherwise IAM → Roles → `AWSCodePipelineServiceRole-ap-south-1-cicd-pipiline` → Permissions → Add permissions → Create inline policy → JSON.

```json
{
    "Version": "2012-10-17",
    "Statement": [
        {
            "Effect": "Allow",
            "Action": "iam:PassRole",
            "Resource": "arn:aws:iam::332881053981:role/service-role/codebuild-cicd-demo-build-service-role",
            "Condition": {
                "StringEquals": {
                    "iam:PassedToService": "codebuild.amazonaws.com"
                }
            }
        }
    ]
}
```

Name: `CodeBuildPassRolePolicy`. Verify actual ARN; replace account ID and role for other accounts. Attach to CodePipeline role, not CodeBuild role. Do not delete existing permissions. Retry failed build stage.

`iam:PassRole` allows passing a role to a service; `sts:AssumeRole` obtains temporary credentials. This policy limits PassRole to the specific role and CodeBuild service.

## Error 2: YAML_FILE_ERROR

`stat /buildspec.yaml: no such file or directory`

Wrong path: `/buildspec.yml` or `/buildspec.yaml`. Correct: `cp-cb-cd/buildspec.yml`. Update CodeBuild and any buildspec override. Extension must match exactly.

## Error 3: COMMAND_EXECUTION_ERROR

`test -s index.html exit status 1`

CodeBuild runs from repository root. Correct command: `test -s cp-cb-cd/index.html`. For debugging use `pwd` and `ls -la cp-cb-cd`.

## Error 4: No matching artifact paths found

```yaml
artifacts:
  base-directory: cp-cb-cd
  files:
    - index.html
    - appspec.yml
    - scripts/**/*
```

Commit changes and start a new pipeline execution to fetch updated source rather than retrying old source artifact.

## Error 5: Webhook trigger configuration invalid

Remove incomplete custom filters and use default change detection, or configure valid Push filter with branch `main`.

## Error 6: Application not accessible

Check Apache, deployed files, curl localhost, security group port 80, public IP, subnet route and Internet Gateway. Check CodeDeploy console and agent logs:

```bash
tail -100 /var/log/aws/codedeploy-agent/codedeploy-agent.log
```

# Phase 9 — IAM summary

| Role | Used by | Purpose |
|---|---|---|
| EC2-DevOps-Role | EC2 | S3 artifact download |
| CodeDeploy-Role | CodeDeploy | Manage deployments |
| CodeBuild service role | CodeBuild | S3 read/write and CloudWatch logs |
| CodePipeline service role | CodePipeline | GitHub connection, S3, build and deploy orchestration |

# Phase 10 — Completion checklist

- [ ] EC2 IAM role created
- [ ] CodeDeploy IAM role created
- [ ] EC2 instance launched
- [ ] CodeDeploy agent running
- [ ] GitHub repository and files created
- [ ] CodeDeploy application created
- [ ] Deployment group created
- [ ] CodeBuild project configured
- [ ] CodePipeline created
- [ ] Source succeeded
- [ ] Build succeeded
- [ ] Deploy succeeded
- [ ] S3 artifacts verified
- [ ] Application accessible through public IP
- [ ] Version 2.0 automatic deployment verified

# Phase 11 — Cleanup

Delete unused pipeline, CodeBuild project, deployment group/application, EC2 instance, dedicated S3 artifacts/bucket, CloudWatch logs, IAM roles and GitHub connection. Do not delete shared resources. EC2, public IPv4, S3, CodeBuild, CodePipeline and CloudWatch may incur charges.

# Interview explanation

I implemented an end-to-end CI/CD pipeline using AWS native DevOps services. I used GitHub for source control, AWS CodePipeline for orchestration, AWS CodeBuild for build and validation, Amazon S3 for artifact storage, and AWS CodeDeploy for automated deployment to an EC2 instance running Apache.

I configured IAM roles, buildspec.yml, appspec.yml, deployment lifecycle hooks, and GitHub push-based triggers. I also troubleshot IAM PassRole permission issues, buildspec path errors, and artifact packaging issues.

## Quick revision

| Component | Simple meaning |
|---|---|
| GitHub | Code storage |
| CodePipeline | Complete process orchestration |
| CodeBuild | Build and test |
| S3 | Artifact storage |
| CodeDeploy | Deployment management |
| EC2 | Application server |
| IAM | Permissions |
| CloudWatch | Logs |
| buildspec.yml | Build instructions |
| appspec.yml | Deployment instructions |
| Webhook | Trigger on code changes |

CI = Continuous Integration (source, build, test). CD = Continuous Delivery / Deployment. Automatic deployment without manual approval is an example of continuous deployment.

**Verification note:** This guide is based on the project configuration and error logs discussed. Final deployment success and Version 2.0 automatic deployment still need to be verified. Console labels and actual resource names may differ.
