<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=soft&amp;color=0:142566,42:5133B7,75:872DAB,100:C63178&amp;height=145&amp;text=Farah%20Ben%20Harb&amp;fontColor=FFFFFF&amp;fontSize=66&amp;fontAlignY=50&amp;animation=fadeIn" alt="Farah Ben Harb" width="100%">
</p>

<h3 align="center">Cloud &amp; DevSecOps Engineer</h3>

<p align="center">
  <strong>MLOps &amp; AI Platform · Kubernetes &amp; Automation</strong><br>
  I build pipelines that test, deploy and monitor applications and ML models on Kubernetes.
</p>

<p align="center">
  <a href="#featured-projects"><img src="https://img.shields.io/badge/Projects-2159B2?style=flat-square&amp;logo=github&amp;logoColor=white" alt="Projects" height="25"></a>
  <a href="#tech-stack"><img src="https://img.shields.io/badge/Tech%20Stack-7134AF?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" alt="Tech Stack" height="25"></a>
  <a href="#contact"><img src="https://img.shields.io/badge/Contact-A32070?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Contact" height="25"></a>
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/">LinkedIn</a> &nbsp;·&nbsp;
  <a href="https://farah-me.vercel.app/en">Portfolio</a> &nbsp;·&nbsp;
  <a href="https://github.com/farah-ben-harb">GitHub</a> &nbsp;·&nbsp;
  <a href="mailto:benharbfarah85@gmail.com">Email</a>
</p>

## About Me

I'm a final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing. I speak French and English at C1 level.

At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop. My focus is on safer releases and faster troubleshooting.

## Featured Projects

### <img src="https://farah-me.vercel.app/tool-icons/azure.svg" width="25" height="25" alt=""> [DevoRecruiter](https://github.com/farah-ben-harb/devorecruiter)

I automated delivery for an AI assistant that helps recruiters search documents. **GitHub Actions** checks each service before publishing its image. **Helm and Argo CD** deploy to K3s on Azure.

<p>
  <a href="https://github.com/farah-ben-harb/devorecruiter-gitops"><img src="https://img.shields.io/badge/GitOps-493AC1?style=flat-square&amp;logo=argo&amp;logoColor=white" alt="GitOps" height="22"></a>
  <a href="https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform"><img src="https://img.shields.io/badge/Terraform-7134AF?style=flat-square&amp;logo=terraform&amp;logoColor=white" alt="Terraform" height="22"></a>
  <a href="https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra"><img src="https://img.shields.io/badge/MCP%20server-A32070?style=flat-square&amp;logo=modelcontextprotocol&amp;logoColor=white" alt="MCP server" height="22"></a>
</p>

<details>
<summary>MCP permissions and audit logs</summary>

Terraform defines the Azure host. The MCP server lets Claude Desktop inspect Kubernetes resources and preview Terraform plans. It requires confirmation for sensitive operations and records them in an audit log. Dynatrace monitors the cluster.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/kubeflow.svg" width="25" height="25" alt=""> [Mini CRM Intelligence](https://github.com/farah-ben-harb/crm-intelligence-mlops)

A FastAPI classifier for synthetic technical profiles. **Kubeflow Pipelines** checks model quality before registration in MLflow. I verified the AWS release workflow on an EC2 canary.

<p>
  <a href="https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md"><img src="https://img.shields.io/badge/EC2%20canary-2159B2?style=flat-square" alt="EC2 canary" height="22"></a>
  <a href="https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/pipelines/kubeflow_pipeline.py"><img src="https://img.shields.io/badge/Kubeflow%20pipeline-7134AF?style=flat-square" alt="Kubeflow pipeline" height="22"></a>
</p>

<details>
<summary>Model validation and release approval</summary>

The pipeline checks macro F1 against a threshold. A passing model can be registered under the MLflow candidate alias. Terraform defines the AWS infrastructure, and the release workflow verifies the versioned S3 artifact and the canary API. Production promotion requires explicit approval.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/opencv.svg" width="25" height="25" alt=""> [FootballMatch AI Platform](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops)

