# Back-end Operations Runbook

How the back-end is built, deployed, rolled back, and debugged. Each step has a command you can copy. Run all commands from any directory.

Set this once per shell. Every later command uses it:

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
C=operationcode-ecs-us-east-2
```

## 1. Overview

```
 PR  ---> CI: build only (no push)
 merge to main
   ---> Build and Push Docker Image   back-end:sha-<commit>-<run id>-<attempt>, no other tag
   ---> Deploy to Staging             automatic            :staging --> python_backend_staging
   ---> Deploy to Production          waits for approval   :prod    --> python_backend_prod
                                      (the same image digest as staging)
```

| Service | Image tag | Hostname | Health URL |
|---|---|---|---|
| `python_backend_staging` | `back-end:staging` | `api.staging.operationcode.org` | https://api.staging.operationcode.org/healthz |
| `python_backend_prod` | `back-end:prod` | `api.operationcode.org` | https://api.operationcode.org/healthz |

- Cluster: `operationcode-ecs-us-east-2`. Region: `us-east-2`. Each service runs one task.
- The task definition pins a tag, not a digest. ECS reads the tag at the start of a deployment and keeps that digest. A later restart of the task does not read the tag again.
- The services are defined in [operationcode_infra](https://github.com/OperationCode/operationcode_infra) (`terraform/apps.tf`). Change settings there, not by hand. Terraform is not part of a release.

## 2. How images are built

- A pull request builds the image. It pushes nothing.
- A merge to `main` pushes `back-end:sha-<commit>-<run id>-<attempt>`. The job runs in the `ecr-main` environment and does not wait. It does not move `:staging` or `:prod`.
- A manual run (Actions > CI > "Run workflow") or a re-run of the build needs `ecr-approval`: a maintainer must approve it. The approved job runs the `ci.yml` of that branch, and its credentials can write any tag, so read that file before you approve. Only runs on `main` deploy.
- Security setup (environments, IAM roles, trust policies): [`.github/SETUP.md`](.github/SETUP.md).

## 3. Deploy

A merge to `main` deploys to staging. Production waits for an approval. Each deployment causes a short outage: ECS stops the old task before it starts the new one.

1. Open the newest run on `main` in Actions > CI. Reject older runs that wait for approval.
2. Check that `Deploy to Staging` is green, the staging health URL returns 200, and the [logs](#7-logs-and-troubleshooting) show no new errors.
3. Run the migrations on staging (see below).
4. Select "Review deployments", then approve `production`.
5. When `Deploy to Production` is green, run the migrations on production. Then check the health URL and the logs.

**If a deploy job is red:** ECS goes back to the old image, but the tag stays on the bad image. Wait until ECS is stable, then deploy a good image ([section 4](#4-roll-back)). Do not force a new deployment by hand before that: it starts the bad image.

### Migrations

Nothing runs migrations automatically. The new image must run first, because the old one does not have the new migration files. Use the block in [section 5](#5-run-a-management-command-ecs-exec) with these commands:

1. `python manage.py migrate --plan`. `No planned migration operations.` means you are done. Stop if the plan has a destructive operation (`RemoveField`, `DeleteModel`, `RunSQL`) that you did not expect.
2. `python manage.py migrate`, then `migrate --plan` again. ECS Exec can return 0 when the command fails, so read the output. If it fails on staging, do not approve production.

## 4. Roll back

Re-run the `Deploy to Production` job of the last good run (GitHub allows this for 30 days), or revert the pull request and merge. A rollback does not undo migrations.

### Break-glass: deploy by hand

Only when GitHub Actions cannot do it. This goes around the approval, so get the OK of a maintainer first. The job summary of each deployment shows its image tag.

```bash
ENV=staging   # or: ENV=prod
IMAGE=sha-<commit>-<run id>-<attempt>
(
  set -euo pipefail
  export AWS_PROFILE=operationcode AWS_REGION=us-east-2
  C=operationcode-ecs-us-east-2 S=python_backend_$ENV
  WANT=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag=$IMAGE --query 'images[0].imageId.imageDigest' --output text)
  HAVE=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag=$ENV --query 'images[0].imageId.imageDigest' --output text)
  if [ "$HAVE" != "$WANT" ]; then   # put-image fails if the tag is already on this digest
    M=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag=$IMAGE --query 'images[0].imageManifest' --output text)
    aws ecr put-image --repository-name back-end --image-tag $ENV --image-digest $WANT --image-manifest "$M" --query 'image.imageId'
  fi
  aws ecs update-service --cluster $C --service $S --force-new-deployment --query 'service.deployments[0].id'
  aws ecs wait services-stable --cluster $C --services $S
  T=$(aws ecs list-tasks --cluster $C --service-name $S --query 'taskArns[0]' --output text)
  R=$(aws ecs describe-tasks --cluster $C --tasks "$T" --query 'tasks[0].[healthStatus,containers[0].imageDigest]' --output text)
  echo "running: $R"
  echo "wanted:  HEALTHY $WANT"   # the two lines must agree
)
```

## 5. Run a management command (ECS Exec)

ECS Exec is enabled on both services. You need the `session-manager-plugin` (`brew install --cask session-manager-plugin`).

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
C=operationcode-ecs-us-east-2
S=python_backend_prod   # or python_backend_staging
T=$(aws ecs list-tasks --cluster $C --service-name $S --query 'taskArns[0]' --output text)
aws ecs execute-command --cluster $C --task "$T" --container $S --interactive --command "python manage.py shell"
```

The working directory is `/app/src`. For other commands, replace `python manage.py shell`, for example `python manage.py showmigrations`. Type `exit` to leave. The container runs as a non-root user.

**Warning:** this is a shell inside the live container with database access. Use staging first. Prefer read-only commands. Do not change data unless you have a reviewed plan. The session is recorded only in CloudTrail.

