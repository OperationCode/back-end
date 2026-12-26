# Back-end Operations Runbook

How the back-end is built, deployed, rolled back, and debugged.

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

- A pull request builds and smoke tests the image. It pushes nothing.
- The image is a trimmed Amazon Linux 2023: only the packages the app needs, with no package manager. Add a new system library to the `rootfs` stage in the [Dockerfile](Dockerfile).
- A merge to `main` pushes `back-end:sha-<commit>-<run id>-<attempt>`. The build job does not move `:staging` or `:prod`; the deploy jobs do.
- To rebuild without a code change: Actions > CI > "Run workflow" on `main`. The run then deploys as after a merge. Runs on other branches push nothing.
- Security setup (environments, IAM roles, trust policies): [`.github/SETUP.md`](.github/SETUP.md).

## 3. Deploy

A merge to `main` deploys to staging. Production waits for an approval. ECS starts the new task before it stops the old one, so a deployment causes no outage.

1. Open the newest run on `main` in Actions > CI. Reject older runs that wait for approval.
2. Check that `Deploy to Staging` is green, the staging health URL returns 200, and the [logs](#7-logs-and-troubleshooting) show no new errors.
3. Run the migrations on staging (see below).
4. Select "Review deployments", then approve `production`.
5. When `Deploy to Production` is green, run the migrations on production. Then check the health URL and the logs.

**If a deploy job is red:** when ECS cannot start the new image, it goes back to the old one, but the tag stays on the bad image. Deploy a good image ([section 4](#4-roll-back)). Do not force a new deployment by hand before that: it starts the bad image.

### Migrations

Nothing runs migrations automatically. The new image must run first, because the old one does not have the new migration files. Use the block in [section 5](#5-run-a-management-command-ecs-exec) with these commands:

1. `python manage.py migrate --plan`. `No planned migration operations.` means you are done. Stop if the plan has a destructive operation (`RemoveField`, `DeleteModel`, `RunSQL`) that you did not expect.
2. `python manage.py migrate`, then `python manage.py migrate --plan` again. ECS Exec can return 0 when the command fails, so read the output. If it fails on staging, do not approve production.

If new code cannot start before its migration, merge the migration in an earlier pull request.

## 4. Roll back

Revert the pull request and merge: the revert goes to staging, and then to production after the approval. If that is too slow, use the break-glass commands. Do not re-run staging or production jobs of an old run. A rollback does not undo migrations.

### Break-glass: deploy by hand

This goes around the approval, so get the OK of a maintainer first. The block ends with an error if ECS does not deploy the image.

```bash
ENV="staging"                      # or: ENV="prod"
IMAGE="sha-COMMIT-RUNID-ATTEMPT"   # copy it from the job summary of a good deployment
(
  set -euo pipefail
  export AWS_PROFILE=operationcode AWS_REGION=us-east-2
  C=operationcode-ecs-us-east-2 S="python_backend_$ENV"
  WANT=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag="$IMAGE" --query 'images[0].imageId.imageDigest' --output text)
  HAVE=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag="$ENV" --query 'images[0].imageId.imageDigest' --output text)
  if [ "$HAVE" != "$WANT" ]; then   # put-image fails if the tag is already on this digest
    M=$(aws ecr batch-get-image --repository-name back-end --image-ids imageTag="$IMAGE" --query 'images[0].imageManifest' --output text)
    aws ecr put-image --repository-name back-end --image-tag "$ENV" --image-digest "$WANT" --image-manifest "$M" --query 'image.imageId'
  fi
  ID=$(aws ecs update-service --cluster "$C" --service "$S" --force-new-deployment --query "service.deployments[?status=='PRIMARY'].id" --output text)
  while sleep 15; do
    STATE=$(aws ecs describe-services --cluster "$C" --services "$S" --query "services[0].deployments[?id=='$ID'].rolloutState" --output text)
    echo "deployment $ID: $STATE"
    case "$STATE" in COMPLETED) exit 0 ;; FAILED | "") echo "STOP: ECS did not deploy the image"; exit 1 ;; esac
  done
)
```

## 5. Run a management command (ECS Exec)

ECS Exec is enabled on both services. You need the `session-manager-plugin` (`brew install --cask session-manager-plugin`).

```bash
export AWS_PROFILE=operationcode AWS_REGION=us-east-2
C=operationcode-ecs-us-east-2
S=python_backend_staging   # or python_backend_prod
T=$(aws ecs list-tasks --cluster $C --service-name $S --query 'taskArns[0]' --output text)
aws ecs execute-command --cluster $C --task "$T" --container $S --interactive --command "python manage.py shell"
```

The working directory is `/app/src`. For other commands, replace `python manage.py shell`, for example `python manage.py showmigrations`. Type `exit` to leave. The app runs as a non-root user, but an ECS Exec session runs as root.

**Warning:** this is a shell inside the live container with database access. Use staging first. Prefer read-only commands. Do not change data unless you have a reviewed plan. CloudWatch receives the session output, and CloudTrail records the API call.

## 6. Dependency updates

Policy:

- Dependabot runs each Monday. Python and GitHub Actions: one grouped minor/patch pull request each. Docker: the base image is a dated Amazon Linux 2023 tag and digest. OS and Python fixes arrive only as a new tag.
- Dependabot ignores major versions. A security fix that needs a major shows only as a Dependabot alert. Apply it by hand.
- The cooldown for Python, GitHub Actions and Docker is 3 days. It matches the 72-hour supply-chain rule of the org PR reviewer: do not take a release that is less than 72 hours old. For Docker, Dependabot can skip this check, so check the tag age in the pull request.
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
# If a new task keeps stopping: the stop reason of a stopped task
T=$(aws ecs list-tasks --cluster $C --service-name python_backend_prod --desired-status STOPPED --query 'taskArns[0]' --output text)
aws ecs describe-tasks --cluster $C --tasks "$T" --query 'tasks[0].[stoppedReason,containers[0].reason]'
```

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

If the last deploy job was red, deploy a good image first ([section 4](#4-roll-back)): the rotation starts a new deployment.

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
