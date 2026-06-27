# ⚙️ Pocket Alchemy: Infrastructure Setup & Deployment Guide

This document contains instructions to set up the Google Cloud Platform (GCP) infrastructure using Terraform, configure local files, set environment variables, and run/test the services locally.

---

## 1. Google Cloud Platform (GCP) Architecture

The cloud environment comprises:
* **Vertex AI / Gemini API:** Used for structured text analysis and image generation.
* **Google Cloud Storage (GCS):** For storing base64 uploaded photos and generated Imagen art.
* **Google Cloud Run:** Hosts the Dockerized FastAPI application (with WebSocket concurrency).
* **Google Cloud Firestore:** Real-time database tracking player stats, cards, and lobbys.
* **Google Cloud Vision API:** Analyzes photo safety before processing.

---

## 2. Infrastructure as Code: Terraform Configuration

Create a file named `main.tf` in a deployment folder (or project root) to automatically provision the GCP resources.

```hcl
terraform {
  required_version = ">= 1.0"
  required_providers {
    google = {
      source  = "hashicorp/google"
      version = "~> 5.0"
    }
  }
}

provider "google" {
  project = var.project_id
  region  = var.region
}

variable "project_id" {
  type        = string
  description = "The GCP Project ID to deploy resources to."
}

variable "region" {
  type        = string
  default     = "asia-northeast1" # Choose regional Tokyo or other close zone
  description = "GCP deployment region."
}

# 1. Cloud Storage Bucket for Alchemical Asset Media
resource "google_storage_bucket" "asset_bucket" {
  name          = "pocket-alchemy-assets-${var.project_id}"
  location      = var.region
  force_destroy = true

  cors {
    origin          = ["*"]
    method          = ["GET", "POST", "PUT"]
    response_header = ["*"]
    max_age_seconds = 3600
  }

  lifecycle_rule {
    condition {
      age = 1 # 1-day retention limit to minimize hackathon cost accumulation
    }
    action {
      type = "Delete"
    }
  }
}

# Make bucket objects readable by the public (so mobile clients can load card images)
resource "google_storage_bucket_iam_binding" "public_read" {
  bucket = google_storage_bucket.asset_bucket.name
  role   = "roles/storage.objectViewer"
  members = [
    "allUsers",
  ]
}

# 2. Cloud Run Service for Backend Engine
resource "google_cloud_run_v2_service" "backend_run" {
  name     = "pocket-alchemy-backend"
  location = var.region
  ingress  = "INGRESS_TRAFFIC_ALL"

  template {
    containers {
      image = "gcr.io/${var.project_id}/pocket-alchemy-backend:latest"
      
      ports {
        container_port = 8080
      }

      resources {
        limits = {
          cpu    = "1"
          memory = "1Gi"
        }
      }

      env {
        name  = "GCS_BUCKET_NAME"
        value = google_storage_bucket.asset_bucket.name
      }
      env {
        name  = "GCP_PROJECT_ID"
        value = var.project_id
      }
      env {
        name  = "GEMINI_API_KEY"
        value = "placeholder-replaced-during-deployment"
      }
    }
    
    # Enables WebSocket session stickiness and high concurrency
    max_instance_request_concurrency = 80
  }
}

# Make Cloud Run service accessible by any public user
resource "google_cloud_run_v2_service_iam_binding" "public_access" {
  project  = google_cloud_run_v2_service.backend_run.project
  location = google_cloud_run_v2_service.backend_run.location
  name     = google_cloud_run_v2_service.backend_run.name
  role     = "roles/run.invoker"
  members = [
    "allUsers",
  ]
}

# Outputs
output "backend_run_url" {
  value       = google_cloud_run_v2_service.backend_run.uri
  description = "The deployed URL of the FastAPI Backend service."
}

output "storage_bucket_name" {
  value       = google_storage_bucket.asset_bucket.name
  description = "GCS bucket name created for assets."
}
```

---

## 3. Local Setup & Bootstrapping Instructions

Use the following step-by-step terminal instructions to prepare your environment.

