<h1 align="center">Farah Ben Harb</h1>

<p align="center">
  <strong>Cloud &amp; DevSecOps Engineer | MLOps &amp; AI Platform | Kubernetes &amp; Automation</strong>
</p>

<p align="center">
  I build cloud platforms that test, deploy and monitor applications and ML models.
</p>

<p align="center">
  <a href="https://www.linkedin.com/in/farah-ben-harb-b26845313/"><img src="https://img.shields.io/badge/LinkedIn-0969DA" alt="LinkedIn"></a>
  <a href="https://farah-me.vercel.app/en"><img src="https://img.shields.io/badge/Portfolio-0B7268" alt="Portfolio"></a>
  <a href="https://github.com/farah-ben-harb"><img src="https://img.shields.io/badge/GitHub-39465B?logo=github&amp;logoColor=white" alt="GitHub"></a>
  <a href="mailto:benharbfarah85@gmail.com"><img src="https://img.shields.io/badge/Email-5C4B9D?logo=gmail&amp;logoColor=white" alt="Email"></a>
</p>

<p align="center">
  <strong>Open to 6-month final-year internships starting March 2027.</strong><br>
  Anywhere in France · French (C1) · English (C1)
</p>

## About Me

I'm a final-year computer engineering student at **ESPRIT**, specializing in IT Architecture & Cloud Computing.  
At **Devoteam**, I automated Azure infrastructure and K3s deployments, monitored workloads with Dynatrace and built an MCP integration for Claude Desktop.  
I'm interested in platform engineering and SRE, especially how teams can automate releases, catch failures early and recover safely.

## Featured Projects

### [DevoRecruiter](https://github.com/farah-ben-harb/devorecruiter) · [GitOps](https://github.com/farah-ben-harb/devorecruiter-gitops)

Recruiters can search documents through an AI assistant. GitHub Actions requires security checks to pass before publishing service images. Helm and Argo CD deliver services to K3s on Azure, monitored with Dynatrace.  
The [Terraform configuration](https://github.com/farah-ben-harb/devorecruiter/tree/codex/publish-terraform-infra/infrastructure/terraform) defines the Azure host. The [MCP server](https://github.com/farah-ben-harb/devorecruiter-gitops/tree/codex/publish-mcp-infra/tools/mcp-infra) lets operators inspect cluster state and requires confirmation for sensitive changes.

### [Mini CRM Intelligence](https://github.com/farah-ben-harb/crm-intelligence-mlops)

A FastAPI service that classifies synthetic technical profiles. Kubeflow Pipelines on K3s checks model quality before registration in MLflow. GitHub Actions runs tests and security scans.  
The AWS release path uses Terraform, versioned S3 artifacts and a [verified EC2 canary](https://github.com/farah-ben-harb/crm-intelligence-mlops/blob/main/docs/DEMO.md). Production promotion requires approval.

### [FootballMatch AI Platform](https://github.com/farah-ben-harb/footballmatch-ai-platform-mlops)

A CPU-based video analysis service that detects players and balls with YOLO11n and tracks them with ByteTrack. FastAPI manages jobs, MLflow records runs and an optional local RAG assistant answers questions about match summaries.  
I validated the Dockerized service on K3s and monitored inference latency and video jobs with Prometheus and Grafana.

### LocalVibeCoding AI

My local LLMOps platform runs Qwen models on two NVIDIA GPUs for AI-assisted development. The platform connects Claude Code to tools through MCP, with a focus on access controls and observability.

### [DevSecOps Incident Platform](https://github.com/farah-ben-harb/devsecops-incident-platform) · [GitOps Delivery Platform](https://github.com/farah-ben-harb/gitops-delivery-platform)

A FastAPI and PostgreSQL incident tracker. Jenkins scans for secrets and vulnerabilities before an optional release. Argo CD syncs Kubernetes manifests, while Prometheus and Grafana track API health.

### [Private Cloud on OpenStack](https://github.com/farah-ben-harb/openstack-heat-infrastructure)

The lab uses Heat for networking and block storage, [Ansible playbooks](https://github.com/farah-ben-harb/k8s-cluster-automation) for Kubernetes and monitoring, and [Alif workload manifests](https://github.com/farah-ben-harb/Alif.tn-App-k8s). A separate [anomaly detection API](https://github.com/farah-ben-harb/kubernetes-anomaly-detection-openstack) scores pod metrics from Prometheus.  
The Heat template and Ansible playbooks passed syntax checks. End-to-end deployment validation is pending.

[Flask Azure DevOps Pipeline](https://github.com/farah-ben-harb/flask-azure-devops-pipeline) · Docker delivery to Azure with Terraform, GitHub Actions and service monitoring.

## Tech Stack

- ![Cloud](https://img.shields.io/badge/Cloud-1570B7?logo=terraform&logoColor=white) **Cloud & Infrastructure** · Azure, AWS, OpenStack, Terraform, Ansible
- ![Platform](https://img.shields.io/badge/Platform-345BBA?logo=kubernetes&logoColor=white) **Containers & Platform Engineering** · Docker, Kubernetes, K3s, Helm, Kustomize, Argo CD
- ![Delivery](https://img.shields.io/badge/Delivery-9C4528?logo=githubactions&logoColor=white) **CI/CD & DevSecOps** · GitHub Actions, Jenkins, Gitleaks, Trivy, Semgrep, Bandit
- ![Reliability](https://img.shields.io/badge/Reliability-A14C12?logo=prometheus&logoColor=white) **Observability & SRE** · Prometheus, Grafana, Alertmanager, Dynatrace
- ![AI](https://img.shields.io/badge/AI-6A49A6?logo=mlflow&logoColor=white) **MLOps, LLMOps & Agentic AI** · MLflow, Kubeflow Pipelines, scikit-learn, Qwen, Claude Code, MCP, RAG
- ![Software](https://img.shields.io/badge/Software-176B61?logo=python&logoColor=white) **Software Development** · Python, TypeScript, Java, Bash, FastAPI, Flask, NestJS, Angular, PostgreSQL

## GitHub Activity

[Contribution history](https://github.com/farah-ben-harb?tab=overview) · [Repositories and languages](https://github.com/farah-ben-harb?tab=repositories)

## Contact

[LinkedIn](https://www.linkedin.com/in/farah-ben-harb-b26845313/) · [Portfolio](https://farah-me.vercel.app/en) · [GitHub](https://github.com/farah-ben-harb) · [Email](mailto:benharbfarah85@gmail.com)
