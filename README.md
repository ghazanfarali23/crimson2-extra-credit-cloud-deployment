# Crimson 2 — Extra Credit 2: Cloud Deployment & Cognito Auth

**Course:** Advanced Cloud Management — Harvard Extension School, Spring 2026  
**Group:** Crimson 2 (Ghazanfar · Aaron · Chloe)  
**Purpose:** Standalone deliverable demonstrating **Amazon Cognito–style authentication gating** and **EC2 / AWS deployment documentation** for the MedData capstone. This repo is intentionally small so it can be reviewed and hosted separately; content can later be **merged or cherry-picked** into the full group dashboard.

---

## Main dashboard (merge target)

Full 9-panel capstone (plus Extra Credit 1) lives here:

- **Repository:** https://github.com/ghazanfarali23/crimson2-capstone-dashboard  
- **Live (GitHub Pages):** https://ghazanfarali23.github.io/crimson2-capstone-dashboard/

**Merge workflow:** After this extra credit is graded, copy `index.html` sections / scripts into the main repo’s `index.html`, add `amplify.yml` if using AWS Amplify Hosting, and update the main `README.md` Extra Credit table. If histories diverge, use `git cherry-pick` or a manual file copy—there is no automatic sync between repositories.

---

## What’s in this repo

| File | Description |
|------|-------------|
| `index.html` | Single-page app: login gate + deployment / EC2 documentation panels |
| `amplify.yml` | AWS Amplify Hosting config for static artifacts (root directory) |
| `README.md` | This file |

---

## Amazon Cognito (production wiring)

The UI supports two modes:

1. **Demo mode (default)** — Used when Cognito pool settings are left as placeholders in `index.html`. Sign in with the **demo credentials** printed on the login screen (and in the HTML comments next to `DEMO_USER` / `DEMO_PASS`). This is for local grading and static hosting without a user pool.

2. **Cognito mode** — In `index.html`, set:

   - `COGNITO_CONFIG.region` — e.g. `us-east-1`
   - `COGNITO_CONFIG.userPoolId` — your pool ID
   - `COGNITO_CONFIG.clientId` — app client ID (no client secret for public browser apps)

   Set `USE_COGNITO = true` and ensure the Cognito app client allows **ALLOW_USER_PASSWORD_AUTH** (and appropriate OAuth flows if you switch to Hosted UI later).

   **Typical setup steps:**

   - Create a **User Pool** in Amazon Cognito.
   - Create an **app client** (public) with username/password sign-in enabled.
   - Optionally enforce MFA, password policy, and attributes to match your course requirements.
   - Deploy this site (Amplify, S3 + CloudFront, or EC2 static), and use **HTTPS** in production.

The [Amazon Cognito JavaScript SDK](https://github.com/aws-amplify/amazon-cognito-identity-js) is loaded from a CDN when `USE_COGNITO` is true.

---

## Local preview

Open `index.html` in a browser, or from this directory:

```bash
python3 -m http.server 8080
# Visit http://localhost:8080
```

---

## Hosting on AWS Amplify

Connect this GitHub repository in the Amplify console. The build spec in `amplify.yml` publishes all files from the repository root as static assets—no build command is required.

---

## License / course use

Provided for Harvard Extension School coursework and instructor review.
