# Farah Ben Harb

**Cloud & DevSecOps Engineer** · MLOps & AI Platform · Kubernetes & Automation

I build cloud platforms that take applications and ML models from testing to deployment and monitoring.

[LinkedIn](https://www.linkedin.com/in/farah-ben-harb-b26845313/) · [Portfolio](https://farah-me.vercel.app/en) · [GitHub](https://github.com/farah-ben-harb) · [Email](mailto:benharbfarah85@gmail.com)

## Featured Projects

| Project | What I built |
| :--- | :--- |
| **[DevoRecruiter](https://github.com/farah-ben-harb/devorecruiter)** | Automated delivery to K3s on Azure, with security checks and an MCP server for infrastructure operations. |
| **[Mini CRM Intelligence](https://github.com/farah-ben-harb/crm-intelligence-mlops)** | A model quality gate in Kubeflow, MLflow registration and a verified AWS canary release. |
| **[FootballMatch AI Platform](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops)** | A video analysis API with YOLO11n, ByteTrack and an optional local RAG assistant. |
| **LocalVibeCoding AI** | A local Qwen platform on two NVIDIA GPUs with Claude Code and MCP. |
| **[DevSecOps Incident Platform](https://github.com/farah-ben-harb/devsecops-incident-platform)** | A Jenkins pipeline with security checks and optional delivery through Argo CD on Kubernetes. |
| **[Private Cloud on OpenStack](https://github.com/farah-ben-harb/openstack-heat-infrastructure)** | Heat templates for networks and storage, Ansible playbooks and pod anomaly detection. |

<details>
<summary>Project resources and validation notes</summary>

- **DevoRecruiter** · [GitOps](https://github.com/farah-ben-harb/devorecruiter-gitops) · [Terraform](https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform) · [MCP server](https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra)  
  The MCP server requires confirmation for sensitive operations and records them in an audit log.
- **Mini CRM Intelligence** · [Kubeflow pipeline](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/pipelines/kubeflow_pipeline.py) · [EC2 canary](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md)  
  The classifier uses synthetic profiles. The pipeline checks macro F1 before registering a candidate in MLflow. Production promotion requires approval.
- **FootballMatch AI Platform** · [RAG assistant](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/docs/phases/phase-08-rag-assistant.md) · [Grafana dashboard](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops/blob/main/helm/footballmatch-ai-platform/dashboards/footballmatch-api.json)  
  I validated the Dockerized FastAPI service on K3s and monitored inference latency with Prometheus and Grafana.
- **DevSecOps Incident Platform** · [Jenkins pipeline](https://github.com/farah-ben-harb/devsecops-incident-platform/blob/main/Jenkinsfile) · [GitOps Delivery Platform](https://github.com/farah-ben-harb/gitops-delivery-platform)  
  Gitleaks and Trivy scan the code and image. Jenkins requires a successful build and explicit release enablement to publish to GHCR and update GitOps.
- **Private Cloud on OpenStack** · [Ansible](https://github.com/farah-ben-harb/k8s-cluster-automation) · [Alif workloads](https://github.com/farah-ben-harb/Alif.tn-App-k8s) · [Anomaly detection](https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack)  
  The Heat template and Ansible playbooks passed syntax checks. End-to-end deployment validation is pending.
- **[Flask Azure DevOps Pipeline](https://github.com/farah-ben-harb/flask-azure-devops-pipeline)** · Docker delivery to Azure with Terraform, GitHub Actions and service monitoring.

</details>

## About Me

Final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing. French and English (C1).

At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop.

## Tech Stack

| Specialty | Technologies |
| :--- | :--- |
| **Cloud & Infrastructure** | Azure · AWS (S3, EC2, ECR) · OpenStack Heat · Terraform · Ansible |
| **Kubernetes & GitOps** | Docker · Docker Compose · Kubernetes · K3s · Helm · Kustomize · Argo CD |
| **CI/CD & DevSecOps** | GitHub Actions · Jenkins · Trivy · Gitleaks · Semgrep · Bandit · pytest |
| **Observability & SRE** | Prometheus · Grafana · Dynatrace · Alertmanager · ServiceMonitor |
| **MLOps & Vision** | MLflow · Kubeflow Pipelines · OpenCV · scikit-learn · YOLO11 · ByteTrack |
| **LLMOps & Agentic AI** | Claude Code · Qwen · MCP · n8n · Ollama · LangChain · RAG · pgvector |
| **Development** | Python · TypeScript · Java · Bash · FastAPI · Flask · NestJS · Angular · PostgreSQL |

## GitHub Activity

[Contribution history](https://github.com/farah-ben-harb?tab=overview) · [Repositories and languages](https://github.com/farah-ben-harb?tab=repositories)

## Contact

[LinkedIn](https://www.linkedin.com/in/farah-ben-harb-b26845313/) · [Portfolio](https://farah-me.vercel.app/en) · [GitHub](https://github.com/farah-ben-harb) · [Email](mailto:benharbfarah85@gmail.com)
