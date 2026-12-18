<h1 align="center">Hi 👋, I'm Kiran Panchavati</h1>
<p align="center">
  <strong>DevSecOps · Cloud Infrastructure · Security Automation</strong><br>
  Abu Dhabi, UAE 🇦🇪 · Open to DevSecOps Engineer roles
</p>
<p align="center">
  <a href="https://linkedin.com/in/kiran-panchavati-65263b1a4">LinkedIn</a> ·
  <a href="mailto:kiranpanchavati9@gmail.com">Email</a> ·
  <a href="https://twitter.com/kiranpanchavat9">X</a> ·
  <a href="https://instagram.com/panchavati_kiran">Instagram</a>
</p>

I’m a tech lead and security consultant with 9+ years in cybersecurity. I use Terraform and Ansible to build infrastructure, GitHub Actions to deliver container images, and Splunk and SOAR to automate how security teams investigate and respond to alerts.

I’m looking for a DevSecOps role where I can bring application security, infrastructure automation and production monitoring into the same engineering team.

## DevSecOps engineering

### From a Git push to a container image

I provision EC2 hosts with **Terraform** and use **Ansible** to run self-hosted GitHub Actions runners in Docker. When a developer pushes to `main`, the workflow checks out the code, builds a Docker image and pushes it to **Amazon ECR**. The runner uses the EC2 instance role to authenticate with AWS.

### Kubernetes and observability

I deploy workloads on **Amazon EKS** using Helm and Kubernetes manifests. For stateful services such as PostgreSQL, I configure persistent storage with the Amazon EBS CSI driver. I also use the **OpenTelemetry Collector** to forward Kubernetes logs to Splunk so teams can trace issues back to a namespace, pod or container.

### Application security in restricted environments

I run offline **Black Duck SCA** scans against GitLab repositories and generate BDIO files for analysis. I also set up **Coverity SAST** tooling and troubleshoot build prerequisites, including .NET SDK versions and access to private NuGet feeds.

## Splunk & SOAR automation

- **Splunk deployment** — I use reusable Terraform modules to provision AWS infrastructure for development and production. Ansible roles then install and configure the distributed Splunk components.
- **FortiSOAR approvals** — I build playbooks that combine VirusTotal and FortiSandbox results into an indicator risk rating. Analysts review the evidence through a two-stage approval process before blocking an indicator.
- **Cortex XSOAR response** — I automate malicious IP updates to Palo Alto Panorama address groups and verify group membership after execution. I also work on matching Splunk events to XSOAR incidents so closure notes and reasons stay in sync.

## Toolkit

| Area | Technologies |
| --- | --- |
| SIEM & observability | Splunk Enterprise, Splunk ES, Microsoft Sentinel, Gemini Data, Cribl, OpenTelemetry, Grafana |
| Security automation | FortiSOAR, Cortex XSOAR, Python, Bash |
| Cloud & containers | AWS, Amazon EKS, Azure, Google Cloud, Linux, Docker, Kubernetes, Helm |
| Infrastructure & delivery | Terraform, Ansible, Git, GitHub Actions, Jenkins |
| Application security | Black Duck SCA, Black Duck Detect, Coverity SAST |

## Community & credentials

**SplunkTrust Member (2025–2027)** · Splunk community leadership and technical contributions

<details>
<summary>Certifications &amp; accreditations · CKA, Terraform Associate, RHCE, CEH, Splunk and more</summary>

### DevOps & infrastructure

- Certified Kubernetes Administrator (CKA)
- HashiCorp Certified: Terraform Associate
- Red Hat Certified Engineer (RHCE) — Ansible
- Red Hat Certified System Administrator (RHCSA)

### Cybersecurity & automation

- Certified Ethical Hacker (CEH)
- Palo Alto Networks Certified Security Automation Engineer (PCSAE)
- Microsoft Certified: Security Operations Analyst Associate

### Splunk architecture & consulting

- Splunk Core Certified Consultant
- Splunk Enterprise Certified Architect
- Splunk Certified Cybersecurity Defense Architect
- Splunk Enterprise Security Certified Admin
- Splunk IT Service Intelligence Certified Admin
- Splunk Cloud Certified Admin
- Splunk Enterprise Certified Admin
- Splunk Core Certified Power User
- Splunk Core Certified User
- Splunk Accredited Sales Engineer
- Cribl Certified Observability Engineer (CCOE) Admin
- Cribl Certified Observability Engineer (CCOE) User

</details>

<details>
<summary>GitHub activity</summary>

![Kiran's contribution graph](https://github-readme-activity-graph.vercel.app/graph?username=kiranpanchavati9&theme=tokyo-night&hide_border=true)

</details>

---

> “Logs never lie — they reveal the truth when queried right!” 😄
