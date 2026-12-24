<h1 align="center">Farah Ben Harb</h1>

<p align="center">
  <strong>Cloud &amp; DevSecOps Engineer | MLOps &amp; AI Platform | Kubernetes &amp; Automation</strong>
</p>

<p align="center">
  I build pipelines that test, deploy and monitor applications and ML models on Kubernetes.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="https://img.shields.io/badge/LinkedIn-0969DA?style=flat-square" height="24" alt="LinkedIn"></a>
  <a href="https://farah-me.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-0B7268?style=flat-square&amp;logo=vercel&amp;logoColor=white" height="24" alt="Portfolio"></a>
  <a href="https://github.com/farah-ben-harb"><img src="https://img.shields.io/badge/GitHub-39465B?style=flat-square&amp;logo=github&amp;logoColor=white" height="24" alt="GitHub"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="https://img.shields.io/badge/Email-5C4B9D?style=flat-square&amp;logo=gmail&amp;logoColor=white" height="24" alt="Email"></a>
</p>

<p align="center">
  <a href="#featured-projects">Featured Projects</a> · <a href="#tech-stack">Tech Stack</a> · <a href="#contact">Contact</a>
</p>

## About Me

I'm a final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing. I speak French and English at C1 level.

At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop. I'm interested in platform engineering and SRE, particularly how teams can detect failures early and roll back safely.

## Featured Projects

### [DevoRecruiter](https://github.com/farah-ben-harb/devorecruiter) · [GitOps](https://github.com/farah-ben-harb/devorecruiter-gitops)

I automated delivery for an AI assistant that helps recruiters search documents. GitHub Actions checks each service before publishing its image. Helm and Argo CD deploy to K3s on Azure, with Dynatrace monitoring.

[Azure infrastructure with Terraform](https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform) · [MCP server with approval checks](https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra)

### [Mini CRM Intelligence](https://github.com/farah-ben-harb/crm-intelligence-mlops)

A FastAPI classifier for synthetic technical profiles. Kubeflow Pipelines checks the model's macro F1 score before registering a candidate in MLflow. The AWS release workflow uses Terraform, versioned S3 artifacts and a [verified EC2 canary](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md). Production promotion requires approval.

### [FootballMatch AI Platform](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops)

YOLO11n detects players and balls in match footage, and ByteTrack follows them across frames. FastAPI manages video jobs and MLflow records experiments. An [optional RAG assistant](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/docs/phases/phase-08-rag-assistant.md) answers questions about match summaries. I validated the Dockerized service on K3s and monitored inference latency with Prometheus and Grafana.

### LocalVibeCoding AI

A local LLMOps platform for AI-assisted development. I run Qwen models on two NVIDIA GPUs and connect Claude Code to tools through MCP, with a focus on access control and observability.

### [DevSecOps Incident Platform](https://github.com/farah-ben-harb/devsecops-incident-platform) · [GitOps Delivery Platform](https://github.com/farah-ben-harb/gitops-delivery-platform)

A FastAPI and PostgreSQL incident tracker. The Jenkins pipeline checks for leaked secrets and vulnerable dependencies before an optional release. Argo CD syncs Kubernetes manifests, and Grafana displays API health metrics from Prometheus.

### [Private Cloud on OpenStack](https://github.com/farah-ben-harb/openstack-heat-infrastructure)

Heat defines networks and block storage. [Ansible playbooks](https://github.com/farah-ben-harb/k8s-cluster-automation) configure Kubernetes and monitoring for [Alif workloads](https://github.com/farah-ben-harb/Alif.tn-App-k8s). A separate [anomaly detection API](https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack) scores pod metrics from Prometheus. The Heat template and Ansible playbooks passed syntax checks. End-to-end deployment validation is pending.

[Flask Azure DevOps Pipeline](https://github.com/farah-ben-harb/flask-azure-devops-pipeline) · Docker delivery to Azure with Terraform, GitHub Actions and service monitoring.

## Tech Stack

| Area | Technologies |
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
