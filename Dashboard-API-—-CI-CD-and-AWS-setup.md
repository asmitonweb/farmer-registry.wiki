# Dashboard API — CI/CD and AWS setup

How `farmer-registry-dashboard-api` is built and deployed by this repo's
pipeline, and the one-time AWS and Jenkins steps it needs. Read alongside
[deployment.md](deployment.md), which covers the registry pipeline as a whole.

| | |
| --- | --- |
| Source | <https://github.com/Centre-for-Open-Societal-Systems/farmer-registry-dashboard-api> (public) |
| What it is | Read-only FastAPI service: aggregate chart data for the OAN dashboards BFF |
| Image | `${AWS_ACCOUNT_ID}.dkr.ecr.ap-south-1.amazonaws.com/openg2p/farmer-registry/dashboard-api` |
| Deployed as | Deployment + ClusterIP Service `farmer-registry-dashboard-api` in `far`, part of the `farmer-registry` Helm release |
| Chart | `helm/openg2p-farmer-registry/templates/dashboard-api.yaml`, values `dashboardApi.*` |
| Reads | `fr_rpt_farmer`, `fr_rpt_land` in `farmer_registry` on `commons-postgresql` |

---

## 1. How it flows

```
 dashboard-api repo                      farmer-registry repo (this one)
 (develop / staging / main)              push to develop / staging
            │                                        │
            │   git clone --depth 1 <same branch>    ▼
            └──────────────────────────────► Jenkins multibranch job (Jenkinsfile)
                                               ├─ Checkout dashboard-api  → .build/dashboard-api
                                               ├─ ECR Login               (aws-ecr-creds)
                                               ├─ Build & Push            → ECR …/dashboard-api:<sha12>, :develop
                                               └─ Deploy (far namespace)  (vpn-agent2)
                                                    helm upgrade farmer-registry
                                                      dashboardApi.enabled=true, image=<sha12>
                                                      analytics.reportingViews.enabled=true
                                                    rollout status deploy/farmer-registry-dashboard-api
                                                                │
                           EC2 RKE2 cluster, namespace far      ▼
     OAN dashboards BFF ──HTTP──► svc/farmer-registry-dashboard-api:80 ──► commons-postgresql
                                                                        (fr_rpt_* views)
```

### Branch mapping

| farmer-registry branch | dashboard-api branch built | Deployed to |
| --- | --- | --- |
| `develop` | `develop` | dev (`gen2-dev-kubeconfig`) |
| `staging` | `staging` | staging (`staging-farmer-kubeconfig`) |
| any other branch / PR | the same-named branch if it exists, else `develop` | nowhere (build and push only) |

To pin a specific branch or tag instead, set the environment variable
`DASHBOARD_API_REF` on the Jenkins job (or folder). The build log prints what was
used: `dashboard-api: <ref> @ <sha12>`, and the image carries it as the labels
`org.opencontainers.image.revision` / `…ref.name`.

**Order of merges.** The dashboard-api branch a build clones must already hold
the service (its `Dockerfile`); otherwise the *Checkout dashboard-api* stage
fails with `dashboard-api <branch> has no Dockerfile`. Merge the service into the
dashboard-api repository's `develop` (and `staging`) **before** this pipeline
change reaches farmer-registry `develop` (and `staging`).

**A push to the dashboard-api repository does not deploy on its own.** It is
picked up by the next farmer-registry build of the matching branch. After merging
there, re-run the farmer-registry job for that branch (*Build Now*), or see §6.

---

## 2. AWS: create the ECR repository (once per account)

The pipeline pushes to `openg2p/farmer-registry/<component>`, so this service's
repository is **`openg2p/farmer-registry/dashboard-api`**, in the same account
(`AWS_ACCOUNT_ID` on the Jenkins job) and region (**ap-south-1**) as the others.
Until it exists every build fails at the push with
`name unknown: The repository with name 'openg2p/farmer-registry/dashboard-api'
does not exist`.

### Option A — script (recommended)

With AWS credentials that may manage ECR (an admin/DevOps profile, not the
Jenkins push credential):

```sh
aws sts get-caller-identity                        # confirm the account
ci/aws/create-dashboard-api-ecr.sh -n              # dry run: shows the commands
ci/aws/create-dashboard-api-ecr.sh                 # create + lifecycle policy
```

It is idempotent. It creates the repository with scan-on-push, mutable tags (CI
re-pushes `:develop` on every build) and AES256 encryption, then applies a
lifecycle policy:

1. images tagged `develop`, `staging` or `main` are never expired;
2. untagged images expire after 7 days;
3. beyond that, the last 50 images are kept (`KEEP=` to change).

### Option B — AWS Console

1. **Amazon ECR → Private registry → Repositories → Create repository**, region
   **Asia Pacific (Mumbai) ap-south-1**.
2. Visibility **Private**. Name: `openg2p/farmer-registry/dashboard-api`.
3. Tag immutability: **Mutable**. Image scan settings: **Scan on push** on.
   Encryption: AES-256. **Create**.
4. Open the repository → **Lifecycle policy → Create rule**, and add the three
   rules above in that order (priority 1, 2, 3). Rule 1: *Image status* tagged,
   *Tag patterns* `develop`, `staging`, `main`, *Count type* "Image count more
   than" 3. Rule 2: untagged, "Since image pushed" 7 days. Rule 3: any, "Image
   count more than" 50.

### Check

```sh
aws ecr describe-repositories --region ap-south-1 \
  --repository-names openg2p/farmer-registry/dashboard-api \
  --query 'repositories[0].[repositoryUri,imageTagMutability]' --output text
```

---

## 3. AWS: IAM for Jenkins (push)

Jenkins logs in and pushes with the credential **`aws-ecr-creds`** (an AWS
access key bound with `AmazonWebServicesCredentialsBinding`). Find the IAM user
behind it (IAM → Users → Security credentials → match the access key ID shown in
Jenkins → Manage Credentials) and look at its policies:

* If it already allows the ECR push actions on
  `…:repository/openg2p/farmer-registry/*` (or `*`), **nothing to do**.
* If it lists repositories by name, add the new one, or replace the list with the
  wildcard. A ready-to-attach policy (replace `<ACCOUNT_ID>`):

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "EcrLogin",
      "Effect": "Allow",
      "Action": "ecr:GetAuthorizationToken",
      "Resource": "*"
    },
    {
      "Sid": "FarmerRegistryPush",
      "Effect": "Allow",
      "Action": [
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:GetDownloadUrlForLayer",
        "ecr:InitiateLayerUpload",
        "ecr:UploadLayerPart",
        "ecr:CompleteLayerUpload",
        "ecr:PutImage"
      ],
      "Resource": "arn:aws:ecr:ap-south-1:<ACCOUNT_ID>:repository/openg2p/farmer-registry/*"

