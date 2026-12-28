<p align="center">
  <img src="assets/hero.svg" width="100%" alt="Farah Ben Harb · Cloud &amp; DevSecOps Engineering · Kubernetes &amp; Platform Engineering · MLOps &amp; AI Infrastructure · Agentic AI &amp; LLMOps">
</p>

<p align="center">
  <strong>I build cloud platforms that test, deploy and monitor applications and AI models.</strong>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="assets/linkedin.svg" width="146" alt="LinkedIn"></a>
  <a href="https://farah-me.vercel.app/en"><img src="assets/portfolio.svg" width="146" alt="Portfolio"></a>
  <a href="https://github.com/farah-ben-harb"><img src="assets/github.svg" width="146" alt="GitHub"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="assets/email.svg" width="146" alt="Email"></a>
</p>

<p align="center">
  <img src="assets/availability.svg" width="400" alt="Open to 6-month internships · March 2027 · France">
</p>

<p align="center">
  <a href="#featured-projects">Projects</a> &nbsp;·&nbsp;
  <a href="#tech-stack">Tech Stack</a> &nbsp;·&nbsp;
  <a href="#github-analytics">GitHub Analytics</a>
</p>

## About Me

I'm a final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing. I speak French and English at C1 level.

At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop. I focus on securing releases and giving engineers the data they need to diagnose failures.

## Featured Projects

<img src="assets/local-ai.svg" width="100%" alt="LocalVibeCoding AI · LLMOps, NVIDIA GPUs, Claude Code, MCP">

I run Qwen models on two NVIDIA GPUs for local AI-assisted development. The platform connects Claude Code to tools through MCP, with a focus on access control and observability.

<a href="https://github.com/farah-ben-harb/devorecruiter"><img src="assets/devorecruiter.svg" width="100%" alt="DevoRecruiter · Azure, GitOps, DevSecOps, MCP"></a>

I automated delivery for a recruitment assistant on Azure. GitHub Actions checks each service before release, and Argo CD manages K3s deployments. The MCP server asks for confirmation before sensitive operations.

