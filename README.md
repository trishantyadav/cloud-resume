# Automated Cloud Resume Challenge

A production-grade, fully automated cloud resume infrastructure hosted on AWS and deployed via a secure CI/CD pipeline. 

## 🌐 Live Demo
You can view the live deployment here: [d3876ubmmc6ugt.cloudfront.net](https://d3876ubmmc6ugt.cloudfront.net)

## 🏗️ Architecture Overview
This project shifts away from traditional server-based web hosting, implementing a modern, cost-efficient, and highly secure serverless delivery edge:

1. **Source Control:** GitHub acts as the centralized Source Code Management (SCM) repository.
2. **CI/CD Automation:** GitHub Actions handles compilation, cloud resource synchronization, and automatic cache invalidation.
3. **Cloud Storage (Origin):** Amazon S3 stores the static web assets inside a completely private object bucket.
4. **Global Distribution (CDN):** AWS CloudFront distributes content globally with low latency using an exclusive Origin Access Control (OAC) handshake.

## 🛠️ Technical Stack
* **Cloud Platform:** Amazon Web Services (AWS S3, CloudFront, IAM)
* **DevOps & Automation:** GitHub Actions, Git
* **Frontend:** HTML5, CSS3

## 🔒 Security Implementations
* **Least-Privilege Access:** Created a restricted programmatic AWS IAM deployment identity dedicated strictly to S3 syncing and CloudFront cache invalidation.
* **Cryptographic Isolation:** No raw credentials or secret cloud keys are stored inside the code. Authentication is handled using secure GitHub Secrets.
* **Private Origin Isolation:** Explicitly blocked all public access to the S3 bucket; web traffic is authorized exclusively through the CloudFront CDN edge gateway using an Origin Access Control (OAC) policy.

## 🚀 CI/CD Pipeline Workflow
The workflow is configured via `.github/workflows/deploy.yml` and triggers automatically on every code commit:
* **Checkout:** Pulls down the latest workspace tracking snapshot.
* **Configure Credentials:** Dynamically authenticates to AWS using stored tokens.
* **S3 Sync:** Synchronizes local structural layout edits directly to the cloud bucket origin.
* **Cache Invalidation:** Issues an explicit edge invalidation across the CDN distribution nodes so code updates refresh live on the internet immediately.