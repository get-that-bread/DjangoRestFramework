This guide solves the WorldSkills Iran (OSC2022_T53) — Cloud Computing module across all four requested environments. Because the internal Ubuntu 20.04 configuration is identical regardless of where the virtual machines run, Section 1 covers the shared architecture, Section 2 provides the 4 platform-specific provisioning workflows, Section 3 covers the inside-VM configuration, Section 4 covers the Load Balancer, and Section 5 provides the verification checklist.
1. Architecture & Exam Requirements Overview
| Resource | Name | OS / Specs | Storage | Allowed Inbound Ports (No Allow All) |
|---|---|---|---|---|
| Web Server 1 | websrv_1 (or websrv-1) | Ubuntu 20.04, 1 vCPU, 1 GB RAM | 8 GB OS + 5 GB extra disk | TCP 22, 80, 8080 |
| Web Server 2 | websrv_2 (or websrv-2) | Ubuntu 20.04, 1 vCPU, 1 GB RAM | 8 GB OS | TCP 22, 80, 3000, 9090 |
| Load Balancer | lb_srv (or Managed LB) | Ubuntu 20.04 (HAProxy) or Arvan LB | 8 GB OS (if VM) | TCP 22 (if VM), 80 |
> Naming & Header Notes:
>  * Underscores in Hostnames: The exam text writes websrv_1 / websrv_2, while also noting cloud naming standards (RFC 1123 only allows lowercase letters, numbers, and hyphens). Use websrv-1 / websrv-2 if your cloud panel or hostnamectl rejects underscores; otherwise websrv_1 / websrv_2.
>  * X-Served-By Header: The PDF prints X-Served By with a space, which is invalid in HTTP/1.1 (RFC 7230). Always configure it as X-Served-By.
> 
2. Infrastructure Provisioning (4 Versions)
Version 1: Windows + VMware Workstation Pro
Step 1.1: Generate SSH Key Pair (Windows PowerShell)
ssh-keygen -t rsa -b 4096 -f "$env:USERPROFILE\.ssh\skills53_key" -N '""'
# Display your public key to copy later:
Get-Content "$env:USERPROFILE\.ssh\skills53_key.pub"

Step 1.2: Configure Virtual Network (VPC Equivalent)
 * Open VMware Workstation Pro → Edit → Virtual Network Editor → Change Settings.
 * Select VMnet8 (NAT) (provides internet access + internal subnet, e.g., 192.168.100.0/24) or create a custom NAT network.
 * Click NAT Settings if you need to forward Windows host ports (e.g., Host 80 → lb_srv:80).