[Repository](https://github.com/farah-ben-harb/devorecruiter) · [GitOps](https://github.com/farah-ben-harb/devorecruiter-gitops) · [Terraform](https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform) · [MCP server](https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra)

<a href="https://github.com/farah-ben-harb/crm-intelligence-mlops"><img src="assets/crm.svg" width="100%" alt="Mini CRM Intelligence · Kubeflow, MLflow, AWS, Terraform"></a>

My FastAPI service classifies synthetic technical profiles. Kubeflow checks model quality before registration in MLflow. I verified the AWS release on an EC2 canary. Production promotion requires approval.

[Repository](https://github.com/farah-ben-harb/crm-intelligence-mlops) · [Kubeflow pipeline](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/pipelines/kubeflow_pipeline.py) · [AWS infrastructure](https://github.com/farah-ben-harb/crm-intelligence-mlops/tree/main/infra/aws) · [Canary validation](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md)

<a href="https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops"><img src="assets/football.svg" width="100%" alt="FootballMatch AI Platform · YOLO11, ByteTrack, MLflow, Grafana"></a>

YOLO11n and ByteTrack detect and track players and balls in match footage. I validated the FastAPI service on K3s and monitored inference latency with Prometheus and Grafana.

[Repository](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops) · [Local RAG assistant](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/docs/phases/phase-08-rag-assistant.md) · [Grafana dashboard](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/helm/footballmatch-ai-platform/dashboards/footballmatch-api.json)

<a href="https://github.com/farah-ben-harb/openstack-heat-infrastructure"><img src="assets/openstack.svg" width="100%" alt="Private Cloud on OpenStack · Heat, Ansible, Kubernetes, Prometheus"></a>

Heat templates define networks and storage for a private cloud lab. Ansible configures Kubernetes, and a FastAPI service scores pod metrics for anomalies. Syntax checks passed. End-to-end deployment validation is pending.

[Repository](https://github.com/farah-ben-harb/openstack-heat-infrastructure) · [Cluster automation](https://github.com/farah-ben-harb/k8s-cluster-automation) · [Alif workloads](https://github.com/farah-ben-harb/Alif.tn-App-k8s) · [Anomaly detection](https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack)

<a href="https://github.com/farah-ben-harb/devsecops-incident-platform"><img src="assets/incident.svg" width="100%" alt="DevSecOps Incident Platform · Jenkins, Trivy, Argo CD, Kubernetes"></a>

For this FastAPI incident tracker, Jenkins scans for leaked secrets and vulnerabilities in dependencies and container images. When delivery is enabled, a successful build publishes to GHCR and updates the GitOps repository for Argo CD.

[Repository](https://github.com/farah-ben-harb/devsecops-incident-platform) · [Jenkinsfile](https://github.com/farah-ben-harb/devsecops-incident-platform/blob/main/Jenkinsfile) · [GitOps Delivery Platform](https://github.com/farah-ben-harb/gitops-delivery-platform)

[Flask Azure DevOps Pipeline](https://github.com/farah-ben-harb/flask-azure-devops-pipeline) · Docker delivery to Azure with Terraform, GitHub Actions and service monitoring.

## Tech Stack

| Specialty | Tools |
| :--- | :--- |
| **Cloud & Infrastructure**<br><img src="assets/stack-cloud.svg" width="150" alt=""> | Azure · AWS · Terraform · Ansible · OpenStack |
| **Containers & Kubernetes**<br><img src="assets/stack-containers.svg" width="150" alt=""> | Docker · Kubernetes · K3s · Helm |
| **DevOps, GitOps & CI/CD**<br><img src="assets/stack-delivery.svg" width="150" alt=""> | GitHub Actions · Jenkins · Argo CD · Git |
| **Security & DevSecOps**<br><img src="assets/stack-security.svg" width="150" alt=""> | Trivy · Gitleaks · Semgrep · Bandit · pip-audit |
| **Observability & SRE**<br><img src="assets/stack-observability.svg" width="150" alt=""> | Prometheus · Grafana · Dynatrace · Alertmanager |
| **MLOps & AI Platform**<br><img src="assets/stack-mlops.svg" width="150" alt=""> | MLflow · Kubeflow Pipelines · OpenCV · scikit-learn |
| **Agentic AI, LLMOps & MCP**<br><img src="assets/stack-agentic.svg" width="150" alt=""> | Claude Code · Qwen · MCP · n8n · Ollama · LangChain |
| **Programming & Backend**<br><img src="assets/stack-backend.svg" width="150" alt=""> | Python · TypeScript · FastAPI · PostgreSQL · NestJS |

## GitHub Analytics

**644 contributions** across 74 active days · Longest streak of **10 days**

[<img src="assets/activity.svg" width="100%" alt="GitHub contributions, December 28, 2025 to December 27, 2026. 644 contributions on 74 active days. Longest streak 10 days. 20 public repositories, 4 stars.">](https://github.com/farah-ben-harb?tab=overview)

[<img src="assets/languages.svg" width="100%" alt="Top languages by bytes. TypeScript 36.8%, Jupyter Notebook 23.0%, Java 21.0%, HTML 7.4%, Python 3.9%, Other 7.9%">](https://github.com/farah-ben-harb?tab=repositories)

<details>
<summary>Language breakdown and snapshot details</summary>

- **Top languages** · TypeScript 36.8%, Jupyter Notebook 23.0%, Java 21.0%, HTML 7.4%, Python 3.9%, Other 7.9%
- **Coverage** · Public repositories by file size, excluding forks and this profile.
- **Activity** · December 28, 2025 to December 27, 2026. The streak counts consecutive days with at least one contribution.

</details>

Snapshot through December 27, 2026 · [Live activity](https://github.com/farah-ben-harb?tab=overview) · [Repositories](https://github.com/farah-ben-harb?tab=repositories)

## Contact

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="assets/linkedin.svg" width="146" alt="LinkedIn"></a>
  <a href="https://farah-me.vercel.app/en"><img src="assets/portfolio.svg" width="146" alt="Portfolio"></a>
  <a href="https://github.com/farah-ben-harb"><img src="assets/github.svg" width="146" alt="GitHub"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="assets/email.svg" width="146" alt="Email"></a>
</p>
