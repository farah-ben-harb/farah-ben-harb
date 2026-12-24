<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&amp;color=0:102239,55:203772,100:087775&amp;height=176&amp;text=Farah%20Ben%20Harb&amp;fontColor=FFFFFF&amp;fontSize=66&amp;fontAlignY=49&amp;animation=fadeIn" alt="Farah Ben Harb" width="100%">
</p>

<h3 align="center">Cloud &amp; DevSecOps Engineer<br>MLOps &amp; AI Platform · Kubernetes &amp; Automation</h3>

<p align="center">
  I build pipelines that test, deploy and monitor applications and ML models on Kubernetes.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="https://img.shields.io/badge/LinkedIn-175FA3?style=flat-square" height="27" alt="LinkedIn"></a>
  <a href="https://farah-me.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-087775?style=flat-square&amp;logo=vercel&amp;logoColor=white" height="27" alt="Portfolio"></a>
  <a href="https://github.com/farah-ben-harb"><img src="https://img.shields.io/badge/GitHub-233754?style=flat-square&amp;logo=github&amp;logoColor=white" height="27" alt="GitHub"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="https://img.shields.io/badge/Email-4B4A96?style=flat-square&amp;logo=gmail&amp;logoColor=white" height="27" alt="Email"></a>
</p>

<p align="center">
  <a href="#featured-projects"><strong>Projects</strong></a> &nbsp; / &nbsp; <a href="#tech-stack"><strong>Tech Stack</strong></a> &nbsp; / &nbsp; <a href="#contact"><strong>Contact</strong></a>
</p>

## About Me

I'm a final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing. I speak French and English at C1 level.

At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop. I focus on making releases safer and making failures easier to diagnose.

## Featured Projects

### <img src="https://farah-me.vercel.app/tool-icons/azure.svg" width="25" height="25" alt=""> [DevoRecruiter](https://github.com/farah-ben-harb/devorecruiter) · [GitOps](https://github.com/farah-ben-harb/devorecruiter-gitops)

I automated delivery for an AI assistant that helps recruiters search documents. **GitHub Actions** checks each service before publishing its image. **Helm and Argo CD** deploy to K3s on Azure.

<details>
<summary>MCP permissions and audit logs</summary>

The [Terraform configuration](https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform) defines the Azure host. The [MCP server](https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra) lets Claude Desktop inspect Kubernetes resources and preview Terraform plans. It requires confirmation for sensitive operations and records them in an audit log. Dynatrace monitors the cluster.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/kubeflow.svg" width="25" height="25" alt=""> [Mini CRM Intelligence](https://github.com/farah-ben-harb/crm-intelligence-mlops)

A FastAPI classifier for synthetic technical profiles. **Kubeflow Pipelines** checks model quality before registration in MLflow. The AWS release workflow includes a [verified EC2 canary](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md).

<details>
<summary>Model validation and release approval</summary>

The pipeline checks macro F1 against a threshold. A passing model can be registered under the MLflow candidate alias. Terraform defines the AWS infrastructure, and the release workflow verifies the versioned S3 artifact and the canary API. Production promotion requires explicit approval.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/opencv.svg" width="25" height="25" alt=""> [FootballMatch AI Platform](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops)

**YOLO11n and ByteTrack** detect and track players and balls in match footage. I validated the Dockerized FastAPI service on K3s and monitored inference latency with Prometheus and Grafana.

<details>
<summary>Local RAG with pgvector and Ollama</summary>

MLflow tracks experiments and annotated videos. The [optional RAG assistant](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/docs/phases/phase-08-rag-assistant.md) indexes completed match summaries in PostgreSQL with pgvector. Ollama generates answers with references to the retrieved summaries.

</details>

### <img src="https://cdn.simpleicons.org/claude/D97757" width="25" height="25" alt=""> LocalVibeCoding AI

I run **Qwen models on two NVIDIA GPUs** for local AI-assisted development. The platform connects Claude Code to tools through MCP, with a focus on access control and observability.

### <img src="https://farah-me.vercel.app/tool-icons/jenkins.svg" width="25" height="25" alt=""> [DevSecOps Incident Platform](https://github.com/farah-ben-harb/devsecops-incident-platform) · [GitOps Delivery Platform](https://github.com/farah-ben-harb/gitops-delivery-platform)

A FastAPI and PostgreSQL incident tracker. **Jenkins** checks for leaked secrets and vulnerable dependencies before an optional release. **Argo CD** syncs Kubernetes manifests, and Grafana displays API health metrics from Prometheus.

<details>
<summary>Jenkins release gates</summary>

Gitleaks scans for secrets and Trivy scans the filesystem and container image. OWASP Dependency-Check is optional. Jenkins only publishes to GHCR and updates GitOps when delivery is enabled and the build succeeds. Image tags identify the source commit.

</details>

### <img src="https://farah-me.vercel.app/tool-icons/openstack.svg" width="25" height="25" alt=""> [Private Cloud on OpenStack](https://github.com/farah-ben-harb/openstack-heat-infrastructure)

**Heat** defines networks and block storage. [Ansible playbooks](https://github.com/farah-ben-harb/k8s-cluster-automation) configure Kubernetes and monitoring for [Alif workloads](https://github.com/farah-ben-harb/Alif.tn-App-k8s). A separate [anomaly detection API](https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack) scores pod metrics from Prometheus.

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

[LinkedIn](https://www.linkedin.com/in/farah-ben-harb-b26845313/) · [Portfolio](https://farah-me.vercel.app/en) · [GitHub](https://github.com/farah-ben-harb) · [Email](mailto:benharbfarah85@gmail.com)