**YOLO11n and ByteTrack** detect and track players and balls in match footage. I validated the Dockerized FastAPI service on K3s and monitored inference latency with Prometheus and Grafana.

<p>
  <a href="https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/docs/phases/phase-08-rag-assistant.md"><img src="https://img.shields.io/badge/RAG%20assistant-A32070?style=flat-square&amp;logo=ollama&amp;logoColor=white" alt="RAG assistant" height="22"></a>
  <a href="https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/helm/footballmatch-ai-platform/dashboards/footballmatch-api.json"><img src="https://img.shields.io/badge/Grafana%20dashboard-186778?style=flat-square&amp;logo=grafana&amp;logoColor=white" alt="Grafana dashboard" height="22"></a>
</p>

<details>
<summary>Local RAG with pgvector and Ollama</summary>

MLflow tracks experiments and annotated videos. The optional RAG assistant indexes completed match summaries in PostgreSQL with pgvector. Ollama generates answers with references to the retrieved summaries.

</details>

### <img src="https://cdn.simpleicons.org/claude/D97757" width="25" height="25" alt=""> LocalVibeCoding AI

I run **Qwen models on two NVIDIA GPUs** for local AI-assisted development. The platform connects Claude Code to tools through MCP, with a focus on access control and observability.

### <img src="https://farah-me.vercel.app/tool-icons/jenkins.svg" width="25" height="25" alt=""> [DevSecOps Incident Platform](https://github.com/farah-ben-harb/devsecops-incident-platform)

A FastAPI and PostgreSQL incident tracker. **Jenkins** checks for leaked secrets and vulnerable dependencies before an optional release. **Argo CD** syncs Kubernetes manifests, and Grafana displays API health metrics from Prometheus.

<p>
  <a href="https://github.com/farah-ben-harb/devsecops-incident-platform/blob/main/Jenkinsfile"><img src="https://img.shields.io/badge/Jenkins%20pipeline-2159B2?style=flat-square&amp;logo=jenkins&amp;logoColor=white" alt="Jenkins pipeline" height="22"></a>
  <a href="https://github.com/farah-ben-harb/gitops-delivery-platform"><img src="https://img.shields.io/badge/GitOps%20Delivery%20Platform-493AC1?style=flat-square&amp;logo=argo&amp;logoColor=white" alt="GitOps Delivery Platform" height="22"></a>
</p>

<details>
<summary>Jenkins release gates</summary>

Gitleaks scans for secrets and Trivy scans the filesystem and container image. OWASP Dependency-Check is optional. Jenkins only publishes to GHCR and updates GitOps when delivery is enabled and the build succeeds. Image tags identify the source commit.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/openstack.svg" width="25" height="25" alt=""> [Private Cloud on OpenStack](https://github.com/farah-ben-harb/openstack-heat-infrastructure)

**Heat** defines networks and block storage. Ansible configures Kubernetes and monitoring for Alif workloads. A separate anomaly detection API scores pod metrics from Prometheus.

<p>
  <a href="https://github.com/farah-ben-harb/k8s-cluster-automation"><img src="https://img.shields.io/badge/Ansible-2159B2?style=flat-square&amp;logo=ansible&amp;logoColor=white" alt="Ansible" height="22"></a>
  <a href="https://github.com/farah-ben-harb/Alif.tn-App-k8s"><img src="https://img.shields.io/badge/Alif%20workloads-493AC1?style=flat-square&amp;logo=kubernetes&amp;logoColor=white" alt="Alif workloads" height="22"></a>
  <a href="https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack"><img src="https://img.shields.io/badge/Anomaly%20detection-A32070?style=flat-square&amp;logo=prometheus&amp;logoColor=white" alt="Anomaly detection" height="22"></a>
</p>

The Heat template and Ansible playbooks passed syntax checks. End-to-end deployment validation is pending.

