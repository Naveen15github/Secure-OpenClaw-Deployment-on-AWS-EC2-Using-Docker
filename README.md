# Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker

![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Gemini_Generated_Image_w6xagvw6xagvw6xa.png)

This repository documents how I **deployed my own OpenClaw AI assistant** on an AWS EC2 instance using Docker. I focused on security, isolation, and private access so the bot runs 24/7 safely on my infrastructure. Everything here reflects the steps I personally implemented, tested, and documented.

![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(446).png)

---

## Prerequisites

Before I started the deployment, I made sure I had the following:

* **AWS Account** with EC2 access
* **Ubuntu 24.04 LTS EC2 instance** (I used 2 vCPU, 4GB RAM, 15GB storage)
* **AWS Key Pair (.pem file)** for secure login
* **Anthropic API Key** (for Claude Opus 4.5)
* **Optional OpenAI API Key**
* **Tailscale Account** (free tier is enough for private access)

> I preferred using Ubuntu 24.04 LTS because it’s stable and works smoothly with Docker and security hardening.

---

## Phase 1: Virtual Machine Hardening

![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(440).png)

Security was my first priority. I followed a structured approach to make sure my server was hardened before installing OpenClaw.

### Step 1: SSH into the EC2 Instance and Create a New User

```bash
ssh -i "moltbot.pem" ubuntu@<EC2_PUBLIC_IP>
sudo apt update && sudo apt upgrade -y
sudo adduser openclaw
sudo usermod -aG sudo openclaw
```

> I created a separate user called `openclaw` to run all my processes. This way, if anything goes wrong, it won’t affect the default `ubuntu` user.

---

### Step 2: Configure SSH Keys for the New User

```bash
sudo mkdir -p /home/openclaw/.ssh
sudo cp /home/ubuntu/.ssh/authorized_keys /home/openclaw/.ssh/
sudo chown -R openclaw:openclaw /home/openclaw/.ssh
sudo chmod 700 /home/openclaw/.ssh
sudo chmod 600 /home/openclaw/.ssh/authorized_keys
```

> Ensured proper ownership and permissions so the SSH login works securely.

---

### Step 3: Configure AWS Security Group

I added a **custom TCP rule** to allow a new SSH port (2222) from my IP and kept port 22 temporarily for safety.

---

### Step 4: Configure UFW (Internal Firewall)

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing
sudo ufw allow 22/tcp       # temporary safety
sudo ufw allow 2222/tcp     # future SSH port
sudo ufw enable
```

> I wanted dual-layer protection: AWS firewall + Ubuntu firewall.

---

### Step 5: Test New User Login

I opened a new terminal and confirmed I could log in using:

```bash
ssh -i "moltbot.pem" openclaw@<EC2_PUBLIC_IP>
```

---

### Step 6: Lock Down SSH

I edited `/etc/ssh/sshd_config`:

```text
Port 2222
PermitRootLogin no
PasswordAuthentication no
```

And disabled systemd socket activation:

```bash
sudo systemctl stop ssh.socket
sudo systemctl disable ssh.socket
sudo systemctl restart ssh
sudo ss -tulpn | grep ssh
```

> Verified that SSH now listens only on port 2222.

---

### Step 7: Remove Temporary Access

After confirming login on the new port worked, I removed port 22 from UFW and AWS Security Group.

---

## Phase 2: Environment Setup

### 1. Install Docker & Docker Compose

```bash
sudo apt install apt-transport-https ca-certificates curl software-properties-common -y
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /usr/share/keyrings/docker-archive-keyring.gpg
echo "deb [arch=$(dpkg --print-architecture) signed-by=/usr/share/keyrings/docker-archive-keyring.gpg] https://download.docker.com/linux/ubuntu $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt update
sudo apt install docker-ce docker-ce-cli containerd.io docker-compose-plugin -y
sudo usermod -aG docker ${USER}
exit
ssh -p 2222 -i "moltbot.pem" openclaw@<EC2_PUBLIC_IP>
docker run hello-world
```

> I tested Docker without sudo to ensure the `openclaw` user had proper access.

---

### 2. Install Tailscale for Private Access

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up
```

> I authenticated my EC2 instance to my Tailscale account. Now my OpenClaw instance is only accessible through my private Tailnet, no public exposure.

---

## Phase 3: OpenClaw Installation

### 1. Clone Repository

```bash
git clone https://github.com/openclaw/openclaw.git
cd openclaw
```

### 2. Clean Old Configurations

```bash
sudo rm -rf ~/.openclaw
```

### 3. Prepare Workspace

```bash
mkdir -p /home/openclaw/.openclaw/workspace
sudo chmod -R 777 /home/openclaw/.openclaw
sudo chown -R openclaw:openclaw ~/openclaw
sudo chmod -R 775 ~/openclaw
```

### 4. Run Setup Script

```bash
cd ~/openclaw
./docker-setup.sh
```

* Onboarding: Manual
* Setup: Local Gateway
* Model Provider: Anthropic
* Gateway Token: 18789
* Tailscale exposure: Off
* Chat Channel: WhatsApp/Telegram

> I made sure **not to expose ports publicly**. Tailscale handles all private access.

### 5. Enable Insecure HTTP Auth Safely

```bash
docker compose exec -u root openclaw-gateway bash -c "apt update && apt install -y jq"
docker compose exec -T openclaw-gateway bash -c '
jq ".gateway.controlUi.allowInsecureAuth = true" /home/node/.openclaw/openclaw.json > /home/node/.openclaw/tmp.json && \
mv /home/node/.openclaw/tmp.json /home/node/.openclaw/openclaw.json'
docker compose restart
```

> Since traffic is encrypted through Tailscale, this is safe.

---

## Phase 4: Access and Verification

### 1. Check Containers

```bash
docker compose ps
```

### 2. Get Tailscale IP

```bash
tailscale ip -4
```

### 3. Access Web Interface

On my local machine (connected to the same Tailnet):

```
http://<TAILSCALE_IP>:18789
```

* Enter Gateway Token → Connected successfully

---

## Phase 5: Maintenance and Best Practices

1. **Set API Spending Limits** via Anthropic console
2. **Enable Sandbox Mode** in OpenClaw to restrict shell access
3. **Backup Memory Regularly**

```bash
tar -czvf memory_backup_$(date +%F).tar.gz ./openclaw/memory
```
![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(441).png)
![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(442).png)
![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(443).png)
![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(444).png)
![Alt Text](https://github.com/Naveen15github/Secure-OpenClaw-Deployment-on-AWS-EC2-Using-Docker/blob/0fd0734648d8e1bcac1756be1ee95dd93ecca134/Screenshot%20(445).png)

4. **Monitor Logs**

```bash
docker compose logs -f
```

---

## Conclusion

I now have a fully functional OpenClaw AI assistant running **securely 24/7** on my own cloud infrastructure. Key points:

* Hardened server with custom SSH port and key-based login
* Docker containerization for isolation
* Tailscale private networking (no public ports)
* Regular backups and monitoring

> This setup ensures my AI assistant is **completely under my control** and **secure from external attacks**.