Step 1.3: Create the 3 VMs (websrv-1, websrv-2, lb-srv)
 * Download the Ubuntu 20.04 Server ISO (ubuntu-20.04.6-live-server-amd64.iso).
 * Create websrv-1:
   * File → New Virtual Machine → Custom.
   * Guest OS: Linux → Ubuntu 64-bit.
   * CPU/RAM: 1 Processor, 1024 MB RAM (micro equivalent).
   * Network: NAT (VMnet8).
   * Disk: Create a new virtual disk → 8 GB (SCSI/NVMe).
   * Add 5 GB Block Volume to websrv-1: Right-click websrv-1 → Settings → Add → Hard Disk → SCSI → Create a new virtual disk → 5 GB.
 * During Ubuntu installation on websrv-1:
   * Set hostname to websrv-1, username ubuntu, enable OpenSSH Server.
 * Repeat Step 2 (without the 5 GB disk) for websrv-2 and lb-srv (or right-click websrv-1 → Manage → Clone → Full Clone, then remove the 5 GB disk on the clones and change hostnames).
 * Copy your SSH public key to each VM from PowerShell (replace IPs with the VMs' ip a addresses):
type "$env:USERPROFILE\.ssh\skills53_key.pub" | ssh ubuntu@<WEBSRV1_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
type "$env:USERPROFILE\.ssh\skills53_key.pub" | ssh ubuntu@<WEBSRV2_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"
type "$env:USERPROFILE\.ssh\skills53_key.pub" | ssh ubuntu@<LBSRV_IP> "mkdir -p ~/.ssh && chmod 700 ~/.ssh && cat >> ~/.ssh/authorized_keys && chmod 600 ~/.ssh/authorized_keys"

 * Disable password SSH login on each VM (to enforce Private Key access):
sudo sed -i 's/^#*PasswordAuthentication.*/PasswordAuthentication no/' /etc/ssh/sshd_config
sudo systemctl restart ssh

Version 2: Windows + Oracle VirtualBox
Step 2.1: Generate SSH Key Pair & Set Path (PowerShell)
ssh-keygen -t rsa -b 4096 -f "$env:USERPROFILE\.ssh\skills53_key" -N '""'
$env:Path += ";C:\Program Files\Oracle\VirtualBox"
$ISO = "C:\ISOs\ubuntu-20.04.6-live-server-amd64.iso"
$VMDIR = "C:\VirtualBoxVMs"

Step 2.2: Create NAT Network (VPC Equivalent)
VBoxManage natnetwork add --netname skills53-net --network "10.53.0.0/24" --enable --dhcp on
# Optional port forwarding from Windows host to VMs:
VBoxManage natnetwork modify --netname skills53-net --port-forward-4 "lb-http:tcp:[]:8088:[10.53.0.10]:80"

Step 2.3: Provision websrv-1, websrv-2, lb-srv via CLI
$vms = @("websrv-1", "websrv-2", "lb-srv")

foreach ($vm in $vms) {
    VBoxManage createvm --name $vm --ostype "Ubuntu_64" --register --basefolder $VMDIR
    VBoxManage modifyvm $vm --memory 1024 --cpus 1 --vram 16 --nic1 natnetwork --nat-network1 skills53-net
    VBoxManage createmedium disk --filename "$VMDIR\$vm\$vm-os.vdi" --size 8192 --format VDI
    VBoxManage storagectl $vm --name "SATA" --add sata --controller IntelAhci
    VBoxManage storageattach $vm --storagectl "SATA" --port 0 --device 0 --type hdd --medium "$VMDIR\$vm\$vm-os.vdi"
    VBoxManage storagectl $vm --name "IDE" --add ide
    VBoxManage storageattach $vm --storagectl "IDE" --port 0 --device 0 --type dvddrive --medium $ISO
}

# Create and attach 5 GB Block Storage Volume to websrv-1 ONLY
VBoxManage createmedium disk --filename "$VMDIR\websrv-1\blk_gp2_5g.vdi" --size 5120 --format VDI
VBoxManage storageattach websrv-1 --storagectl "SATA" --port 1 --device 0 --type hdd --medium "$VMDIR\websrv-1\blk_gp2_5g.vdi"

# Start VMs to complete Ubuntu 20.04 install (enable OpenSSH Server during install)
foreach ($vm in $vms) { VBoxManage startvm $vm }

After installing Ubuntu 20.04 on all 3 VMs, detach the ISO, push skills53_key.pub to ~/.ssh/authorized_keys, and disable PasswordAuthentication as shown in Version 1 Step 1.3.
Version 3: Linux + KVM / QEMU (libvirt)
Using Ubuntu 20.04 Cloud Images + cloud-init provisions all three VMs with SSH keys automatically in under 2 minutes.
Step 3.1: Install Dependencies & Download Ubuntu 20.04 Cloud Image
sudo apt update
sudo apt install -y qemu-kvm libvirt-daemon-system libvirt-clients bridge-utils virtinst cloud-image-utils

mkdir -p ~/skills53-kvm && cd ~/skills53-kvm
ssh-keygen -t rsa -b 4096 -f ~/.ssh/skills53_key -N ""

wget https://cloud-images.ubuntu.com/focal/current/focal-server-cloudimg-amd64.img

Step 3.2: Create Disks (8 GB OS each + 5 GB Volume for websrv-1)
for vm in websrv-1 websrv-2 lb-srv; do
  qemu-img create -f qcow2 -F qcow2 -b "$(pwd)/focal-server-cloudimg-amd64.img" "${vm}-os.qcow2" 8G
done

# 5 GB extra volume for websrv-1
qemu-img create -f qcow2 blk_gp2_5g.qcow2 5G

Step 3.3: Generate cloud-init Seed ISOs (Injects Hostname & SSH Key)
PUBKEY=$(cat ~/.ssh/skills53_key.pub)

for vm in websrv-1 websrv-2 lb-srv; do
cat <<EOF > "${vm}-user-data.yaml"
#cloud-config
hostname: ${vm}
manage_etc_hosts: true
users:
  - name: ubuntu
    sudo: ALL=(ALL) NOPASSWD:ALL
    groups: users, admin
    shell: /bin/bash
    lock_passwd: true
    ssh_authorized_keys:
      - ${PUBKEY}
ssh_pwauth: false
EOF

cat <<EOF > "${vm}-meta-data.yaml"
instance-id: ${vm}
local-hostname: ${vm}
EOF

cloud-localds "${vm}-seed.iso" "${vm}-user-data.yaml" "${vm}-meta-data.yaml"
done

Step 3.4: Launch VMs with virt-install
# websrv-1 (with 5 GB extra disk attached as /dev/vdb)
sudo virt-install --name websrv-1 --ram 1024 --vcpus 1 \
  --disk path=$(pwd)/websrv-1-os.qcow2,format=qcow2,bus=virtio \
  --disk path=$(pwd)/blk_gp2_5g.qcow2,format=qcow2,bus=virtio \
  --disk path=$(pwd)/websrv-1-seed.iso,device=cdrom \
  --os-variant ubuntu20.04 --network network=default,model=virtio \
  --graphics none --import --noautoconsole

# websrv-2
sudo virt-install --name websrv-2 --ram 1024 --vcpus 1 \
  --disk path=$(pwd)/websrv-2-os.qcow2,format=qcow2,bus=virtio \
  --disk path=$(pwd)/websrv-2-seed.iso,device=cdrom \
  --os-variant ubuntu20.04 --network network=default,model=virtio \
  --graphics none --import --noautoconsole

# lb-srv
sudo virt-install --name lb-srv --ram 1024 --vcpus 1 \
  --disk path=$(pwd)/lb-srv-os.qcow2,format=qcow2,bus=virtio \
  --disk path=$(pwd)/lb-srv-seed.iso,device=cdrom \
  --os-variant ubuntu20.04 --network network=default,model=virtio \
  --graphics none --import --noautoconsole

# Wait ~30 seconds, then retrieve VM IPs:
sudo virsh net-dhcp-leases default

Version 4: ArvanCloud (ابر آروان)
Perform these steps in the ArvanCloud Panel (Cloud Server / IaaS):
 * Create SSH Key Pair:
   * Go to SSH Keys → Create New Key (or upload ~/.ssh/skills53_key.pub). Save the downloaded .pem private key (chmod 400 skills53_key.pem).
 * Create Private Network (VPC):
   * Go to Private Networks → Create Private Network (e.g., skills53-vpc, CIDR 10.53.0.0/24, DHCP enabled).
 * Create Security Groups (Do NOT attach Allow All / default allow-all rules):
   * Create sg-websrv-1:
     * Inbound: TCP 22 (0.0.0.0/0), TCP 80 (0.0.0.0/0), TCP 8080 (0.0.0.0/0)
     * Outbound: Allow All (0.0.0.0/0)
   * Create sg-websrv-2:
     * Inbound: TCP 22 (0.0.0.0/0), TCP 80 (0.0.0.0/0), TCP 3000 (0.0.0.0/0), TCP 9090 (0.0.0.0/0)
     * Outbound: Allow All (0.0.0.0/0)
   * Create sg-lb (if using a 3rd VM for HAProxy):
     * Inbound: TCP 22 (0.0.0.0/0), TCP 80 (0.0.0.0/0)
     * Outbound: Allow All (0.0.0.0/0)
 * Create Cloud Servers (websrv-1 and websrv-2):
   * Go to Instances → Create Instance:
     * Image: Ubuntu 20.04
     * Plan: Smallest/Micro plan (1 vCPU, 1 GB RAM, 8 GB SSD — adjust disk to 8 GB if selectable or minimum allowed by the region)
     * Network: Attach both Public IP and skills53-vpc
     * Security Group: sg-websrv-1 for websrv-1; sg-websrv-2 for websrv-2
     * SSH Key: Select your uploaded key
     * Name: websrv-1 (repeat for websrv-2)
 * Create & Attach 5 GB Block Storage Volume:
   * Go to Volumes → Create Volume:
     * Name: blk_gp2_5g
     * Size: 5 GB
     * Type: SSD (gp2 / standard SSD)
   * Click the volume menu → Attach to Instance → Select websrv-1.
3. Server Configuration (All 4 Versions)
Connect to each server using your private key:
ssh -i ~/.ssh/skills53_key ubuntu@<SERVER_IP>

Step 3.1: Host-Level Firewall (ufw) — Required for VMware / VirtualBox / KVM
(Skip on ArvanCloud if fully enforced via Security Groups, or apply as defense-in-depth.)
On websrv-1:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 8080/tcp
sudo ufw --force enable

On websrv-2:
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw allow 3000/tcp
sudo ufw allow 9090/tcp
sudo ufw --force enable

Step 3.2: Apache2, Dynamic Date/Time, and X-Served-By Header (Run on BOTH websrv-1 & websrv-2)
sudo apt update
sudo apt install -y apache2

# Enable mod_headers (for X-Served-By) and mod_include (for dynamic [Time&Date] in HTML)
sudo a2enmod headers include

# Create the default webpage with dynamic server-side date & time
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
Welcome to Iran Skills 2022 - <!--#echo var="DATE_LOCAL" -->
EOF

# Configure Apache VirtualHost to parse SSI on .html and set X-Served-By to the server's hostname
HOST_NAME=$(hostname)
sudo tee /etc/apache2/sites-available/000-default.conf > /dev/null <<EOF
<VirtualHost *:80>
    ServerAdmin webmaster@localhost
    DocumentRoot /var/www/html

    <Directory /var/www/html>
        Options +Includes
        AddType text/html .html
        AddOutputFilter INCLUDES .html
        Require all granted
    </Directory>

    Header always set X-Served-By "${HOST_NAME}"

    ErrorLog \${APACHE_LOG_DIR}/error.log
    CustomLog \${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
EOF

sudo apache2ctl configtest
sudo systemctl restart apache2
sudo systemctl enable apache2
```[span_6](start_span)[span_6](end_span)

Verify locally:
```bash
curl -i http://localhost
# Expected output includes:
# X-Served-By: websrv-1
# Welcome to Iran Skills 2022 - ...

Step 3.3: Install Docker Using Exact Exam Repository (Run on BOTH websrv-1 & websrv-2)
sudo apt update
sudo apt install -y ca-certificates curl gnupg lsb-release

# Add Docker's official GPG key to the exact path specified in the exam
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg

# Add the exact repository line specified in the exam
echo \
  "deb [arch=amd64 signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu focal stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt update
sudo apt install -y docker-ce docker-ce-cli containerd.io

sudo systemctl enable --now docker
sudo usermod -aG docker $USER

(Log out and back in, or run newgrp docker so your user can run docker without sudo.)
Step 3.4: websrv-1 Specific Tasks (5 GB Volume + docker-compose + Nginx)
1. Identify, Format, and Persistently Mount the 5 GB Volume
# Identify the unmounted 5GB disk (typically /dev/sdb on VMware/VirtualBox or /dev/vdb on KVM/ArvanCloud)
lsblk

Replace /dev/vdb below with /dev/sdb if using VMware/VirtualBox:
DISK="/dev/vdb"

# Format as ext4
sudo mkfs.ext4 "$DISK"

# Create mount point and mount
sudo mkdir -p /mnt/blk_gp2_5g
sudo mount "$DISK" /mnt/blk_gp2_5g

# Get UUID and add persistent entry to /etc/fstab
UUID=$(sudo blkid -s UUID -o value "$DISK")
echo "UUID=${UUID} /mnt/blk_gp2_5g ext4 defaults,nofail 0 2" | sudo tee -a /etc/fstab

# Verify fstab syntax and mount
sudo umount /mnt/blk_gp2_5g
sudo mount -a
df -h /mnt/blk_gp2_5g
```[span_8](start_span)[span_8](end_span)

#### 2. Create `index.html` Inside the Mounted Volume
```bash
echo "This is additional_webservice" | sudo tee /mnt/blk_gp2_5g/index.html
```[span_9](start_span)[span_9](end_span)

#### 3. Install `docker-compose` & Deploy `/opt/container/docker-compose.yaml`
```bash
sudo apt install -y docker-compose
# (Optional standalone v1/v2 binary fallback if apt version is outdated:
# sudo curl -L "https://github.com/docker/compose/releases/download/v2.27.0/docker-compose-$(uname -s)-$(uname -m)" -o /usr/local/bin/docker-compose && sudo chmod +x /usr/local/bin/docker-compose)

sudo mkdir -p /opt/container

sudo tee /opt/container/docker-compose.yaml > /dev/null <<'EOF'
version: "3.8"
services:
  additional_webservice:
    image: nginx:alpine
    container_name: additional_webservice
    ports:
      - "8080:80"
    volumes:
      - /mnt/blk_gp2_5g:/usr/share/nginx/html:ro
    restart: always
EOF

cd /opt/container
sudo docker-compose up -d
```[span_10](start_span)[span_10](end_span)

Verify:
```bash
curl http://localhost:8080
# Output: This is additional_webservice
sudo docker ps

Step 3.5: websrv-2 Specific Tasks (Prometheus, Node Exporter, Grafana)
1. Create Docker Network & Prometheus Configuration
sudo docker network create monitoring-net

sudo mkdir -p /opt/monitoring/prometheus
sudo tee /opt/monitoring/prometheus/prometheus.yml > /dev/null <<'EOF'
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: 'prometheus'
    static_configs:
      - targets: ['localhost:9090']

  - job_name: 'node_exporter'
    static_configs:
      - targets: ['monitoring_node_exporter:9100']
EOF

2. Launch the 3 Monitoring Containers
# 1. Node Exporter
sudo docker run -d \
  --name monitoring_node_exporter \
  --network monitoring-net \
  --restart always \
  --pid="host" \
  -v "/:/host:ro,rslave" \
  prom/node-exporter \
  --path.rootfs=/host

# 2. Prometheus
sudo docker run -d \
  --name monitoring_prometheus \
  --network monitoring-net \
  --restart always \
  -p 9090:9090 \
  -v /opt/monitoring/prometheus/prometheus.yml:/etc/prometheus/prometheus.yml:ro \
  prom/prometheus

# 3. Grafana (Admin password: Skills53)
sudo docker run -d \
  --name monitoring_grafana \
  --network monitoring-net \
  --restart always \
  -p 3000:3000 \
  -e GF_SECURITY_ADMIN_PASSWORD=Skills53 \
  grafana/grafana
```[span_11](start_span)[span_11](end_span)

#### 3. Configure Grafana Dashboard (`node exporter` → `system load`)
1. Open `http://<WEBSRV2_IP>:3000` in your browser.
2. Log in with username `admin` and password `Skills53`.
3. **Add Prometheus Data Source:**
   * Go to **Connections** (or **Configuration**) → **Data sources** → **Add data source** → **Prometheus**.
   * Set **Prometheus server URL** to `http://monitoring_prometheus:9090`.
   * Click **Save & test** (confirm green success banner).
4. **Create Dashboard & Graph:**
   * Go to **Dashboards** → **New** → **New Dashboard** → **Add visualization** → select **Prometheus**.
   * In the right panel, set **Title** to `system load`.
   * Add three PromQL queries (click **+ Add query** for each):
     * Query A: `node_load1` (Legend: `1m`)
     * Query B: `node_load5` (Legend: `5m`)
     * Query C: `node_load15` (Legend: `15m`)
   * Click **Apply** → click **Save dashboard** (top right) → set Dashboard name to `node exporter` → **Save**.[span_12](start_span)[span_12](end_span)

---

## 4. Load Balancer Configuration

### Option A: HAProxy Load Balancer (VMware, VirtualBox, KVM — and ArvanCloud VM Option)

Connect to `lb-srv` and run:
```bash
# Firewall
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp
sudo ufw allow 80/tcp
sudo ufw --force enable

# Install HAProxy
sudo apt update
sudo apt install -y haproxy

Edit /etc/haproxy/haproxy.cfg (replace <WEBSRV1_IP> and <WEBSRV2_IP> with your servers' actual IPs):
sudo tee /etc/haproxy/haproxy.cfg > /dev/null <<'EOF'
global
    log /dev/log local0
    log /dev/log local1 notice
    chroot /var/lib/haproxy
    user haproxy
    group haproxy
    daemon

defaults
    log     global
    mode    http
    option  httplog
    option  dontlognull
    timeout connect 5s
    timeout client  50s
    timeout server  50s
    timeout check   4s

frontend http_front
    bind *:80
    default_backend web_servers

backend web_servers
    balance roundrobin
    option httpchk GET /
    server websrv_1 <WEBSRV1_IP>:80 check inter 2s rise 10 fall 3
    server websrv_2 <WEBSRV2_IP>:80 check inter 2s rise 10 fall 3
EOF

sudo haproxy -c -f /etc/haproxy/haproxy.cfg
sudo systemctl restart haproxy
sudo systemctl enable haproxy

Key exam parameters enforced above:
 * bind *:80: Load balancer listens on port 80.
 * timeout check 4s: Waits 4 seconds for each health probe response.
 * rise 10: Requires 10 consecutive successful probes to mark a target healthy.
 * mode http: Preserves the backend X-Served-By response header automatically.
Option B: ArvanCloud Managed Load Balancer (Version 4 Alternative)
If using ArvanCloud's managed Load Balancer instead of an HAProxy VM:
 * In ArvanCloud Panel → Cloud Server → Load Balancers → Create Load Balancer.
 * Network: Select skills53-vpc and assign a Public / Floating IP.
 * Listener: Protocol HTTP, Port 80.
 * Target Pool / Backend Servers: Add websrv-1 (Port 80) and websrv-2 (Port 80), Algorithm Round Robin.
 * Health Check:
   * Protocol: HTTP, Path: /
   * Timeout: 4 seconds
   * Healthy Threshold (Max Retries / Rise): 10
 * Click Create and wait for both backends to pass 10 checks and turn Healthy.
5. Final Verification Checklist
Run these commands from your host machine (or outside the VMs) before submitting:
# 1. Test Load Balancer round-robin & X-Served-By header (wait ~20s after HAProxy start for 10x 2s checks to pass)
for i in {1..4}; do
  curl -i -s http://<LB_IP> | grep -E "X-Served-By|Welcome"
  echo "---"
done

# 2. Test additional_webservice on websrv-1:8080
curl -s http://<WEBSRV1_IP>:8080
# Expected: This is additional_webservice

# 3. Test Prometheus targets on websrv-2:9090 (node_exporter must be UP)
curl -s http://<WEBSRV2_IP>:9090/api/v1/targets | grep -o '"health":"up"'

# 4. Test Grafana on websrv-2:3000
curl -I -s http://<WEBSRV2_IP>:3000/login | head -n 1
# Expected: HTTP/1.1 200 OK

Finally, reboot websrv-1 (sudo reboot) and confirm after 30 seconds that /mnt/blk_gp2_5g is still mounted (df -h), additional_webservice is Up (docker ps), and http://<WEBSRV1_IP>:8080 still returns This is additional_webservice.
