# Task Tracker: Deployment Specification

This specification describes how to deploy the existing Task Tracker project in this repository to AWS. It is derived only from the project's `README.md`, `frontend/`, `backend/`, `terraform/`, `build-lambda-pkg.py` and `deploy.sh`. It introduces no new components or tools.

## 1. Deployment Objective

Deploy the Task Tracker application to a single AWS account and region so that:

- The React frontend is served over HTTPS from CloudFront, backed by a private S3 bucket.
- The Python backend runs as an AWS Lambda function behind an API Gateway HTTP API.
- Task data is stored in an existing PostgreSQL database running on EC2.
- A user can open the CloudFront URL and view, add, update and delete tasks on the Kanban board (Todo / In Progress / Done).

All AWS resources in this project are created by the Terraform configuration in `terraform/`. The PostgreSQL EC2 instance and the Lambda execution role are not created by this project; they must already exist.

## 2. Existing Application and AWS Architecture

### 2.1 Request flows

```
                        ┌─────────────────────┐
                        │    User's Browser    │
                        └──────────┬──────────┘
                                   │
               ┌───────────────────┴───────────────────┐
               │ Page Load                             │ API Calls
               ▼                                       ▼
      ┌─────────────────┐                  ┌─────────────────────┐
      │   CloudFront    │                  │    API Gateway      │
      │   (CDN / HTTPS) │                  │    (HTTP API)       │
      └────────┬────────┘                  └──────────┬──────────┘
               │                                      │
               ▼                                      ▼
      ┌─────────────────┐                  ┌─────────────────────┐
      │   Amazon S3     │                  │   AWS Lambda        │
      │ (React app      │                  │   (Python handler)  │
      │  static files)  │                  └──────────┬──────────┘
      └─────────────────┘                             │
                                                      ▼
                                           ┌─────────────────────┐
                                           │  PostgreSQL on EC2  │
                                           │   (task data store) │
                                           └─────────────────────┘
```

### 2.2 Application components

| Layer | Location | Details |
|-------|----------|---------|
| Frontend | `frontend/` | React 18 + Material UI + React Responsive, built with Vite (`npm run build` outputs `dist/`). `src/api.js` calls `${VITE_API_URL}/tasks`; the API URL is fixed at build time. |
| Backend | `backend/lambda_function.py` | Single Lambda handler `lambda_function.lambda_handler`. Only dependency is `pg8000==1.31.2` (`backend/requirements.txt`). |
| Database | External | PostgreSQL on EC2. The Lambda runs `CREATE TABLE IF NOT EXISTS tasks` on first invocation. |
| Infrastructure | `terraform/` | Terraform with `hashicorp/aws ~> 5.0` and `hashicorp/random ~> 3.0` (versions pinned in `.terraform.lock.hcl`). |
| Packaging | `build-lambda-pkg.py` | Builds `backend/lambda.zip` from `requirements.txt` and `lambda_function.py`. |
| Redeploy script | `deploy.sh` | `./deploy.sh [backend|frontend|all]`, reads Terraform outputs and redeploys code. |

### 2.3 Backend API

| Method | Path | Behaviour | Success response |
|--------|------|-----------|------------------|
| GET | `/tasks` | List all tasks ordered by id | `200 {"tasks": [...]}` |
| POST | `/tasks` | Create a task; `title` required, optional `description`, `priority` (default `medium`); status starts as `todo` | `201 {"task": {...}}` |
| PUT | `/tasks/{id}` | Update any of `title`, `description`, `priority`, `status` | `200 {"updated": "<id>"}` |
| DELETE | `/tasks/{id}` | Delete a task | `200 {"deleted": "<id>"}` |
| OPTIONS | any | CORS preflight | `200` |

Error responses: `400` (missing title / no valid fields), `404` (unknown route or task), `500` (unhandled error, including database connection failures).

`tasks` table columns: `id` (serial primary key), `title`, `description`, `priority`, `status`, `created_at`.

### 2.4 AWS resources created by `terraform/main.tf`

