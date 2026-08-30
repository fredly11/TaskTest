# TaskTest — Multi-tenant SaaS task app (frontend)

TaskTest is a multi-tenant task management SaaS app built as a portfolio project to demonstrate practical AWS cloud engineering: Cognito auth, a serverless API, tenant-aware data access, and a static frontend on S3 + CloudFront.

This repository is the **React / Vite frontend** and the portfolio artifact. The AWS backend (Cognito, API Gateway, Lambda, DynamoDB, S3, CloudFront, IAM, CloudWatch) was provisioned in the AWS console and is **not in this repo**. Infrastructure as Code and a deploy pipeline are listed as future work, not as completed work.

There is **no live demo**. The hosted stack was taken down on purpose to avoid ongoing AWS cost. Review this repository — architecture, frontend code, and this README — rather than a running site.

---

## Architecture

<div align="center">
  <img src="images/Architecture.png" alt="TaskTest SaaS Architecture Diagram" width="850">
</div>

**High-level serverless architecture:**

- **Frontend:** Static React app hosted on Amazon S3, delivered through CloudFront
- **Authentication:** Amazon Cognito (hosted UI / OAuth code flow, protected routes)
- **Backend:** Amazon API Gateway + AWS Lambda (not in this repository)
- **Database:** Amazon DynamoDB with tenant isolation at the application layer
- **Security:** IAM least-privilege roles and bearer-token authorization on API calls

The browser talks to Cognito for sign-in and to API Gateway for teams, lists, and tasks. Lambda enforces tenant scoping and writes to DynamoDB. CloudFront serves the SPA and handles the OAuth callback path.

---

## What this repo contains

| In this repo | Not in this repo |
| --- | --- |
| React (Vite) UI, routing, auth context, API client | Lambda function code |
| Cognito redirect / logout URL helpers | API Gateway, DynamoDB, IAM definitions |
| Architecture diagram and local-dev docs | Terraform / CloudFormation / CDK |
| Frontend `npm ci && npm run build` CI | AWS deploy secrets or a deploy pipeline |

The backend was built in the AWS console. Recreating the stack from this repo alone is not possible.

---

## Why this project

This project shows how I:

- Design a secure, multi-tenant SaaS shape on AWS (teams vs personal lists, tenant-aware API calls)
- Build a React frontend with a service layer instead of scattering `fetch` calls in pages
- Integrate Cognito sign-up / sign-in, OAuth callback handling, and protected routes
- Call a serverless API (API Gateway + Lambda + DynamoDB) with token-based auth
- Work through real auth edge cases (expired tokens, 401 handling, logout against the Cognito hosted UI)

---

## Core features

- **Authentication** — Cognito sign-up / sign-in, OAuth callback, JWT stored in the browser, sign-out through the Cognito logout endpoint
- **Team management** — Create teams, list membership, invite / remove members (owner vs member is enforced on the API)
- **List management** — Personal and team lists, filtered by `teamId` / `tenantId`
- **Task management** — Create, read, and update tasks on a list

Marketing pages (`/features`, `/pricing`, `/contact`) are part of the SPA shell. The working product surface is auth + teams + lists + tasks.

---

## Tech stack

### Frontend (this repo)

- React 18 + Vite
- React Router
- Context API for auth / session
- Service layer for API and registration calls

### AWS backend (console-provisioned, not in this repo)

- Amazon Cognito
- Amazon API Gateway (REST)
- AWS Lambda
- Amazon DynamoDB
- Amazon S3 + CloudFront
- IAM (least-privilege roles)
- CloudWatch (logs and basic alarms)

---

## Architecture highlights

- **Serverless-first:** S3 + CloudFront for the UI keeps cost and ops low and gets a global CDN for free-tier-friendly hosting.
- **Tenant isolation:** The UI always sends tenant / team scope on list and task requests. Isolation is enforced in Lambda and DynamoDB access patterns, not only in the browser.
- **Security:** Cognito issues tokens; the frontend sends `Authorization: Bearer <idToken>` on API calls; a 401 clears local tokens and returns the user to sign-in.
- **Scalability:** API Gateway, Lambda, DynamoDB, and CloudFront scale without a standing server.

Aligned with AWS Well-Architected pillars that this design actually touches: **Security**, **Reliability**, and **Cost Optimization**.

---

## Local development

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env` and fill in your own Cognito and API values. Never commit `.env`.

```bash
cp .env.example .env
```

The app reads Vite `VITE_*` variables for region, Cognito pool / client IDs, and the API base URL. Some source files still contain fallbacks from when the app was hosted; they are not a live environment.

### 3. Run locally

```bash
npm run dev
```

The Vite dev server listens on port 5173. Cognito redirect URIs for localhost are `http://localhost:5173/callback`.

### 4. Production build

```bash
npm run build
```

Output is written to `dist/` (gitignored). Host that folder on S3 behind CloudFront.

---

## Project structure

```
src/pages/       Route-level screens (home, teams, lists, auth, marketing)
src/components/  Shared UI (navbar, footer, list form)
src/services/    API and registration clients
src/contexts/    Auth / session context
src/lib/         Cognito URL helpers (and an unused Amplify config stub)
images/          Architecture diagram
```

---

## Future work (not done)

- Infrastructure as Code (Terraform, CloudFormation, or CDK) for the console-built backend
- GitHub Actions that deploy to S3 / CloudFront (this repo only CI-builds the frontend)
- Real-time updates (AppSync or WebSockets)
- Automated tests and richer CloudWatch dashboards

---

## Author

**William Buechele** — portfolio project for AWS SaaS / cloud engineering.

- Site: [williambuechele.com](https://williambuechele.com)
- GitHub: [github.com/fredly11](https://github.com/fredly11)
- LinkedIn: [linkedin.com/in/william-buechele](https://www.linkedin.com/in/william-buechele)