### Step A: Bootstrapping Node and Python
Create a script at `scripts/bootstrap.sh` to fetch Node.js and install python dependencies locally:
```bash
#!/bin/bash
set -e

# Create local directories
mkdir -p "$HOME/.local/bin"
mkdir -p "$HOME/.local/lib"
export PATH="$HOME/.local/bin:$PATH"

# Download and install Node.js (v22+) locally
echo "=== Installing Node.js ==="
NODE_VERSION="v22.12.0"
ARCH=$(uname -m)
if [ "$ARCH" = "x86_64" ]; then
    NODE_DIST="node-$NODE_VERSION-linux-x64"
elif [ "$ARCH" = "aarch64" ]; then
    NODE_DIST="node-$NODE_VERSION-linux-arm64"
else
    echo "Unsupported architecture: $ARCH"
    exit 1
fi

curl -sS "https://nodejs.org/dist/$NODE_VERSION/$NODE_DIST.tar.xz" -o node.tar.xz
tar -xf node.tar.xz && rm node.tar.xz
mkdir -p "$HOME/.local/lib/nodejs"
rm -rf "$HOME/.local/lib/nodejs/$NODE_DIST"
mv "$NODE_DIST" "$HOME/.local/lib/nodejs/"

# Symlink binaries
ln -sf "$HOME/.local/lib/nodejs/$NODE_DIST/bin/node" "$HOME/.local/bin/node"
ln -sf "$HOME/.local/lib/nodejs/$NODE_DIST/bin/npm" "$HOME/.local/bin/npm"
ln -sf "$HOME/.local/lib/nodejs/$NODE_DIST/bin/npx" "$HOME/.local/bin/npx"

# Install Python requirements
echo "=== Installing Python dependencies ==="
pip install --user --break-system-packages fastapi uvicorn google-genai pydantic websockets python-multipart pytest

echo "node version:" && node -v
echo "npm version:" && npm -v
```

Execute the script:
```bash
bash scripts/bootstrap.sh
```

### Step B: Python Requirements (`requirements.txt`)
Create `requirements.txt` in the root:
```text
fastapi==0.111.0
uvicorn==0.30.1
google-genai==0.1.0
pydantic==2.7.4
websockets==13.1
python-multipart==0.0.9
google-cloud-firestore==2.16.0
google-cloud-storage==2.17.0
google-cloud-vision==3.7.2
```

Install via pip:
```bash
pip install -r requirements.txt
```

### Step C: Environment Configuration
Create a `.env` file under the `/backend` directory:
```env
GEMINI_API_KEY=AIzaSy... # Replace with your real Gemini API key
GCP_PROJECT_ID=your-gcp-project-id
GCS_BUCKET_NAME=pocket-alchemy-assets-your-project-id
GOOGLE_APPLICATION_CREDENTIALS=gcp-key.json # Required if running Vision SafeSearch / Firestore locally
```

---

## 4. Run the Application Locally

For testing mobile connections over local Wi-Fi, run both servers bound to `0.0.0.0` (all network interfaces).

### Terminal 1: Run the Backend
Navigate to the root directory and start the FastAPI service on port 8000:
```bash
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```
Verify the health check in your browser: `http://localhost:8000/api/health`

### Terminal 2: Run the Frontend
Navigate to the `frontend` folder, install npm modules, and run the development server exposed to your Wi-Fi:
```bash
cd frontend
npm install
npm run dev -- --host
```
Vite will output two URLs:
* **Local:** `http://localhost:5173/`
* **Network:** `http://<YOUR_COMPUTER_IP>:5173/` (e.g. `http://192.168.1.15:5173/`)

---

## 5. Connecting a Mobile Device

1. Connect your phone to the **exact same Wi-Fi network** as your development computer.
2. Find your computer's local IP address:
   * **Linux:** `hostname -I | awk '{print $1}'`
   * **macOS:** `ipconfig getifaddr en0`
   * **Windows:** Run `ipconfig` and find the Wireless IPv4 address.
3. Open your mobile web browser and enter: `http://<YOUR_COMPUTER_IP>:5173`.
4. Allow camera permissions or use the designed file fallback input to snap cards!

### Firewall Configuration (If mobile cannot connect)
If your phone cannot load the page, open ports on your computer's firewall:
* **Linux (ufw):**
  ```bash
  sudo ufw allow 5173/tcp
  sudo ufw allow 8000/tcp
  ```
* **macOS:** Check *System Settings > Network > Firewall* and allow incoming connections.
* **Windows:** Allow Node.js and Python through Windows Defender Firewall.