| Resource | Name / configuration |
|----------|----------------------|
| S3 bucket | `student-<student_name>-task-tracker-<random hex>`; all public access blocked; website configuration with `index.html` as index and error document |
| S3 bucket policy | Allows `s3:GetObject` only to `cloudfront.amazonaws.com` for this distribution |
| CloudFront Origin Access Control | `<bucket name>-oac`, SigV4, always sign |
| CloudFront distribution | S3 origin via OAC; default root object `index.html`; `redirect-to-https`; GET/HEAD only; 404 mapped to `/index.html` with status 200; default CloudFront certificate |
| Lambda function | `student-<student_name>-task-tracker-api`; runtime `python3.12`; handler `lambda_function.lambda_handler`; timeout 15 s; code from `backend/lambda.zip`; role from `lambda_role_arn`; environment variables `PG_HOST`, `PG_PORT`, `PG_DATABASE`, `PG_USER`, `PG_PASSWORD` |
| API Gateway HTTP API | `student-<student_name>-task-tracker-api`; CORS allows all origins, methods GET/POST/PUT/DELETE/OPTIONS, header `Content-Type` |
| API integration, route, stage | `AWS_PROXY` integration to the Lambda (payload format 2.0); `$default` route; `$default` stage with auto-deploy |
| Lambda permission | Allows `apigateway.amazonaws.com` to invoke the function |

Every resource is tagged `workshop = full-stack`, `autodelete = true` and `date = <created_date>` through the provider's default tags.

The Lambda function has no VPC configuration, so it reaches PostgreSQL at `postgres_host` (the EC2 public IP per the README) on `postgres_port`.

### 2.5 Terraform inputs and outputs

| Variable | Required | Default | Notes |
|----------|----------|---------|-------|
| `student_name` | Yes | | Lowercase letters, numbers and hyphens only (e.g. `john-smith`) |
| `postgres_host` | Yes | | EC2 public IP (or RDS endpoint) running PostgreSQL |
| `postgres_user` | Yes | | |
| `postgres_password` | Yes | | Sensitive |
| `created_date` | Yes | | Format `dd-mmm-yyyy`, e.g. `12-Jul-2026` |
| `lambda_role_arn` | Yes | | Shared Lambda execution role, provided by the instructor |
| `postgres_port` | No | `5432` | |
| `postgres_db` | No | `tasktracker` | |
| `aws_region` | No | `us-east-1` | |
| `project_name` | No | `task-tracker` | |

| Output | Used for |
|--------|----------|
| `api_url` | `VITE_API_URL` when building the frontend |
| `cloudfront_url` | URL of the deployed app |
| `s3_bucket` | Target of the frontend upload |
| `cloudfront_distribution_id` | Cache invalidation |
| `lambda_function_name` | Backend redeploy in `deploy.sh` |

## 3. Deployment Prerequisites

### 3.1 Tools on the deploying machine

- Node.js 18+ (with npm)
- Python 3.12+ (with pip)
- Terraform
- AWS CLI, configured with `aws configure`
- For `deploy.sh` only: a Bash shell, `pip3` and `zip`

### 3.2 AWS and environment

- AWS credentials able to create and manage the S3, CloudFront, Lambda and API Gateway resources listed in section 2.4, and to pass the Lambda execution role.
- `lambda_role_arn`: the shared Lambda execution role ARN, obtained from the instructor. Do not create a separate IAM role.
- PostgreSQL running on EC2 (from "Lab: Lambda PostgreSQL EC2"), with:
  - a database matching `postgres_db` (default `tasktracker`);
  - a user and password with permission to create and use the `tasks` table;
  - network access to `postgres_host` on `postgres_port` (default `5432`) from the Lambda function.

### 3.3 Values to have ready

`student_name`, `postgres_host`, `postgres_user`, `postgres_password`, `created_date`, `lambda_role_arn`.

## 4. Step-by-Step Deployment Instructions

Run all commands from the repository root unless stated otherwise.

### Step 1: Build the Lambda package

```bash
python build-lambda-pkg.py
```

Expected result: `backend/lambda.zip` exists, with `lambda_function.py` and the `pg8000` dependency at the archive root. This must be done before `terraform apply`, because the Lambda resource reads `backend/lambda.zip`.

### Step 2: Deploy the infrastructure

```bash
cd terraform
terraform init
terraform apply
```

Enter the values from section 3.3 when prompted, review the plan, and confirm.

Record the outputs:

```
api_url                    = "https://abc123.execute-api.us-east-1.amazonaws.com"
cloudfront_url             = "https://xyz.cloudfront.net"
s3_bucket                  = "student-john-smith-task-tracker-a1b2"
cloudfront_distribution_id = "E2TEUK2S7IPHG"
```