[Flask Azure DevOps Pipeline](https://github.com/farah-ben-harb/flask-azure-devops-pipeline) · Docker delivery to Azure with Terraform, GitHub Actions and service monitoring.

## Tech Stack

| Specialty | Technologies |
| :--- | :--- |
| **Cloud & Infrastructure**<br><img src="https://farah-me.vercel.app/tool-icons/azure.svg" alt="Azure" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/amazonwebservices.svg" alt="AWS" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/terraform.svg" alt="Terraform" width="24" height="24"> <img src="https://cdn.simpleicons.org/ansible/EE0000" alt="Ansible" width="24" height="24"> | Azure · AWS (S3, EC2, ECR) · OpenStack Heat · Terraform · Ansible |
| **Kubernetes & GitOps**<br><img src="https://farah-me.vercel.app/tool-icons/docker.svg" alt="Docker" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/kubernetes.svg" alt="Kubernetes" width="24" height="24"> <img src="https://cdn.simpleicons.org/helm/4666D3" alt="Helm" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/argocd.svg" alt="Argo CD" width="24" height="24"> | Docker · Docker Compose · Kubernetes · K3s · Helm · Kustomize · Argo CD |
| **CI/CD & DevSecOps**<br><img src="https://farah-me.vercel.app/tool-icons/githubactions.svg" alt="GitHub Actions" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/jenkins.svg" alt="Jenkins" width="24" height="24"> <img src="https://cdn.simpleicons.org/trivy/3385CE" alt="Trivy" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/pytest.svg" alt="pytest" width="24" height="24"> | GitHub Actions · Jenkins · Trivy · Gitleaks · Semgrep · Bandit · pytest |
| **Observability & SRE**<br><img src="https://farah-me.vercel.app/tool-icons/prometheus.svg" alt="Prometheus" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/grafana.svg" alt="Grafana" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/dynatrace.svg" alt="Dynatrace" width="24" height="24"> | Prometheus · Grafana · Dynatrace · Alertmanager · ServiceMonitor |
| **MLOps & Vision**<br><img src="https://cdn.simpleicons.org/mlflow/367EB3" alt="MLflow" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/kubeflow.svg" alt="Kubeflow" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/opencv.svg" alt="OpenCV" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/scikitlearn.svg" alt="scikit-learn" width="24" height="24"> | MLflow · Kubeflow Pipelines · OpenCV · scikit-learn · YOLO11 · ByteTrack |
| **LLMOps & Agentic AI**<br><img src="https://cdn.simpleicons.org/claude/D97757" alt="Claude Code" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/n8n.svg" alt="n8n" width="24" height="24"> <img src="https://cdn.simpleicons.org/ollama/8D68BD" alt="Ollama" width="24" height="24"> <img src="https://cdn.simpleicons.org/langchain/25937D" alt="LangChain" width="24" height="24"> | Claude Code · Qwen · MCP · n8n · Ollama · LangChain · RAG · pgvector |
| **Development**<br><img src="https://farah-me.vercel.app/tool-icons/python.svg" alt="Python" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/typescript.svg" alt="TypeScript" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/fastapi.svg" alt="FastAPI" width="24" height="24"> <img src="https://farah-me.vercel.app/tool-icons/postgresql.svg" alt="PostgreSQL" width="24" height="24"> | Python · TypeScript · Java · Bash · FastAPI · Flask · NestJS · Angular · PostgreSQL |

## GitHub Activity

[Contribution history](https://github.com/farah-ben-harb?tab=overview) · [Repositories and languages](https://github.com/farah-ben-harb?tab=repositories)

## Contact

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="https://img.shields.io/badge/LinkedIn-2159B2?style=flat-square" alt="LinkedIn" height="25"></a>
  <a href="https://farah-me.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-7134AF?style=flat-square&amp;logo=vercel&amp;logoColor=white" alt="Portfolio" height="25"></a>
  <a href="https://github.com/farah-ben-harb"><img src="https://img.shields.io/badge/GitHub-33436B?style=flat-square&amp;logo=github&amp;logoColor=white" alt="GitHub" height="25"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="https://img.shields.io/badge/Email-A32070?style=flat-square&amp;logo=gmail&amp;logoColor=white" alt="Email" height="25"></a>
</p>
