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

<a name="tech-stack"></a>

## 🛠️ Tech Stack & Tools

<h3 align="center">☁️ Cloud &amp; Infrastructure</h3>

<p align="center">
  <img src="assets/tools/aws.svg" width="44" height="44" alt="AWS" title="AWS">&nbsp;<img src="assets/tools/azure.svg" width="44" height="44" alt="Microsoft Azure" title="Microsoft Azure">&nbsp;<img src="assets/tools/openstack.svg" width="44" height="44" alt="OpenStack" title="OpenStack">&nbsp;<img src="assets/tools/terraform.svg" width="44" height="44" alt="Terraform" title="Terraform">&nbsp;<img src="assets/tools/ansible.svg" width="44" height="44" alt="Ansible" title="Ansible">&nbsp;<img src="assets/tools/linux-tux.svg" width="44" height="44" alt="Linux" title="Linux">
</p>

<h3 align="center">☸️ Containers &amp; Platform Engineering</h3>

<p align="center">
  <img src="assets/tools/docker.svg" width="44" height="44" alt="Docker" title="Docker">&nbsp;&nbsp;&nbsp;<img src="assets/tools/kubernetes.svg" width="44" height="44" alt="Kubernetes" title="Kubernetes">&nbsp;&nbsp;&nbsp;<img src="assets/tools/k3s.svg" width="44" height="44" alt="K3s" title="K3s">&nbsp;&nbsp;&nbsp;<img src="assets/tools/helm.svg" width="44" height="44" alt="Helm" title="Helm">&nbsp;&nbsp;&nbsp;<img src="assets/tools/argocd.svg" width="44" height="44" alt="Argo CD" title="Argo CD">&nbsp;&nbsp;&nbsp;<img src="assets/tools/kustomize.svg" width="96" height="44" alt="Kustomize" title="Kustomize">&nbsp;&nbsp;&nbsp;<img src="assets/tools/git.svg" width="44" height="44" alt="Git" title="Git">
</p>

<h3 align="center">🔄 CI/CD &amp; DevSecOps</h3>

<p align="center">
  <img src="assets/tools/githubactions.svg" width="44" height="44" alt="GitHub Actions" title="GitHub Actions">&nbsp;&nbsp;&nbsp;<img src="assets/tools/jenkins.svg" width="44" height="44" alt="Jenkins" title="Jenkins">&nbsp;&nbsp;&nbsp;<img src="assets/tools/ghcr.svg" width="65" height="44" alt="GHCR" title="GHCR">&nbsp;&nbsp;&nbsp;<img src="assets/tools/trivy.svg" width="44" height="44" alt="Trivy" title="Trivy">&nbsp;&nbsp;&nbsp;<img src="assets/tools/gitleaks.svg" width="82" height="44" alt="Gitleaks" title="Gitleaks">&nbsp;&nbsp;&nbsp;<img src="assets/tools/semgrep.svg" width="88" height="44" alt="Semgrep" title="Semgrep">&nbsp;&nbsp;&nbsp;<img src="assets/tools/bandit.svg" width="70" height="44" alt="Bandit" title="Bandit">
</p>

<h3 align="center">📊 Observability &amp; SRE</h3>

<p align="center">
  <img src="assets/tools/prometheus.svg" width="44" height="44" alt="Prometheus" title="Prometheus">&nbsp;&nbsp;&nbsp;<img src="assets/tools/grafana.svg" width="44" height="44" alt="Grafana" title="Grafana">&nbsp;&nbsp;&nbsp;<img src="assets/tools/dynatrace.svg" width="44" height="44" alt="Dynatrace" title="Dynatrace">&nbsp;&nbsp;&nbsp;<img src="assets/tools/aws-cloudwatch.svg" width="44" height="44" alt="AWS CloudWatch" title="AWS CloudWatch">
</p>

<h3 align="center">🤖 MLOps &amp; AI Platform</h3>

<p align="center">
  <img src="assets/tools/python.svg" width="44" height="44" alt="Python" title="Python">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/pytorch.svg" width="44" height="44" alt="PyTorch" title="PyTorch">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/scikitlearn.svg" width="44" height="44" alt="Scikit-learn" title="Scikit-learn">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/mlflow.svg" width="44" height="44" alt="MLflow" title="MLflow">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/kubeflow.svg" width="44" height="44" alt="Kubeflow" title="Kubeflow">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/ollama.svg" width="44" height="44" alt="Ollama" title="Ollama">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/vllm-color.svg" width="44" height="44" alt="vLLM" title="vLLM">&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/litellm.svg" width="78" height="44" alt="LiteLLM" title="LiteLLM">
</p>

<h3 align="center">🧠 Agentic AI &amp; LLMOps</h3>

<p align="center">
  <img src="assets/tools/claudecode-color.svg" width="44" height="44" alt="Claude Code" title="Claude Code">&nbsp;&nbsp;&nbsp;<img src="assets/tools/modelcontextprotocol.svg" width="44" height="44" alt="MCP" title="MCP">&nbsp;&nbsp;&nbsp;<img src="assets/tools/qwen-color.svg" width="44" height="44" alt="Qwen" title="Qwen">&nbsp;&nbsp;&nbsp;<img src="assets/tools/rag.svg" width="54" height="44" alt="RAG" title="RAG">&nbsp;&nbsp;&nbsp;<img src="assets/tools/sentence-transformers.svg" width="176" height="44" alt="Sentence Transformers" title="Sentence Transformers">&nbsp;&nbsp;&nbsp;<img src="assets/tools/pgvector.svg" width="88" height="44" alt="pgvector" title="pgvector">
</p>

<h3 align="center">💻 Backend &amp; Software Engineering</h3>

<p align="center">
  <img src="assets/tools/fastapi.svg" width="44" height="44" alt="FastAPI" title="FastAPI">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/flask.svg" width="44" height="44" alt="Flask" title="Flask">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/typescript.svg" width="44" height="44" alt="TypeScript" title="TypeScript">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/angular.svg" width="44" height="44" alt="Angular" title="Angular">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/nestjs.svg" width="44" height="44" alt="NestJS" title="NestJS">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/postgresql.svg" width="44" height="44" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;<img src="assets/tools/bash.svg" width="44" height="44" alt="Bash" title="Bash">
</p>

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