The Lambda environment variables (`PG_HOST`, `PG_PORT`, `PG_DATABASE`, `PG_USER`, `PG_PASSWORD`) are set by Terraform from the input variables. They can be reviewed in the Lambda console under **Configuration → Environment variables**.

### Step 3: Build and deploy the frontend

The frontend must be built with the API URL from Step 2.

**Mac / Linux:**

```bash
cd ../frontend
npm install
VITE_API_URL=<your-api_url> npm run build
aws s3 sync dist/ s3://<your-s3_bucket>/ --delete
aws cloudfront create-invalidation \
  --distribution-id <your-cloudfront_distribution_id> \
  --paths "/*"
```

**Windows (Command Prompt):**

```cmd
cd ..\frontend
npm install
set VITE_API_URL=<your-api_url>
npm run build
aws s3 sync dist/ s3://<your-s3_bucket>/ --delete
aws cloudfront create-invalidation --distribution-id <your-cloudfront_distribution_id> --paths "/*"
```

Replace each `<your-...>` value with the matching output from Step 2.

### Step 4: Open the app

1. Open `cloudfront_url` in a browser.
2. Wait about 30 seconds for the CloudFront invalidation to complete.
3. Hard refresh: **Ctrl+Shift+R** (Windows) or **Cmd+Shift+R** (Mac).

The Task Tracker Kanban board should be displayed.

### Redeploying code after the first deployment (`deploy.sh`)

`deploy.sh` requires an existing Terraform state, because it reads `s3_bucket`, `lambda_function_name`, `cloudfront_distribution_id` and `api_url` from `terraform output`.

```bash
./deploy.sh backend    # rebuild lambda.zip and run aws lambda update-function-code
./deploy.sh frontend   # npm run build with VITE_API_URL, s3 sync, CloudFront invalidation
./deploy.sh all        # backend, then frontend
```

Notes on the script as it exists:

- `frontend` mode does not run `npm install`; run it once in `frontend/` first (Step 3).
- `backend` mode packages differently from `build-lambda-pkg.py`: it runs `zip -r backend/lambda.zip /tmp/task-tracker-lambda`, which stores files under `tmp/task-tracker-lambda/` in the archive instead of at the archive root that the handler `lambda_function.lambda_handler` expects. Check the archive layout before relying on this mode. The Step 1 and Step 2 path is the documented way to package and deploy the backend.

## 5. Acceptance Criteria for a Successful Deployment

The deployment is successful when all of the following are true.

**Build and infrastructure**

1. `python build-lambda-pkg.py` finishes without error and `backend/lambda.zip` exists.
2. `terraform apply` completes without error and returns `api_url`, `cloudfront_url`, `s3_bucket`, `cloudfront_distribution_id` and `lambda_function_name`.
3. The S3 bucket, CloudFront distribution, Lambda function and HTTP API exist with the names in section 2.4 and carry the tags `workshop = full-stack`, `autodelete = true` and `date = <created_date>`.
4. The Lambda function uses runtime `python3.12`, handler `lambda_function.lambda_handler`, the provided `lambda_role_arn`, and has the five `PG_*` environment variables set.

**Frontend delivery**

5. `npm run build` completes and `aws s3 sync` uploads the contents of `frontend/dist/` (including `index.html`) to the bucket.
6. The CloudFront invalidation for `/*` is created and completes.
7. Opening `cloudfront_url` loads the Task Tracker Kanban board over HTTPS; an `http://` request is redirected to HTTPS.
8. The bucket's objects are not directly reachable from the public internet; access is through CloudFront only.

**Backend API**

9. `GET <api_url>/tasks` returns HTTP `200` with a JSON body containing a `tasks` array.
10. The `tasks` table exists in the PostgreSQL database after the first API request.
11. `POST <api_url>/tasks` with a `title` returns `201` with the created task, status `todo`.
12. `PUT <api_url>/tasks/<id>` with a new `status` returns `200`, and `DELETE <api_url>/tasks/<id>` returns `200`.

**End-to-end in the browser**

13. The board shows the Todo, In Progress and Done columns with no error message.
14. A task added with title, description and priority appears in Todo and is still there after a page reload.
15. Changing a task's status moves it to the matching column, and the change persists after reload.
16. Deleting a task removes it, and it stays removed after reload.
17. The board is usable at both mobile and desktop widths.
