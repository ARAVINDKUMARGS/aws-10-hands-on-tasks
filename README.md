# AWS — 10 Hands-On Tasks

A collection of 10 practical AWS hands-on tasks covering EC2 instance launch and connection methods, static website hosting, and GitHub Pages — with step-by-step professional documentation.

🔗 **LinkedIn post:** https://www.linkedin.com/feed/update/urn:li:ugcPost:7543982030485721088/

## 📄 Documentation in this repository

- **AravindKumar-GS-AWS-HandsOn-Professional-Documentation.pdf** — full professional documentation with detailed steps for every task.
- **Carousel-Final.pdf** — the LinkedIn carousel summarising these tasks.

## 🛠️ The 10 Tasks

| # | Task | Steps summary |
|---|------|---------------|
| 1 | Launch Amazon Linux EC2 instance without a key pair | Launch the instance, connect using EC2 Instance Connect, and verify access. |
| 2 | Launch Windows EC2 instance with a key pair and connect via RDP | Launch the instance, retrieve/decrypt the administrator password with the key pair, connect over RDP, and verify the desktop. |
| 3 | Connect to Amazon Linux via Command Prompt (CMD) | Launch the instance, open CMD, connect over SSH, and verify the session. |
| 4 | Connect to Amazon Linux via Git Bash | Launch the instance, open Git Bash, connect over SSH, and verify the session. |
| 5 | Connect to Amazon Linux via MobaXterm | Launch the instance, configure the SSH session in MobaXterm, connect, and verify. |
| 6 | Connect to Amazon Linux via PuTTY | Launch the instance, configure PuTTY for SSH, connect, and verify. |
| 7 | Host a static website (Password Generator) on Amazon S3 | Create an S3 bucket, upload the website files, enable static website hosting, and verify the site loads. |
| 8 | Host a website using GitHub Pages | Push the site files to GitHub, enable GitHub Pages, and verify the published site. |
| 9 | Launch a Red Hat AMI instance and connect via SSH | Launch the Red Hat instance, connect over SSH, and verify access. |
| 10 | Launch Ubuntu with a key pair and connect via PuTTY | Launch the Ubuntu instance, convert/use the key in PuTTY, connect over SSH, and verify. |

## 🔐 Security note

For every EC2 task, inbound SSH (port 22) and RDP (port 3389) access in the security group was restricted to **My IP only** — never opened to the whole internet.

## ✅ General workflow for each task

1. **Launch** — configure and start the instance/service in AWS.
2. **Connect** — access it using the method for that task (Instance Connect, RDP, CMD, Git Bash, MobaXterm, PuTTY, S3 endpoint, or GitHub Pages).
3. **Verify** — confirm the connection or website works as expected.

See the professional documentation PDF in this repository for the complete step-by-step guide with screenshots.
