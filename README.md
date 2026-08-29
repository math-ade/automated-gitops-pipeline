====================================================================================================
🛠️ THE AUTOMATED DEPLOYMENT PIPELINE LIFECYCLE (LEFT-TO-RIGHT ENGINE FLOW)
====================================================================================================

 🏗️ STAGE 1: TERRAFORM                   🛠️ STAGE 2: ANSIBLE
 [ Real Estate Developer ]               [ Interior Decorator ]
 ┌───────────────────────────────┐       ┌───────────────────────────────┐
 │ Reads code blueprints         │       │ Reads layout file configuration│
 │ Generates node inventory map  │ ───>  │ Automatically logs into nodes │
 │ Outputs: inventory.ini        │       │ Verifies system settings safe │
 └───────────────────────────────┘       └───────────────────────────────┘
                                                         │
                                               Installs Tooling Engines
                                                         ▼
 🧠 STAGE 4: KUBERNETES                  📦 STAGE 3: DOCKER FACTORY
 [ Master Restaurant Manager ]           [ Sealed Recipe Box ]
 ┌───────────────────────────────┐       ┌───────────────────────────────┐
 │ Reads kubernetes-manifest.yaml│       │ Processes text Dockerfile     │
 │ Pulls stable kitchen-app:v1   │ <───  │ Packages app code inside box  │
 │ Orchestrates 3 replica pods   │       │ Creates: kitchen-app:v1       │
 │ Triggers self-healing probes  │       │ Bypasses environment bugs     │
 └───────────────────────────────┘       └───────────────────────────────┘

====================================================================================================
🏁 PIPELINE CONVERGENCE RESULT: VERIFIED TRAFFIC DELIVERY
====================================================================================================

      User Request  ───>  [ Cluster NodePort: 32000 ]  ───>  [ Automated Replica Mesh ]
                                                                        │
                                                                        ▼
                                                   "Victory! This cluster belongs to Adetunji Mathew!"


# 🚀 Automated Infrastructure-as-Code & GitOps Application Pipeline

A hands-on engineering project demonstrating the seamless integration of **Terraform, Ansible, Docker, and Kubernetes** to build an automated, self-healing software delivery pipeline. 

## 🗺️ The Architecture Analogy (How It Works)
To make this infrastructure clear, imagine building a global restaurant chain:
1. **Terraform (The Real Estate Developer) 🏗️:** Buys the raw land, handles the plumbing, and creates the foundational host layout map (`inventory.ini`).
2. **Ansible (The Kitchen Installer) 🛠️:** Walks inside the raw building, configures the operating system layers, and automatically unboxes our core container runtime tools.
3. **Docker (The Sealed Meal-Kit Recipe Box) 📦:** Packages our application code and web server layouts into an identical, movable container box that runs perfectly anywhere.
4. **Kubernetes (The Master Restaurant Manager) 🧠:** Monitors our live boxes, automatically scales them across 3 active workloads, load-balances customer traffic, and auto-heals them if an app layer crashes.

---

## 🛠️ Pipeline Automation Stages Implemented

### 🟦 Stage 1: Infrastructure Provisioning (Terraform)
- Configured a declarative configuration blueprint (`main.tf`) to initialize providers and map out our virtual environment boundaries.
- Dynamically generated an Ansible Host Inventory file (`inventory.ini`) to pass network addresses down the pipeline automatically.

### 🟩 Stage 2: Configuration Management (Ansible)
- Authored an automation checklist playbook (`playbook.yml`) to log into servers and run environment verification scans.
- Leveraged **Idempotency** rules to ensure server environments were validated safely without creating configuration drift or duplicate file corruption.

### 🟨 Stage 3: Containerization Factory (Docker)
- Authored a custom multi-step production instruction blueprint (`Dockerfile`).
- Bundled application code and NGINX web layout files into a single, isolated container image (`kitchen-app:v1`), eliminating the "it works on my machine" bug.

### 🟥 Stage 4: Orchestration & Self-Healing (Kubernetes)
- Deployed a declarative cluster deployment specification blueprint to launch 3 identical running replicas of our container.
- Configured a native NodePort Service endpoint (`Port 32000`) to automatically load-balance incoming network traffic across our running pods.