## 6. Dependency updates

Policy:

- Dependabot runs each Monday. Python and GitHub Actions: one grouped minor/patch pull request each. Docker: no group and no cooldown, and the `python` base image takes patch updates only.
- Dependabot ignores major versions. A security fix that needs a major shows only as a Dependabot alert. Apply it by hand.
- The cooldown for Python and GitHub Actions is 3 days. It matches the 72-hour supply-chain rule of the org PR reviewer: do not take a release that is less than 72 hours old.
- Never apply a major version, unless a security fix requires it.
- Dependabot version updates skip `boto3` (minor and patch are ignored in [dependabot.yml](.github/dependabot.yml)). The cooldown and the `min-release-age` guard in `poetry.toml` do not cover transitive dependencies in Dependabot pull requests: Dependabot does not read `poetry.toml`, so it locks the newest `botocore`, which is usually less than 72 hours old and fails the reviewer. Update `boto3` by hand with the steps below, when a security fix needs it. Poetry then applies the `poetry.toml` guard to `botocore` and `s3transfer`.

To update by hand:

1. Update within the constraints of `pyproject.toml`:
   ```bash
   poetry update
   ```
2. Check the release date of each changed package. Put back any version that is less than 72 hours old (`poetry add "<package>@<previous version>"`, or edit `poetry.lock` back with `git checkout -p poetry.lock`).
3. Run the same checks as CI (the Makefile has them):
   ```bash
   make ci      # ruff check, ruff format --check, pytest with coverage, bandit
   ```
4. Open one pull request with the `pyproject.toml` and `poetry.lock` changes. After the merge, deploy as in section 3.

## 7. Logs and troubleshooting

All containers write to one CloudWatch log group, `ecs-20221213004720404200000001`. The stream prefix is `python_backend_prod` or `python_backend_staging`.

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
# Follow the logs
aws logs tail ecs-20221213004720404200000001 --log-stream-name-prefix python_backend_prod --follow
# Check that the group name is still correct
aws logs describe-log-groups --log-group-name-prefix ecs-
```

Service state and deployments. `rolloutState` must be `COMPLETED`, and `runningCount` must equal `desiredCount`:

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
C=operationcode-ecs-us-east-2
aws ecs describe-services --cluster $C --services python_backend_prod \
  --query 'services[0].[runningCount,desiredCount,deployments[].[status,rolloutState,taskDefinition],events[:5].message]'
aws ecs list-tasks --cluster $C --service-name python_backend_prod --desired-status STOPPED
```

If a new task keeps stopping, read the stop reason: `aws ecs describe-tasks --cluster $C --tasks <task ARN> --query 'tasks[0].[stoppedReason,containers[0].reason]'`.

Target group health (one target per group, health path `/healthz`):

```bash
ENV=prod   # or: ENV=staging
(
  set -euo pipefail
  export AWS_PROFILE=operationcode AWS_REGION=us-east-2
  TG=$(aws elbv2 describe-target-groups --names ecs-python-backend-$ENV --query 'TargetGroups[0].TargetGroupArn' --output text)
  aws elbv2 describe-target-health --target-group-arn "$TG"
)
```

The target groups are `ecs-python-backend-prod` and `ecs-python-backend-staging`.

Errors and traces are in Sentry. Configure it with `SENTRY_DSN`, `SENTRY_TRACES_SAMPLE_RATE`, and `SENTRY_PROFILES_SAMPLE_RATE` (see `example.env`).

## 8. Rotate JWT_SECRET_KEY

`JWT_SECRET_KEY` signs the login tokens (HS256). It is a secret in Secrets Manager, in the JSON secret `prod/python_backend` (key `jwt_secret_key`) for prod and `staging/python_backend` for staging. The task definition reads it at task start. Terraform owns the task definition, so do not edit it by hand.

If the variable is missing from the task definition, the app uses an insecure default from the code. After any task definition change, check that it is still listed (this prints names, not values):

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
aws ecs describe-task-definition --task-definition python_backend_prod --query 'taskDefinition.containerDefinitions[0].secrets[?name==`JWT_SECRET_KEY`].name' --output text
```

The rotation starts a new deployment of the image that the tag points at. Do it only when the last deployment of that service was good.

To rotate, do staging first (`SECRET=staging/python_backend`), then prod (`SECRET=prod/python_backend`). Never print the value. This changes one key and keeps the others:

```bash
SECRET=staging/python_backend SVC=python_backend_staging   # prod: prod/python_backend, python_backend_prod
(
  set -euo pipefail
  export AWS_PROFILE=operationcode AWS_REGION=us-east-2
  C=operationcode-ecs-us-east-2
  umask 077; F=$(mktemp); K=$(mktemp); trap 'rm -f "$F" "$K"' EXIT
  openssl rand -base64 64 | tr -d '\n' > $K   # the new key goes through a file, not argv, so ps cannot show it
  aws secretsmanager get-secret-value --secret-id $SECRET --query SecretString --output text \
    | jq --rawfile k $K '.jwt_secret_key=$k' > $F
  if ! test -s $F || ! jq -e 'has("jwt_secret_key")' $F >/dev/null; then echo "STOP: bad secret JSON"; exit 1; fi
  jq 'keys' $F                      # check that all the keys are still there
  aws secretsmanager put-secret-value --secret-id $SECRET --secret-string file://$F
  aws ecs update-service --cluster $C --service $SVC --force-new-deployment
  aws ecs wait services-stable --cluster $C --services $SVC
)
```

Then check the health URL and the logs of that service. The rotation logs out all users (access token 1 hour, refresh token 1 day). To undo it, put the old value back: Secrets Manager keeps the previous version under the label `AWSPREVIOUS`.
