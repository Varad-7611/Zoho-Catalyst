# 🏏 Live Cricket Score – *AI-Powered Cloud Infrastructure & DevOps Automation*

A lightweight live cricket score application built using **HTML, CSS, JavaScript, and Python Flask**, integrating real-time cricket match data through the Cricbuzz API (RapidAPI).

But this project goes beyond displaying cricket scores.

The main focus is building and deploying a production-oriented backend infrastructure using **Zoho Catalyst, automated CI/CD, cloud monitoring, and MCP-powered infrastructure management through OpenAI Codex.**

The objective was to explore how cloud infrastructure can be deployed, monitored, and managed efficiently while optimizing operational costs.

---

## 🌐 Live Deployment

| Component | Deployment |
|---|---|
| Frontend | [Catalyst Slate](https://cricket-frontend-lmzgzuds.onslate.in) |
| Backend API | [Catalyst AppSail](https://cricket-api-50047246450.development.catalystappsail.in) |
| API Health Check | [Check API Status](https://cricket-api-50047246450.development.catalystappsail.in/health) |
| Cloud Platform | Zoho Catalyst |
| Environment | Development |

---

## 🚀 What Makes This Project Different?

Most basic cricket score applications focus only on fetching and displaying match information.

I took this project further by implementing a cloud deployment and infrastructure management workflow.

### 1. Cloud Deployment with Zoho Catalyst

- Deployed the frontend independently using **Catalyst Slate**.
- Hosted the Python Flask backend using **Catalyst AppSail**.
- Configured the application to run in the required cloud environment.
- Managed backend deployment independently from frontend deployment.
- Used environment variables to securely manage external API credentials.

### 2. Automated CI/CD with GitHub Actions

Implemented an automated deployment pipeline connecting GitHub with Zoho Catalyst.

- Configured GitHub Actions to deploy backend changes automatically when changes are pushed to the `main` branch.
- Integrated Catalyst CLI authentication using GitHub Actions Secrets.
- Added manual deployment support through GitHub Actions.
- Implemented post-deployment health checks.
- Automatically validates the backend `/health` endpoint after deployment.
- Prevents successful pipeline completion when the health check fails.

**Result:** Reduced manual deployment effort and established a repeatable deployment process.

### 3. MCP-Powered Cloud Management Using Codex

One of the most interesting parts of this project is the integration of **Zoho Catalyst MCP with OpenAI Codex**.

Instead of depending entirely on manual cloud-console operations, I connected the Catalyst MCP server to Codex and authorized access to my Catalyst account.

This enables AI-assisted infrastructure operations through supported MCP tools.

Key implementation highlights:

- Connected Zoho Catalyst MCP to Codex.
- Authenticated the MCP server with my Catalyst account.
- Configured the appropriate Zoho data center.
- Enabled Codex to inspect available Catalyst projects and supported service information.
- Used AI-assisted workflows to interact with cloud infrastructure and troubleshoot deployment-related issues.

This demonstrates how Model Context Protocol (MCP) can connect AI development tools with real cloud infrastructure management systems.

### 4. Cost Optimization & On-Demand Infrastructure

A major objective was to avoid unnecessary cloud resource consumption.

- Configured the AppSail deployment with the intended runtime and server configuration.
- Used the platform's instance management and scaling capabilities to avoid keeping unnecessary compute resources active, where supported by the configured scaling policy.
- Designed the deployment around demand-driven resource utilization.
- Used lightweight Flask APIs to minimize backend overhead.

**Key idea:** Use cloud resources according to application demand rather than unnecessarily maintaining continuously active infrastructure.

This approach helps reduce avoidable compute consumption and makes the deployment more cost-conscious.

### 5. Cloud Monitoring & Health Checks

Implemented backend monitoring using Zoho Catalyst.

- Monitored AppSail instances through Catalyst Console.
- Used the `/health` endpoint to verify backend availability.
- Checked application execution history and instance analytics.
- Used Catalyst Logs to investigate backend errors and deployment issues.
- Monitored the frontend separately through Catalyst Slate.

---

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask |
| External API | Cricbuzz API (RapidAPI) |
| Cloud Platform | Zoho Catalyst |
| Frontend Hosting | Catalyst Slate |
| Backend Hosting | Catalyst AppSail |
| CI/CD | GitHub Actions |
| AI Development | OpenAI Codex |
| AI Infrastructure Integration | Model Context Protocol (MCP) |
| Monitoring | Catalyst AppSail Analytics, Catalyst Logs |
| Security | Environment Variables, GitHub Actions Secrets |

---

## ✨ Application Features

- Live cricket match information.
- Recent and upcoming match listings.
- Match details and scorecards.
- Ball-by-ball commentary.
- Flask REST API architecture.
- Independent frontend and backend deployment.
- Backend health monitoring.

---

## 🏗️ System Architecture

```mermaid
flowchart TD
    A[User / Browser] --> B[Catalyst Slate]
    B --> C[Python Flask API]
    C --> D[Cricbuzz API - RapidAPI]

    E[GitHub Repository] --> F[GitHub Actions]
    F --> G[Catalyst CLI]
    G --> H[Catalyst AppSail]

    I[OpenAI Codex] <--> J[Zoho Catalyst MCP]
    J <--> K[Catalyst Management]

    H --> L[AppSail Instances]
    L --> M[Analytics & Logs]
    N[Health Check] --> H
```

**Architecture explanation:**

1. Users access the frontend hosted on Catalyst Slate.
2. The frontend communicates with the Flask backend hosted on AppSail.
3. The backend retrieves cricket information through the Cricbuzz API.
4. GitHub Actions automates backend deployment to Catalyst.
5. Codex connects to Catalyst through MCP for supported infrastructure management operations.
6. AppSail analytics, logs, and health checks support operational monitoring.

---

## 📂 Project Structure

```text
Live-Cricket-Score/
│
├── cricket-api/
│   ├── app.py
│   ├── requirements.txt
│   ├── static/
│   ├── templates/
│   └── OPERATIONS.md
│
├── .github/
│   └── workflows/
│       └── deploy-catalyst.yml
│
└── README.md
```

---

## ⚙️ Local Installation

### Prerequisites

- Python 3.12
- Git
- RapidAPI account with Cricbuzz API access

### 1. Clone the repository

```bash
git clone YOUR_REPOSITORY_URL
cd Live-Cricket-Score
```

### 2. Create a virtual environment

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r cricket-api/requirements.txt
```

### 4. Configure environment variables

Create a `.env` file inside the `cricket-api` directory.

```env
RAPIDAPI_KEY=your_rapidapi_key
RAPIDAPI_HOST=cricbuzz-cricket.p.rapidapi.com
```

Never commit your actual API credentials.

### 5. Start the Flask application

```bash
python cricket-api/app.py
```

The backend will run locally using the configured Flask port.

---

## 🔐 Deployment Configuration

To configure automated deployment:

1. Generate a Catalyst CLI authentication token.
2. Add `CATALYST_TOKEN` to GitHub Actions Secrets.
3. Configure `RAPIDAPI_KEY` and `RAPIDAPI_HOST` in the AppSail runtime environment.
4. Push backend changes to the `main` branch.
5. Open GitHub Actions and monitor the deployment workflow.
6. Verify deployment using the `/health` endpoint.

**Security considerations:**

- API credentials are stored outside the source code.
- GitHub Actions Secrets protect deployment authentication.
- Production and Development environments should have separate deployment configurations.
- Sensitive configuration files must never be committed.

---

## 📊 Engineering Highlights

| Area | Implementation |
|---|---|
| Backend Development | Python Flask REST APIs |
| Cloud Architecture | Independent frontend and backend hosting |
| Automation | GitHub Actions CI/CD |
| Infrastructure Integration | Zoho Catalyst MCP + Codex |
| Deployment Validation | Automated health checks |
| Monitoring | AppSail analytics and Catalyst Logs |
| Cost Awareness | Demand-based resource utilization |
| API Integration | Cricbuzz through RapidAPI |
| Security | Secrets and environment-based configuration |

---

## 🎯 Key Learnings

Through this project, I gained practical experience in:

- Deploying Python applications to cloud infrastructure.
- Designing independent frontend and backend deployment workflows.
- Implementing CI/CD pipelines using GitHub Actions.
- Integrating MCP with an AI development assistant.
- Managing cloud infrastructure through AI-assisted workflows.
- Monitoring deployed services and investigating runtime issues.
- Understanding cloud instance scaling and infrastructure cost optimization.
- Managing API credentials securely in production-oriented environments.

---

---

**Built to explore more than application development — combining backend engineering, cloud infrastructure, CI/CD automation, AI-assisted operations, and cost-conscious deployment.**
