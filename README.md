# 📊 VPS Infrastructure Monitoring Stack

A lightweight, high-performance monitoring solution built with **Prometheus**, **Grafana**, and **Node Exporter**. This stack provides real-time visibility into CPU, RAM, Network, and Disk health for an Ubuntu Server environment.

## 🚀 Deployment
This project uses **Docker Compose** for a "one-command" setup.

1. **Clone the repo**:
   ```bash
   git clone [https://github.com/your-username/monitoring-stack.git](https://github.com/your-username/monitoring-stack.git)
   cd monitoring-stack


2. Launch services:
docker compose up -d


3. Access Grafana:
Navigate to http://<YOUR_VPS_IP>:3000. Log in with admin/admin.

   🛠️ Tech Stack
   Prometheus: Core time-series database for metric collection.
   
   Grafana: Visualization platform for real-time dashboards.
   
   Node Exporter: Host-level metrics exporter for Linux.
   
   Docker & Docker Compose: Container orchestration.
   
   
   💡 Real-World Troubleshooting & Scaling
   During the development of this project, I encountered and solved critical infrastructure challenges:
   
   1. LVM Disk Expansion (The "100% Disk" Crisis)
   The VPS initially ran out of storage, causing services to crash with Internal Server Error.
      Solution: I scaled the VirtualBox VDI from 12GB to 50GB.
   
   Linux Administration: I used growpart to resize the partition, pvresize to update the Physical Volume, and lvextend to grow the Logical Volume to fill the new space. This restored the system to a healthy 25% disk usage.
   
   2. Database Recovery
   Disk exhaustion led to a corrupted Grafana SQLite database.
   
   Solution: Performed a clean volume reset using docker compose down -v to purge corrupted data and initialize a fresh, healthy monitoring environment once storage was available.
   
   
   🔒 Security & Git Best Practices
   To keep the repository clean and secure, I implemented a .gitignore policy to prevent local database files and environment secrets from being pushed to GitHub.
   
   ### 🛡️ How to use `.gitignore` with Docker
   In your `docker-compose.yml`, we created volumes to save your data (like `prometheus_data` and `grafana_data`). You **do not** want to upload these folders to GitHub because they are heavy and contain your private settings.
   
   **1. Create a file named `.gitignore` in your root folder:**
   ```bash
   nano .gitignore
      




