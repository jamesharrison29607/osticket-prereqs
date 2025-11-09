<p align="center">
  <img src="https://i.imgur.com/Clzj7Xs.png" alt="osTicket logo"/>
</p>

<h1>osTicket - Prerequisites and Installation</h1>
<p>This tutorial outlines the prerequisites and installation of the open-source help desk ticketing system osTicket.<br /></p>

# osTicket Installation on Azure VM

This repository provides detailed steps and scripts for setting up **osTicket** on a **Microsoft Azure** Virtual Machine (VM) using **Remote Desktop** (RDP) or **SSH** (for Linux VMs). It includes prerequisites, installation steps, and troubleshooting tips.

## Prerequisites

Before you begin, ensure that you have the following:
- **Azure account** and active **subscription**
- **Ubuntu 20.04 LTS** or **Windows Server** VM (using RDP for Windows, SSH for Linux)
- **RDP** (for Windows) or **SSH** (for Linux) access to your VM
- Basic knowledge of **Linux commands** or using **Remote Desktop**

---

## Steps

### Step 1: Create an Azure Virtual Machine (VM)

1. **Sign in to the Azure Portal**:
   - Go to [https://portal.azure.com](https://portal.azure.com) and sign in.

2. **Create a New Virtual Machine**:
   - In the Azure Portal, click on **"Create a resource"** → **"Virtual Machine"** under **Compute**.
   - Choose an appropriate **Subscription** and **Resource Group**.
   - Set **Region**, **VM Name**, and **Image** (e.g., Ubuntu 20.04 LTS).
   - Select the VM size (e.g., `Standard B1s`).
   - Choose **SSH** for **Linux** or **RDP** for **Windows**.

3. **Configure Networking**:
   - Allow **Public IP** to access the VM.
   - Ensure **SSH (Linux)** or **RDP (Windows)** ports are open for remote access.

4. **Create the VM**:
   - After reviewing the settings, click **Create**.
   - Once the VM is created, note the **Public IP address** for connecting via **SSH (Linux)** or **RDP (Windows)**.

---

### Step 2: Connect to Your Virtual Machine

#### For Ubuntu (SSH):

1. **Open your terminal** and use the SSH command to connect:
   ```bash
   ssh username@<VM_IP>


---
   
2. **Step 3: Install Prerequisites**  
   - For Ubuntu: This section includes installation commands for **Apache**, **MySQL**, **PHP**, and required PHP extensions.
   - For Windows: We recommend using **XAMPP**, a software package that comes with **Apache**, **MySQL**, and **PHP**.
   
3. **Step 4: Download and Install osTicket**  
   - This explains how to **clone the osTicket repository** and install it in the correct directory. Additionally, it shows how to **create a MySQL database** for osTicket and link it during the setup process.

4. **Step 5: Final Configuration and Testing**  
   - Once the installation is complete, this section guides users to access osTicket via the web browser to begin using the application.
   
5. **Troubleshooting**  
   - Provides solutions to common issues, such as Apache not starting, database errors, or permission issues.

---


