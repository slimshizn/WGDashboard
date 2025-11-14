# WGDashboard Complete Guide: Adding Clients & Multi-Node VPN Platform Setup

**A comprehensive, step-by-step guide to creating a self-hosted VPN platform with WGDashboard where users can easily scan QR codes and connect to multiple VPN nodes.**

---

## Table of Contents

1. [Introduction](#introduction)
2. [Installation](#installation)
   - [Method 1: Docker Installation (Recommended)](#method-1-docker-installation-recommended)
   - [Method 2: Bare Metal Installation](#method-2-bare-metal-installation)
3. [Initial Setup & Configuration](#initial-setup--configuration)
4. [Understanding WireGuard Configurations](#understanding-wireguard-configurations)
5. [Creating Your First WireGuard Configuration](#creating-your-first-wireguard-configuration)
6. [Adding Clients/Peers](#adding-clientspeers)
   - [Single Peer Creation](#single-peer-creation)
   - [Bulk Peer Creation](#bulk-peer-creation)
7. [Sharing Configurations with Clients](#sharing-configurations-with-clients)
   - [QR Code Method](#qr-code-method)
   - [Configuration File Download](#configuration-file-download)
   - [Share Links (Time-Limited Access)](#share-links-time-limited-access)
   - [Email Distribution](#email-distribution)
8. [Multi-Node Setup](#multi-node-setup)
9. [Client Applications](#client-applications)
10. [Advanced Features](#advanced-features)
11. [Troubleshooting](#troubleshooting)
12. [Best Practices](#best-practices)

---

## Introduction

WGDashboard is a modern web-based interface for managing WireGuard VPN servers. It allows you to:

- Manage multiple WireGuard configurations (nodes) from a single dashboard
- Create and manage VPN clients with a user-friendly interface
- Generate QR codes for instant mobile client setup
- Monitor real-time connection status and data usage
- Share time-limited configuration links
- Support both standard WireGuard and AmneziaWG (obfuscated WireGuard)

**This guide will help you build a complete self-hosted VPN platform where:**
- Administrators can manage multiple VPN server nodes
- Users download an app, scan a QR code, and instantly connect
- Users can switch between multiple geographic locations/nodes
- Everything is tracked, monitored, and managed from one interface

---

## Installation

### Method 1: Docker Installation (Recommended)

Docker is the easiest and most reliable method to deploy WGDashboard.

#### Prerequisites

- Docker installed on your system
- Docker Compose (optional but recommended)
- Root or sudo access
- Open ports: `10086/tcp` (web interface) and `51820/udp` (WireGuard default)

#### Step 1: Pull the Docker Image

```bash
docker pull ghcr.io/wgdashboard/wgdashboard:latest
```

Or from Docker Hub:

```bash
docker pull donaldzou/wgdashboard:latest
```

#### Step 2: Run the Container

**Quick Start (Single Command):**

```bash
docker run -d \
  --name wgdashboard \
  --restart unless-stopped \
  --cap-add NET_ADMIN \
  --cap-add SYS_MODULE \
  --sysctl net.ipv4.ip_forward=1 \
  --sysctl net.ipv4.conf.all.src_valid_mark=1 \
  -p 10086:10086/tcp \
  -p 51820:51820/udp \
  -v wgdashboard_config:/etc/wireguard \
  -v wgdashboard_data:/data \
  -e tz="America/New_York" \
  -e global_dns="1.1.1.1" \
  -e public_ip="YOUR_SERVER_PUBLIC_IP" \
  ghcr.io/wgdashboard/wgdashboard:latest
```

**Replace `YOUR_SERVER_PUBLIC_IP` with your actual server's public IP address.**

#### Step 3: Using Docker Compose (Recommended)

Create a `docker-compose.yml` file:

```yaml
version: '3'

services:
  wgdashboard:
    image: ghcr.io/wgdashboard/wgdashboard:latest
    container_name: wgdashboard
    restart: unless-stopped

    cap_add:
      - NET_ADMIN
      - SYS_MODULE

    sysctls:
      - net.ipv4.ip_forward=1
      - net.ipv4.conf.all.src_valid_mark=1

    ports:
      - "10086:10086/tcp"    # Dashboard web interface
      - "51820:51820/udp"    # WireGuard VPN port
      # Add more ports for additional configurations:
      # - "51821:51821/udp"
      # - "51822:51822/udp"

    volumes:
      - wgdashboard_config:/etc/wireguard
      - wgdashboard_amnezia_config:/etc/amnezia/amneziawg
      - wgdashboard_data:/data

    environment:
      - tz=America/New_York
      - global_dns=1.1.1.1
      - public_ip=YOUR_SERVER_PUBLIC_IP
      # Optional: Set custom credentials
      # - username=admin
      # - password=YourSecurePassword123
      # - enable_totp=true

volumes:
  wgdashboard_config:
  wgdashboard_amnezia_config:
  wgdashboard_data:
```

**Start the container:**

```bash
docker-compose up -d
```

#### Environment Variables Reference

| Variable | Description | Default | Example |
|----------|-------------|---------|---------|
| `tz` | Container timezone | `Europe/Amsterdam` | `America/New_York` |
| `global_dns` | Default DNS for clients | `9.9.9.9` | `1.1.1.1, 8.8.8.8` |
| `public_ip` | Your server's public IP | Auto-detected | `203.0.113.1` |
| `wgd_port` | Dashboard web port | `10086` | `443` |
| `username` | Dashboard admin username | `admin` | `admin` |
| `password` | Dashboard admin password | Random | `SecurePass123!` |
| `enable_totp` | Enable 2FA | `true` | `false` |

#### Step 4: Access the Dashboard

1. Open your web browser
2. Navigate to: `http://YOUR_SERVER_IP:10086`
3. Log in with:
   - **Username:** `admin`
   - **Password:** Check container logs if not set:
     ```bash
     docker logs wgdashboard
     ```

---

### Method 2: Bare Metal Installation

For direct installation on Linux servers (Ubuntu, Debian, CentOS, Fedora, etc.).

#### Prerequisites

- Linux server (Ubuntu 20.04+ / Debian 10+ / CentOS 8+ / Fedora)
- Root or sudo access
- Python 3.7 or higher
- WireGuard kernel module installed

#### Step 1: Install WireGuard

**Ubuntu/Debian:**
```bash
sudo apt update
sudo apt install wireguard
```

**CentOS/RHEL/Fedora:**
```bash
sudo dnf install wireguard-tools
# or
sudo yum install wireguard-tools
```

**Verify installation:**
```bash
wg --version
```

#### Step 2: Clone WGDashboard Repository

```bash
cd /opt
sudo git clone https://github.com/WGDashboard/WGDashboard.git
cd WGDashboard/src
```

#### Step 3: Run the Installation Script

```bash
sudo chmod +x ./wgd.sh
sudo ./wgd.sh install
```

The script will:
- Install Python dependencies
- Create a Python virtual environment
- Set up the database
- Configure initial settings
- Create a systemd service

#### Step 4: Start WGDashboard

```bash
sudo ./wgd.sh start
```

#### Step 5: Access the Dashboard

Navigate to `http://YOUR_SERVER_IP:10086` and log in with the credentials displayed during installation.

#### Managing the Service

```bash
# Start
sudo ./wgd.sh start

# Stop
sudo ./wgd.sh stop

# Restart
sudo systemctl restart wg-dashboard

# Check status
sudo systemctl status wg-dashboard

# View logs
sudo journalctl -u wg-dashboard -f
```

---

## Initial Setup & Configuration

### First Login

1. Access the dashboard at `http://YOUR_SERVER_IP:10086`
2. Enter your username and password
3. If TOTP (2FA) is enabled, scan the QR code with an authenticator app

### Important Initial Configuration Steps

#### Step 1: Configure Remote Endpoint

The remote endpoint is the public IP or domain name clients will use to connect.

1. Click the **Settings** icon (⚙️) in the top right
2. Navigate to **Peer Default Settings**
3. Find **Peer Remote Endpoint**
4. Enter your server's public IP address or domain name
   - Example: `vpn.example.com` or `203.0.113.1`
5. Click **Save**

**Why this matters:** This endpoint will be embedded in all client configurations. If incorrect, clients won't be able to connect.

#### Step 2: Configure Global DNS

Set the default DNS servers clients will use:

1. In **Settings** → **Peer Default Settings**
2. Find **Peer Global DNS**
3. Enter DNS servers (comma-separated)
   - Example: `1.1.1.1, 1.0.0.1` (Cloudflare)
   - Example: `8.8.8.8, 8.8.4.4` (Google)
   - Example: `9.9.9.9, 149.112.112.112` (Quad9)
4. Click **Save**

#### Step 3: Set Allowed IPs Default

1. In **Settings** → **Peer Default Settings**
2. Find **Peer Endpoint Allowed IPs**
3. Default value: `0.0.0.0/0` (route all traffic through VPN)
   - For split-tunnel: `10.0.0.0/24` (only route VPN subnet)
4. Click **Save**

#### Step 4: Configure Dashboard Settings

1. **App IP:** Keep as `0.0.0.0` to listen on all interfaces
2. **App Port:** Default `10086` (change if needed)
3. **Dashboard Theme:** Light or Dark mode
4. **Dashboard Language:** Select your preferred language
5. **Refresh Interval:** How often the dashboard updates (default: 60000ms = 1 minute)

#### Step 5: (Optional) Enable Email Notifications

To send configuration files via email:

1. Go to **Settings** → **Email**
2. Configure SMTP settings:
   - **SMTP Server:** `smtp.gmail.com` (for Gmail)
   - **SMTP Port:** `587` (TLS) or `465` (SSL)
   - **Username:** Your email address
   - **Password:** App password (not your regular password)
   - **Encryption:** `TLS` or `SSL`
   - **Send From:** Email address for sender
3. Click **Save**
4. Click **Test Email** to verify

---

## Understanding WireGuard Configurations

Before creating clients, it's important to understand WireGuard configurations.

### What is a WireGuard Configuration?

A **WireGuard Configuration** (also called an **interface**) represents:
- A single VPN server instance
- A unique network interface (e.g., `wg0`, `wg1`, `wg2`)
- A dedicated IP subnet (e.g., `10.0.0.0/24`, `10.0.1.0/24`)
- A unique listening port (e.g., `51820`, `51821`)
- Its own set of peers/clients

### Why Multiple Configurations?

You might create multiple configurations for:

1. **Geographic Distribution:** Different nodes in different locations
   - `wg0` - US East Coast (New York)
   - `wg1` - US West Coast (Los Angeles)
   - `wg2` - Europe (London)

2. **Service Separation:**
   - `wg0` - General user access
   - `wg1` - Admin/management network
   - `wg2` - IoT devices

3. **Different VPN Protocols:**
   - `wg0` - Standard WireGuard
   - `awg0` - AmneziaWG (obfuscated)

Each configuration operates independently with its own peers, settings, and monitoring.

---

## Creating Your First WireGuard Configuration

### Method 1: Quick Setup (Auto-Generated)

If you used Docker, a default `wg0` configuration is automatically created. Skip to [Adding Clients/Peers](#adding-clientspeers).

### Method 2: Manual Configuration Creation

#### Step 1: Navigate to Configuration Management

1. In the dashboard, click the **Add Configuration** button (usually a `+` icon)
2. Or go to **Configuration** → **New Configuration**

#### Step 2: Fill in Configuration Details

**Configuration Name:**
- Must start with `wg` for standard WireGuard
- Or `awg` for AmneziaWG
- Examples: `wg0`, `wg1`, `wg_us_east`, `awg0`
- **Note:** No spaces allowed, use underscores

**Private Key:**
- Click **Generate** to auto-generate a secure key pair
- Or paste an existing private key

**Listen Port:**
- Default: `51820`
- Each configuration needs a unique port
- Common choices: `51820`, `51821`, `51822`, etc.
- **Remember to open this UDP port in your firewall!**

**IP Address:**
- The server's VPN IP address with subnet
- Common formats:
  - `10.0.0.1/24` (supports 254 clients)
  - `10.0.1.1/24` (second network)
  - `192.168.10.1/24`
- **Important:** Each configuration must use a unique subnet

**MTU (Maximum Transmission Unit):**
- Default: `1420`
- Usually works for most networks
- Lower if experiencing connection issues: `1280` or `1380`

**Persistent Keepalive:**
- Default: `21` seconds
- Keeps connection alive through NAT
- Set to `0` to disable

#### Step 3: Advanced Settings (Optional)

**PostUp / PostDown Commands:**
These are firewall rules to enable routing.

**Basic NAT Rules (Most Common Setup):**

```bash
# PostUp (runs when VPN starts)
iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

# PostDown (runs when VPN stops)
iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
```

**Replace `eth0` with your server's network interface name.** Check with `ip link show`.

**DNS:**
- Usually left blank for server
- Clients will have their own DNS settings

**Table:**
- Default: `auto`
- Advanced routing table configuration

#### Step 4: Create the Configuration

1. Review all settings
2. Click **Save** or **Create Configuration**
3. The configuration will be created but not started

#### Step 5: Start the Configuration

1. Find your new configuration in the list
2. Click the **toggle switch** or **Start** button
3. Status should change to **Running** (green indicator)

**Verify it's working:**

```bash
# Docker
docker exec wgdashboard wg show wg0

# Bare metal
sudo wg show wg0
```

You should see your configuration details displayed.

---

## Adding Clients/Peers

Now that you have a WireGuard configuration running, you can add clients (called "peers" in WireGuard terminology).

### Single Peer Creation

#### Step 1: Navigate to Configuration

1. Click on your configuration name (e.g., `wg0`)
2. You'll see the configuration details and peer list

#### Step 2: Add a New Peer

1. Click the **Add Peer** button (usually `+` icon in the top right)
2. A modal/form will appear

#### Step 3: Configure Peer Settings

**Peer Name:**
- Give it a descriptive name
- Examples: `John's iPhone`, `Alice Laptop`, `Bob Android`, `Office Desktop`
- This helps you identify devices later

**Public Key:**
- **Option 1 (Recommended):** Leave blank to auto-generate
- **Option 2:** Enter a pre-generated public key if the client already generated their own keys

**Private Key:**
- **Option 1 (Recommended):** Leave blank to auto-generate
- **Option 2:** Enter if using pre-generated keys
- **Note:** The private key is only shown once and stored encrypted

**Allowed IPs:**
- Auto-assigned to next available IP in the subnet
- Example: If server is `10.0.0.1/24`, first peer gets `10.0.0.2/32`
- Can manually change if needed
- Format: `10.0.0.5/32` (the `/32` means single IP)

**Endpoint Allowed IPs:**
- Default: `0.0.0.0/0, ::/0` (routes all traffic through VPN)
- For split-tunnel: `10.0.0.0/24` (only VPN subnet traffic)
- **This determines what traffic goes through the VPN**

**DNS:**
- Uses global default (from settings)
- Override with custom DNS: `1.1.1.1, 1.0.0.1`
- Leave blank to use system DNS

**MTU:**
- Default: `1420`
- Leave as default unless you have specific requirements

**Persistent Keepalive:**
- Default: `21` seconds
- Recommended for clients behind NAT (most home/mobile networks)
- Set to `0` if you don't want periodic pings

**Preshared Key (PSK):**
- Optional additional layer of encryption
- Click **Generate** to create one
- Provides quantum-resistant security
- Recommended for high-security environments

#### Step 4: Create the Peer

1. Review all settings
2. Click **Save** or **Add Peer**
3. The peer will be created and added to the configuration

#### Step 5: Verify Peer Creation

You should see the new peer in the peer list with:
- Name
- Public key
- Allowed IP
- Status (initially "Stopped" - will show "Active" once connected)
- Data usage counters (all zeros initially)

---

### Bulk Peer Creation

When you need to create many peers at once (e.g., for an organization, multiple users, or a pool of available connections).

#### Step 1: Navigate to Bulk Add

1. Click on your configuration
2. Click **Add Peer** button
3. Toggle to **Bulk Add** mode or find the **Bulk Add** tab

#### Step 2: Configure Bulk Settings

**Number of Peers:**
- Enter how many peers to create
- Example: `50` will create 50 peers at once

**Naming Convention:**
- **Option 1:** Auto-generated names
  - Format: `BulkPeer_1_20241114_152030`, `BulkPeer_2_20241114_152030`, etc.
- **Option 2:** Custom prefix
  - Prefix: `Client`
  - Results: `Client_1`, `Client_2`, `Client_3`, etc.

**IP Assignment:**
- Sequential automatic assignment
- Starts from next available IP
- Example: If last peer is `10.0.0.5`, bulk creation starts at `10.0.0.6`

**Preshared Keys:**
- Toggle **Auto-generate PSK** to create unique preshared keys for all peers
- Recommended for better security

**Other Settings:**
- DNS, MTU, Keepalive use global defaults
- Endpoint Allowed IPs uses default routing rules

#### Step 3: Create Bulk Peers

1. Click **Create** or **Add Peers**
2. Wait for creation process (may take a few seconds for large batches)
3. Success message will show number of peers created

#### Step 4: Verify Creation

- All peers will appear in the peer list
- Each has unique IP address
- Each has unique key pair
- All are immediately ready for distribution

---

## Sharing Configurations with Clients

After creating peers, you need to distribute the configuration to users. WGDashboard offers multiple methods.

### QR Code Method

**Best for:** Mobile devices (iOS, Android)

#### Step 1: Open Peer Details

1. In the peer list, find your peer
2. Click the **QR Code** icon (usually a square grid icon) next to the peer

#### Step 2: Display QR Code

- A large QR code will be displayed
- This QR code contains the complete WireGuard configuration

#### Step 3: Client Scans QR Code

**For iOS:**
1. Install **WireGuard** from App Store
2. Open WireGuard app
3. Tap **Add a tunnel**
4. Tap **Create from QR code**
5. Point camera at QR code
6. Grant camera permission if asked
7. Name the tunnel (or keep default)
8. Tap **Save**
9. Toggle the switch to connect

**For Android:**
1. Install **WireGuard** from Google Play Store
2. Open WireGuard app
3. Tap **+** button
4. Tap **Scan from QR code**
5. Point camera at QR code
6. Grant camera permission if asked
7. Tap **Create tunnel**
8. Tap the toggle to activate

#### Step 4: Verify Connection

- Back in WGDashboard, refresh the page
- The peer should now show:
  - Status: **Active** or **Connected** (green indicator)
  - Latest Handshake: timestamp (e.g., "5 seconds ago")
  - Endpoint: Client's public IP and port
  - Data transfer: Starting to count bytes

**QR Code Tips:**
- Ensure good lighting for scanning
- Keep camera steady
- If scan fails, try adjusting distance
- QR code can be downloaded as an image for remote sharing

---

### Configuration File Download

**Best for:** Desktop clients, email distribution, or remote setup

#### Step 1: Download Configuration

**Method A: Individual Peer**
1. Find the peer in the list
2. Click the **Download** icon (usually a download arrow)
3. A `.conf` file will be downloaded
4. Filename example: `JohnsiPhone.conf`

**Method B: Bulk Download All Peers**
1. Click the **Download All** button at the top
2. A ZIP file will be downloaded containing all peer configurations
3. Extract and distribute individual files

#### Step 2: Share the File

- Email to user
- Upload to secure file sharing service
- Send via secure messaging app
- USB drive for local transfers

**Security Note:** Configuration files contain the private key. Treat them as sensitive credentials.

#### Step 3: Client Imports Configuration

**Windows:**
1. Install WireGuard from [wireguard.com](https://www.wireguard.com/install/)
2. Open WireGuard application
3. Click **Import tunnel(s) from file**
4. Select the `.conf` file
5. Click **Activate**

**macOS:**
1. Install WireGuard from App Store
2. Open WireGuard application
3. Click **Import tunnel(s) from file**
4. Select the `.conf` file
5. Click **Activate**

**Linux:**
1. Copy `.conf` file to `/etc/wireguard/`
   ```bash
   sudo cp JohnsiPhone.conf /etc/wireguard/
   ```
2. Start the tunnel:
   ```bash
   sudo wg-quick up JohnsiPhone
   ```
3. (Optional) Enable at boot:
   ```bash
   sudo systemctl enable wg-quick@JohnsiPhone
   ```

**iOS/Android:**
1. Transfer file to device (email, cloud storage, etc.)
2. Open file with WireGuard app
3. App will automatically import configuration
4. Activate the tunnel

---

### Share Links (Time-Limited Access)

**Best for:** Secure, temporary access without exposing dashboard credentials

Share Links create temporary, publicly accessible URLs for peer configurations. Perfect for:
- Giving users self-service access
- Time-limited trial periods
- Contractor/temporary staff access

#### Step 1: Create a Share Link

1. Find the peer in the list
2. Click the **Share** icon (usually a link or share icon)
3. Configure share link settings:

**Expiration Date:**
- Click the date picker
- Select when the link should expire
- Example: Set to 7 days from now for a week-long trial
- Example: Set to 24 hours for same-day setup

**Link Format:**
```
https://your-server.com:10086/share?ShareID=abc123-def456-ghi789
```

#### Step 2: Copy and Share the Link

1. Click **Generate** or **Create Share Link**
2. Copy the URL provided
3. Share via:
   - Email
   - SMS/Text message
   - Instant messaging (WhatsApp, Telegram, Slack)
   - QR code containing the link URL

#### Step 3: User Accesses Share Link

1. User clicks the link (works in any web browser)
2. No login required
3. Share page displays:
   - Peer name/description
   - Large QR code for scanning
   - **Download Config** button
   - Expiration information

4. User can:
   - Scan QR code directly
   - Click download button to get `.conf` file

#### Step 4: Manage Share Links

**View Active Links:**
- In peer details, see all active share links
- Shows: ShareID, created date, expiration date

**Update Expiration:**
- Click **Edit** on the share link
- Change expiration date
- Click **Save**

**Revoke Access:**
- Click **Delete** or **Revoke** on the share link
- Link immediately becomes invalid
- User can no longer access configuration

**Security Features:**
- Links automatically expire at specified time
- No dashboard access granted
- Can be revoked any time
- One link per peer (creating new one revokes old one)

---

### Email Distribution

**Best for:** Automated onboarding, scheduled deployments

If you configured email settings earlier, you can send configurations via email.

#### Prerequisites

1. Email settings configured in **Settings** → **Email**
2. SMTP server working (test with "Send Test Email")

#### Step 1: Prepare Email Template (Optional)

1. Create a custom email template
2. Place in the templates directory
3. Use variables: `{{peer_name}}`, `{{configuration_name}}`, `{{server_endpoint}}`

#### Step 2: Send Configuration via Email

**Method A: From Dashboard (if implemented)**
1. Select peer
2. Click **Email** or **Send via Email**
3. Enter recipient email address
4. Add custom message (optional)
5. Click **Send**

**Method B: API Integration**
Use the dashboard's API to automate email sending:

```bash
curl -X POST https://your-dashboard.com:10086/api/sendPeerEmail \
  -H "Content-Type: application/json" \
  -d '{
    "configuration": "wg0",
    "peer_id": "PUBLIC_KEY_HERE",
    "email": "user@example.com",
    "message": "Welcome to our VPN service!"
  }'
```

#### Step 3: User Receives Email

Email contains:
- Welcome message
- Configuration file attached
- Setup instructions
- QR code (if template includes it)
- Support contact information

---

## Multi-Node Setup

Create a true multi-node VPN platform where users can connect to different geographic locations.

### Architecture Overview

**Example Multi-Node Setup:**
```
                          Users
                            |
        +-------------------+-------------------+
        |                   |                   |
    US East Node        US West Node       Europe Node
      (wg0)               (wg1)              (wg2)
   51820/udp            51821/udp          51822/udp
   10.0.0.0/24          10.0.1.0/24        10.0.2.0/24
```

Each node operates independently but is managed from one dashboard.

### Scenario 1: Multiple Nodes on Same Server

Create multiple configurations on a single server for different purposes or IP ranges.

#### Step 1: Create Second Configuration

1. Click **Add Configuration**
2. Configure:
   - **Name:** `wg1` (or `wg_us_west`, `wg_gaming`, etc.)
   - **Listen Port:** `51821` (must be unique!)
   - **IP Address:** `10.0.1.1/24` (different subnet!)
   - **Other settings:** Same as first configuration

3. Set PostUp/PostDown with correct interface:
   ```bash
   # PostUp
   iptables -A FORWARD -i %i -j ACCEPT; iptables -A FORWARD -o %i -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE

   # PostDown
   iptables -D FORWARD -i %i -j ACCEPT; iptables -D FORWARD -o %i -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE
   ```

4. Click **Create**
5. **Start** the configuration

#### Step 2: Open Additional Firewall Port

**Docker:**
Update `docker-compose.yml`:
```yaml
ports:
  - "10086:10086/tcp"
  - "51820:51820/udp"
  - "51821:51821/udp"  # Add this line
```
Then: `docker-compose down && docker-compose up -d`

**Bare Metal:**
```bash
sudo ufw allow 51821/udp
# or
sudo firewall-cmd --permanent --add-port=51821/udp
sudo firewall-cmd --reload
```

#### Step 3: Create Peers for Each Node

- Add peers to `wg0` for first node
- Add peers to `wg1` for second node
- Each peer can only be in one configuration at a time

#### Step 4: Give Users Access to Multiple Nodes

**Option A: Multiple Configurations per User**
- Create one peer on `wg0` named "John-US-East"
- Create another peer on `wg1` named "John-US-West"
- User imports both configurations into their WireGuard app
- User can switch between them

**Option B: Separate User Pools**
- Group A users only get `wg0` access
- Group B users only get `wg1` access

---

### Scenario 2: Multiple Nodes on Different Servers

Deploy WGDashboard on multiple servers in different geographic locations, all managed from one dashboard (or separately).

#### Architecture

```
Dashboard Server (Central Management)
  ├── Manages: US East Server
  ├── Manages: US West Server
  └── Manages: Europe Server

US East Server (New York)
  - WGDashboard instance
  - wg0: 10.0.0.0/24
  - Public IP: 203.0.113.1

US West Server (Los Angeles)
  - WGDashboard instance
  - wg0: 10.0.1.0/24
  - Public IP: 198.51.100.1

Europe Server (London)
  - WGDashboard instance
  - wg0: 10.0.2.0/24
  - Public IP: 192.0.2.1
```

#### Step 1: Deploy WGDashboard on Each Server

On **each server**, follow the installation steps:

**Server 1 (US East):**
```bash
docker run -d \
  --name wgdashboard \
  --restart unless-stopped \
  --cap-add NET_ADMIN \
  -p 10086:10086/tcp \
  -p 51820:51820/udp \
  -v wgdashboard_config:/etc/wireguard \
  -e public_ip="203.0.113.1" \
  -e global_dns="1.1.1.1" \
  ghcr.io/wgdashboard/wgdashboard:latest
```

**Server 2 (US West):**
```bash
docker run -d \
  --name wgdashboard \
  --restart unless-stopped \
  --cap-add NET_ADMIN \
  -p 10086:10086/tcp \
  -p 51820:51820/udp \
  -v wgdashboard_config:/etc/wireguard \
  -e public_ip="198.51.100.1" \
  -e global_dns="1.1.1.1" \
  ghcr.io/wgdashboard/wgdashboard:latest
```

**Server 3 (Europe):**
```bash
docker run -d \
  --name wgdashboard \
  --restart unless-stopped \
  --cap-add NET_ADMIN \
  -p 10086:10086/tcp \
  -p 51820:51820/udp \
  -v wgdashboard_config:/etc/wireguard \
  -e public_ip="192.0.2.1" \
  -e global_dns="1.1.1.1" \
  ghcr.io/wgdashboard/wgdashboard:latest
```

#### Step 2: Configure Each Server

On each server:
1. Access dashboard: `http://SERVER_IP:10086`
2. Set remote endpoint to that server's public IP
3. Create configuration (default `wg0` is fine)
4. Start the configuration

#### Step 3: Create Peers on Each Server

For each user who needs multi-location access:

**On US East Server:**
- Create peer: `John-US-East`
- Generate QR code/config

**On US West Server:**
- Create peer: `John-US-West`
- Generate QR code/config

**On Europe Server:**
- Create peer: `John-Europe`
- Generate QR code/config

#### Step 4: Distribute to User

Send the user all three configurations:
- Email with three `.conf` files attached
- Three separate QR codes
- Or three separate share links

#### Step 5: User Setup

**iOS/Android:**
1. Import all three configurations via QR codes or files
2. WireGuard app will show three separate tunnels:
   - "John-US-East"
   - "John-US-West"
   - "John-Europe"
3. User taps desired location to connect
4. Only one can be active at a time

**Desktop:**
- Import all three `.conf` files
- Select desired tunnel from list
- Activate/deactivate as needed

---

### Scenario 3: Centralized Multi-Node Management

While WGDashboard doesn't natively support managing multiple remote servers from one dashboard, you can work around this:

#### Option A: Browser Bookmark Organization

1. Bookmark each server's dashboard with descriptive names:
   - `VPN Dashboard - US East`
   - `VPN Dashboard - US West`
   - `VPN Dashboard - Europe`

2. Use a bookmark folder for quick access

#### Option B: Reverse Proxy with Path-Based Routing

Set up nginx or Traefik to route requests:

```nginx
# nginx configuration
location /us-east/ {
    proxy_pass http://us-east-server:10086/;
}

location /us-west/ {
    proxy_pass http://us-west-server:10086/;
}

location /europe/ {
    proxy_pass http://europe-server:10086/;
}
```

Access all from one URL:
- `https://vpn-admin.example.com/us-east/`
- `https://vpn-admin.example.com/us-west/`
- `https://vpn-admin.example.com/europe/`

#### Option C: API Automation

Use WGDashboard's API to automate peer creation across multiple servers:

```python
import requests

servers = [
    {"name": "US East", "url": "http://us-east.example.com:10086", "config": "wg0"},
    {"name": "US West", "url": "http://us-west.example.com:10086", "config": "wg0"},
    {"name": "Europe", "url": "http://europe.example.com:10086", "config": "wg0"},
]

def create_peer_on_all_nodes(username):
    for server in servers:
        response = requests.post(
            f"{server['url']}/api/addPeers/{server['config']}",
            json={
                "name": f"{username}-{server['name']}",
                "DNS": "1.1.1.1",
                "endpoint_allowed_ip": "0.0.0.0/0",
                "mtu": 1420,
                "keepalive": 21
            },
            headers={"Authorization": "Bearer YOUR_API_KEY"}
        )
        print(f"Created peer on {server['name']}: {response.status_code}")

create_peer_on_all_nodes("John")
```

---

## Client Applications

### Official WireGuard Clients

**iOS (iPhone/iPad):**
- App: [WireGuard](https://apps.apple.com/app/wireguard/id1441195209)
- Publisher: WireGuard Development Team
- Free
- Features:
  - QR code scanning
  - Multiple tunnel support
  - On-demand activation
  - Widget support
  - Network-based auto-connect

**Android:**
- App: [WireGuard](https://play.google.com/store/apps/details?id=com.wireguard.android)
- Publisher: WireGuard Development Team
- Free
- Features:
  - QR code scanning
  - Multiple tunnel support
  - Always-on VPN
  - Per-app tunneling
  - Tasker integration

**Windows:**
- Download: [wireguard.com/install](https://www.wireguard.com/install/)
- Features:
  - GUI application
  - Multiple tunnel management
  - System tray icon
  - Log viewer

**macOS:**
- App: [Mac App Store - WireGuard](https://apps.apple.com/app/wireguard/id1451685025)
- Or: Download from wireguard.com
- Features:
  - Menu bar integration
  - Multiple tunnel support
  - Configuration editor

**Linux:**
- Package: `wireguard-tools`
- Command-line: `wg-quick`
- GUI options:
  - Network Manager integration
  - `wireguard-gtk`
  - `qomui`

### AmneziaWG Clients (Obfuscated WireGuard)

For configurations created with `awg` protocol:

**AmneziaWG App:**
- Website: [amnezia.org](https://amnezia.org)
- Available for: iOS, Android, Windows, macOS, Linux
- Supports obfuscation parameters
- Compatible with standard WireGuard when obfuscation is disabled

**When to Use:**
- In regions with VPN blocking
- Deep packet inspection environments
- Censorship circumvention
- Need for traffic obfuscation

---

## Advanced Features

### Peer Groups

Organize peers into logical groups for better management.

**Use Cases:**
- Departments (Engineering, Sales, HR)
- Access levels (Admin, User, Guest)
- Device types (Mobile, Desktop, IoT)

**How to Create:**
1. Go to configuration settings
2. Find **Peer Groups** section
3. Click **Add Group**
4. Name the group
5. Assign peers to groups

**Benefits:**
- Bulk operations on groups
- Filtering and searching
- Reports per group

---

### Scheduled Peer Jobs

Automate peer management with scheduled jobs.

**Available Jobs:**
- **Restrict:** Automatically disable peer at scheduled time
- **Delete:** Remove peer at specific date/time
- **Data Limit:** Restrict when data usage exceeds threshold

**Example Use Cases:**

**Trial Period:**
1. Create peer for trial user
2. Schedule delete job for 7 days from now
3. Peer automatically removed after trial

**Data Cap:**
1. Create peer with 10GB limit
2. Schedule restrict job when usage hits 10GB
3. Peer blocked when limit reached

**How to Create:**
1. Select peer
2. Click **Schedule Job**
3. Choose job type
4. Set trigger (time or data amount)
5. Click **Create**

---

### Real-Time Monitoring

Dashboard provides real-time metrics:

**Per-Peer Metrics:**
- Connection status (Active/Inactive)
- Latest handshake timestamp
- Data transferred (upload/download)
- Current endpoint (IP:port)
- Cumulative data usage

**Per-Configuration Metrics:**
- Total peers
- Active connections
- Total data transferred
- Per-peer breakdown

**Historical Data:**
- Transfer graphs (last 30 min, 24 hours, custom range)
- Session logs
- Endpoint history

---

### Restricted Peers

Temporarily block peers without deleting them.

**How to Restrict:**
1. Select one or more peers
2. Click **Restrict** or **Block**
3. Peers moved to restricted list

**Effect:**
- Peer removed from WireGuard configuration
- Cannot connect
- Configuration remains in database
- Data preserved

**How to Allow:**
1. Go to **Restricted Peers**
2. Select peers to restore
3. Click **Allow** or **Restore**
4. Peers re-added to active configuration

**Use Cases:**
- Temporary suspensions
- Security incidents
- Payment issues
- Policy violations

---

### Data Usage Reset

Reset peer data counters without deleting the peer.

**Reset Options:**
- **Total:** Reset all data counters to zero
- **Receive:** Reset only download counter
- **Sent:** Reset only upload counter

**How to Reset:**
1. Select peer
2. Click **Reset Data** or **More Actions**
3. Choose reset type
4. Confirm

**Use Cases:**
- Monthly data cap resets
- Billing cycles
- Testing and troubleshooting

---

### Configuration Backup & Restore

Protect your configurations with automated backups.

**Automatic Backups:**
- Created in: `/etc/wireguard/WGDashboard_Backup/`
- Includes: `.conf` file and `.sql` database dump
- Created: On configuration changes

**Manual Backup:**
1. Click configuration
2. Click **Backup** or **Download Backup**
3. ZIP file downloaded with:
   - Configuration file
   - Database dump
   - All peer data

**Restore from Backup:**
1. Click **Restore Configuration**
2. Upload backup ZIP file
3. Select restoration options
4. Click **Restore**

**Backup Best Practices:**
- Download backups weekly
- Store in secure location (encrypted)
- Test restoration process
- Keep offsite copies

---

### Ping & Traceroute Tools

Built-in network diagnostics:

**Ping Tool:**
1. Click configuration
2. Click **Tools** → **Ping**
3. Enter target IP or hostname
4. Click **Execute**
5. View results (latency, packet loss)

**Traceroute Tool:**
1. Click configuration
2. Click **Tools** → **Traceroute**
3. Enter target IP or hostname
4. Click **Execute**
5. View hop-by-hop path

**Use Cases:**
- Verify VPN connectivity
- Troubleshoot routing issues
- Test peer reachability
- Diagnose latency problems

---

## Troubleshooting

### Peer Shows "Stopped" Even When Client is Connected

**Cause:** Firewall blocking WireGuard port or routing issue

**Solution:**
1. Verify port is open:
   ```bash
   # Docker
   docker exec wgdashboard wg show wg0

   # Bare metal
   sudo wg show wg0
   ```

2. Check firewall:
   ```bash
   # UFW
   sudo ufw status
   sudo ufw allow 51820/udp

   # Firewalld
   sudo firewall-cmd --list-all
   sudo firewall-cmd --permanent --add-port=51820/udp
   sudo firewall-cmd --reload
   ```

3. Verify PostUp/PostDown rules are correct

4. Check server's public IP is accessible:
   ```bash
   # From client
   ping YOUR_SERVER_IP
   ```

---

### Client Can Connect But No Internet Access

**Cause:** Routing or NAT issue

**Solution:**

1. Verify IP forwarding enabled:
   ```bash
   # Check
   cat /proc/sys/net/ipv4/ip_forward
   # Should output: 1

   # Enable if needed
   sudo sysctl -w net.ipv4.ip_forward=1

   # Make permanent
   echo "net.ipv4.ip_forward=1" | sudo tee -a /etc/sysctl.conf
   ```

2. Check PostUp rules:
   - Ensure `eth0` matches your server's interface
   - Find your interface: `ip link show`

3. Verify client's Allowed IPs:
   - Should be `0.0.0.0/0` for full tunnel
   - Check in peer settings

4. Test DNS:
   ```bash
   # From client
   nslookup google.com
   ```

---

### "Peer Already Exists" Error When Creating Peer

**Cause:** IP address or public key already in use

**Solution:**
1. Check existing peers for conflicts
2. Use **Get Available IPs** to find free IP
3. If using existing keys, ensure public key is unique

---

### QR Code Won't Scan

**Causes & Solutions:**

1. **Poor lighting:** Ensure good light on QR code
2. **Screen brightness:** Increase dashboard screen brightness
3. **Camera focus:** Hold camera steady, adjust distance
4. **QR code size:** Zoom in or download QR as image
5. **Alternative:** Use config file download instead

---

### Dashboard Not Accessible After Installation

**Solutions:**

1. Check service status:
   ```bash
   # Docker
   docker ps
   docker logs wgdashboard

   # Bare metal
   sudo systemctl status wg-dashboard
   sudo journalctl -u wg-dashboard -n 50
   ```

2. Verify port is open:
   ```bash
   sudo netstat -tlnp | grep 10086
   ```

3. Check firewall:
   ```bash
   sudo ufw allow 10086/tcp
   ```

4. Try accessing from server itself:
   ```bash
   curl http://localhost:10086
   ```

---

### High Latency or Slow Speeds

**Solutions:**

1. **Lower MTU:**
   - Change from 1420 to 1380 or 1280
   - Update in peer settings
   - Re-download configuration

2. **Disable keepalive:**
   - Set to 0 if not behind NAT
   - Reduces unnecessary packets

3. **Choose closer server:**
   - Use geographically closer node
   - Check latency with ping tool

4. **Check server resources:**
   ```bash
   top
   htop
   ```

5. **Verify bandwidth:**
   - Test without VPN
   - Compare speeds

---

### Peers Not Showing After Creation

**Solution:**
1. Refresh the page (Ctrl+F5)
2. Check browser console for errors (F12)
3. Verify database:
   ```bash
   # Docker
   docker exec wgdashboard sqlite3 /data/wgdashboard.db "SELECT * FROM wg0_peers;"
   ```

---

## Best Practices

### Security

1. **Strong Passwords:**
   - Use complex dashboard password
   - Enable TOTP 2FA
   - Change default credentials immediately

2. **Limit Dashboard Access:**
   - Don't expose to public internet if possible
   - Use VPN to access dashboard
   - Consider IP whitelist

3. **Use Preshared Keys:**
   - Enable PSK for all peers
   - Provides quantum-resistant encryption
   - Small overhead, big security gain

4. **Regular Updates:**
   - Keep WGDashboard updated
   - Monitor security advisories
   - Update Docker images regularly

5. **Backup Encryption:**
   - Encrypt backup files
   - Store in secure location
   - Use strong passwords

6. **Audit Logs:**
   - Review connection logs regularly
   - Monitor for unusual activity
   - Set up alerts for failed attempts

---

### Performance

1. **Right-Size MTU:**
   - Test optimal MTU for your network
   - Usually 1420, but may vary
   - Lower if packet fragmentation occurs

2. **Persistent Keepalive:**
   - Use 21 seconds for mobile/NAT clients
   - Disable (0) for stable connections
   - Balance between stability and traffic

3. **Resource Monitoring:**
   - Monitor CPU and RAM usage
   - WireGuard is efficient but check at scale
   - Consider dedicated server for high load

4. **Database Maintenance:**
   - For SQLite: Regular VACUUM
   - Consider PostgreSQL for large deployments
   - Archive old data periodically

---

### Organization

1. **Naming Conventions:**
   - Use descriptive peer names
   - Include user name and device type
   - Example: `john.doe-iphone`, `alice.smith-laptop`

2. **Use Peer Groups:**
   - Organize by department, team, or purpose
   - Makes bulk operations easier
   - Improves reporting

3. **Document Configurations:**
   - Keep notes on each node's purpose
   - Document IP ranges
   - Record any custom settings

4. **Standardize Settings:**
   - Use consistent DNS across peers
   - Standardize MTU unless needed
   - Keep keepalive uniform

---

### User Experience

1. **Clear Instructions:**
   - Provide setup guides for users
   - Include screenshots
   - Offer multiple setup methods

2. **Responsive Support:**
   - Monitor user issues
   - Provide troubleshooting help
   - Keep contact information visible

3. **Testing:**
   - Test all configurations before deployment
   - Verify connectivity from multiple locations
   - Check with various client types

4. **Onboarding:**
   - Create welcome email template
   - Include setup video links
   - Provide FAQ document

---

### Scaling

1. **Plan IP Ranges:**
   - Use /24 (254 hosts) minimum
   - Consider /16 for large deployments
   - Don't overlap subnets between nodes

2. **Multiple Configurations:**
   - Split users across configs for performance
   - 100-200 peers per config recommended
   - Create configs by purpose or region

3. **Automation:**
   - Use API for bulk operations
   - Script user provisioning
   - Automate cleanup tasks

4. **Monitoring:**
   - Set up external monitoring
   - Track uptime
   - Monitor bandwidth usage
   - Alert on anomalies

---

## Conclusion

You now have a complete guide to building a professional, multi-node VPN platform with WGDashboard. You can:

✅ Install and configure WGDashboard
✅ Create WireGuard configurations for multiple nodes
✅ Add clients individually or in bulk
✅ Share configurations via QR codes, files, or time-limited links
✅ Manage multiple geographic VPN nodes
✅ Monitor connections and data usage in real-time
✅ Provide users with seamless app-based VPN access

### Next Steps

1. **Deploy your first node** following the installation guide
2. **Create test peers** and verify connectivity
3. **Set up additional nodes** in different locations
4. **Document your setup** for future reference
5. **Plan your IP addressing** scheme
6. **Create user onboarding** materials
7. **Set up monitoring** and alerts

### Additional Resources

- **Official Website:** [wgdashboard.dev](https://wgdashboard.dev)
- **GitHub Repository:** [github.com/WGDashboard/WGDashboard](https://github.com/WGDashboard/WGDashboard)
- **Discord Community:** [discord.gg/72TwzjeuWm](https://discord.gg/72TwzjeuWm)
- **Reddit:** [r/WGDashboard](https://www.reddit.com/r/WGDashboard/)
- **WireGuard Official:** [wireguard.com](https://www.wireguard.com)

---

**Document Version:** 1.0
**Last Updated:** November 2024
**Compatibility:** WGDashboard v4.3.0+

---

*This guide is maintained by the WGDashboard community. For corrections or improvements, please submit an issue or pull request on GitHub.*
