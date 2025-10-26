# 🌍 Infrastructure as Code (IaC) with Terraform & Docker

![Terraform](https://img.shields.io/badge/Terraform-7B42BC?style=for-the-badge&logo=terraform&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)
![Nginx](https://img.shields.io/badge/Nginx-009639?style=for-the-badge&logo=nginx&logoColor=white)

> **Automate Docker container provisioning using Terraform - A practical demonstration of Infrastructure as Code principles**

---

## 📋 Table of Contents

- [Overview](#-overview)
- [Prerequisites](#-prerequisites)
- [Project Structure](#-project-structure)
- [Configuration](#%EF%B8%8F-configuration)
- [Getting Started](#-getting-started)
- [Commands Reference](#-terraform-commands-reference)
- [Verification](#-verification)
- [Key Concepts](#-key-concepts-explained)
- [Troubleshooting](#-troubleshooting)
- [Best Practices](#-best-practices)
- [Author](#-author)

---

## 🎯 Overview

This project demonstrates how to use **Terraform** to provision and manage **Docker containers** as infrastructure code. By the end of this tutorial, you'll have:

✅ A running Nginx web server in a Docker container  
✅ Fully automated infrastructure provisioning  
✅ Understanding of IaC principles and Terraform workflows  
✅ Hands-on experience with Terraform state management

---

## 📦 Prerequisites

Before you begin, ensure you have the following installed:

| Tool               | Version | Download Link                                                                        |
| ------------------ | ------- | ------------------------------------------------------------------------------------ |
| **Terraform**      | ≥ 1.0   | [terraform.io/downloads](https://www.terraform.io/downloads)                         |
| **Docker Desktop** | Latest  | [docker.com/products/docker-desktop](https://www.docker.com/products/docker-desktop) |
| **Docker CLI**     | Latest  | Included with Docker Desktop                                                         |

### Verify Installations

```bash
# Check Terraform version
terraform --version

# Check Docker version
docker --version

# Ensure Docker daemon is running
docker ps
```

---

## 📁 Project Structure

```plaintext
terraform-docker-container/
│
├── main.tf                  # 🔧 Main Terraform configuration
├── variables.tf             # 📝 Variable definitions (optional)
├── outputs.tf               # 📤 Output values (optional)
├── terraform.tfstate        # 💾 State file (auto-generated)
├── terraform.tfstate.backup # 🔄 State backup (auto-generated)
├── terraform.lock.hcl       # 🔒 Provider lock file (auto-generated)
├── .terraform/              # 📂 Provider plugins directory
└── README.md                # 📖 This file
```

## 🚀 Getting Started

### Step 1️⃣: Initialize Terraform

This downloads the required provider plugins and sets up your working directory.

```bash
terraform init
```

**Expected Output:**

```plaintext
Initializing the backend...
Initializing provider plugins...
- Finding kreuzwerker/docker versions matching "~> 3.0.1"...
- Installing kreuzwerker/docker v3.0.2...
- Installed kreuzwerker/docker v3.0.2

Terraform has been successfully initialized!
```

---

### Step 2️⃣: Preview Changes

Review what Terraform will create before applying.

```bash
terraform plan
```

**Expected Output:**

```plaintext
Terraform will perform the following actions:

  # docker_container.nginx_container will be created
  + resource "docker_container" "nginx_container" {
      + name  = "nginx_server"
      + image = (known after apply)
      ...
    }

  # docker_image.nginx_image will be created
  + resource "docker_image" "nginx_image" {
      + name = "nginx:latest"
      ...
    }

Plan: 2 to add, 0 to change, 0 to destroy.
```

---

### Step 3️⃣: Apply Configuration

Provision your infrastructure.

```bash
terraform apply
```

Or skip the confirmation prompt:

```bash
terraform apply -auto-approve
```

**Expected Output:**

```plaintext
docker_image.nginx_image: Creating...
docker_image.nginx_image: Creation complete after 5s
docker_container.nginx_container: Creating...
docker_container.nginx_container: Creation complete after 2s

Apply complete! Resources: 2 added, 0 changed, 0 destroyed.

Outputs:
container_id = "a1b2c3d4e5f6..."
container_name = "nginx_server"
nginx_url = "http://localhost:8080"
```

---

### Step 4️⃣: Verify Deployment

**Check Running Containers:**

```bash
docker ps
```

**Expected Output:**

```plaintext
CONTAINER ID   IMAGE          COMMAND                  PORTS                  NAMES
a1b2c3d4e5f6   nginx:latest   "/docker-entrypoint.…"   0.0.0.0:8080->80/tcp   nginx_server
```

**Access Nginx:**

Open your browser and navigate to:

🌐 **http://localhost:8080**

You should see the **Nginx Welcome Page**! 🎉

---

### Step 5️⃣: Inspect Terraform State

View all resources managed by Terraform:

```bash
terraform state list
```

**Output:**

```plaintext
docker_container.nginx_container
docker_image.nginx_image
```

Show detailed information about a specific resource:

```bash
terraform state show docker_container.nginx_container
```

---

### Step 6️⃣: Destroy Infrastructure

When you're done, clean up all resources:

```bash
terraform destroy
```

Or skip confirmation:

```bash
terraform destroy -auto-approve
```

**Expected Output:**

```plaintext
docker_container.nginx_container: Destroying...
docker_container.nginx_container: Destruction complete after 1s
docker_image.nginx_image: Destroying...
docker_image.nginx_image: Destruction complete after 2s

Destroy complete! Resources: 2 destroyed.
```

---

## 🔧 Terraform Commands Reference

| Command                | Description                                         | Example                                                      |
| ---------------------- | --------------------------------------------------- | ------------------------------------------------------------ |
| `terraform init`       | Initialize working directory and download providers | `terraform init`                                             |
| `terraform validate`   | Validate configuration syntax                       | `terraform validate`                                         |
| `terraform fmt`        | Format configuration files                          | `terraform fmt`                                              |
| `terraform plan`       | Preview infrastructure changes                      | `terraform plan -out=plan.tfplan`                            |
| `terraform apply`      | Create/update infrastructure                        | `terraform apply -auto-approve`                              |
| `terraform destroy`    | Destroy all managed infrastructure                  | `terraform destroy -target=docker_container.nginx_container` |
| `terraform show`       | Display current state                               | `terraform show`                                             |
| `terraform state list` | List all resources in state                         | `terraform state list`                                       |
| `terraform state show` | Show detailed resource info                         | `terraform state show docker_container.nginx_container`      |
| `terraform output`     | Display output values                               | `terraform output nginx_url`                                 |
| `terraform refresh`    | Update state with real infrastructure               | `terraform refresh`                                          |

---

## ✅ Verification

### Method 1: Docker CLI

```bash
# List running containers
docker ps

# Check container logs
docker logs nginx_server

# Inspect container details
docker inspect nginx_server
```

### Method 2: Browser

Visit **http://localhost:8080** - you should see:

```
Welcome to nginx!
If you see this page, the nginx web server is successfully installed and working.
```

### Method 3: cURL

```bash
curl http://localhost:8080
```

---

## 🧠 Key Concepts Explained

### Infrastructure as Code (IaC)

Managing infrastructure through **declarative configuration files** rather than manual processes. Benefits include:

- **Version Control**: Track infrastructure changes in Git
- **Reproducibility**: Deploy identical infrastructure across environments
- **Automation**: Reduce manual errors and save time
- **Documentation**: Configuration files serve as documentation

### Terraform Provider

A **plugin** that enables Terraform to interact with external APIs. The Docker provider allows Terraform to manage Docker resources.

### Terraform State

A **JSON file** (`terraform.tfstate`) that stores:

- Current infrastructure state
- Resource metadata
- Dependency mapping

**⚠️ Important**: Never manually edit state files. Use `terraform state` commands instead.

### Resource Dependencies

Terraform automatically handles dependencies. In our configuration:

```
docker_image.nginx_image → docker_container.nginx_container
```

The container depends on the image, so Terraform creates the image first.

---

## 🔍 Troubleshooting

### Issue: "Error: Cannot connect to Docker daemon"

**Solution:**

```bash
# Ensure Docker is running
docker ps

# Check Docker socket permissions (Linux/Mac)
sudo chmod 666 /var/run/docker.sock

# Or start Docker Desktop (Windows/Mac)
```

---

## 💡 Best Practices

### 1. Version Control

```bash
# .gitignore for Terraform projects
.terraform/
*.tfstate
*.tfstate.backup
.terraform.lock.hcl
```

### 2. Use Variables

Create `variables.tf`:

```hcl
variable "container_name" {
  description = "Name of the Docker container"
  type        = string
  default     = "nginx_server"
}

variable "external_port" {
  description = "External port for Nginx"
  type        = number
  default     = 8080
}
```

Reference in `main.tf`:

```hcl
resource "docker_container" "nginx_container" {
  name  = var.container_name

  ports {
    internal = 80
    external = var.external_port
  }
}
```

### 3. Remote State Storage

For production, store state remotely:

```hcl
terraform {
  backend "s3" {
    bucket = "my-terraform-state"
    key    = "docker/terraform.tfstate"
    region = "us-east-1"
  }
}
```

### 4. Use Modules

Organize reusable code into modules for better maintainability.

---

## 📚 Additional Resources

- 📖 [Terraform Documentation](https://www.terraform.io/docs)
- 🐳 [Docker Provider Docs](https://registry.terraform.io/providers/kreuzwerker/docker/latest/docs)
- 🎓 [HashiCorp Learn](https://learn.hashicorp.com/terraform)
- 💬 [Terraform Community Forum](https://discuss.hashicorp.com/c/terraform-core)

---

## 🎓 Learning Outcomes

After completing this project, you will understand:

✅ Core Infrastructure as Code (IaC) principles  
✅ Terraform workflow (init, plan, apply, destroy)  
✅ Provider configuration and resource management  
✅ State file management and dependencies  
✅ Docker container automation  
✅ Infrastructure versioning and reproducibility

## 👨‍💻 Author

**Rishi Shori**
