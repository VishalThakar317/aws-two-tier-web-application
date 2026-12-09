
# AWS Two-Tier Web Application Deployment

## 📌 Project Overview

This project demonstrates the deployment of a PHP-based web application with a MySQL database using a Two-Tier Architecture on Amazon Web Services (AWS).

The application is hosted on an Amazon EC2 Web Server, while the MySQL database runs on a separate EC2 Database Server inside a private subnet.

The main objective of this project is to understand AWS networking, server configuration, database connectivity, and secure communication between application and database tiers.

## 🏗️ Architecture

The project follows a Two-Tier Architecture:

- **Web Tier:** Hosts the PHP application using Apache HTTP Server.
- **Database Tier:** Stores application data using MySQL Server.

### Architecture Flow

```text
                 Internet
                    |
                    |
             Internet Gateway
                    |
                    |
              Public Subnet
                    |
             Web EC2 Instance
             Apache + PHP
                    |
                    | MySQL (3306)
                    |
             Private Subnet
                    |
              Database EC2
                MySQL 8.0
                    |
                Database
                myDatabase
```

## ☁️ AWS Services Used

| AWS Service | Purpose |
|---|---|
| Amazon EC2 | Hosting Web and Database Servers |
| Amazon VPC | Creating an isolated network |
| Public Subnet | Hosting the Web Server |
| Private Subnet | Hosting the Database Server |
| Internet Gateway | Providing internet connectivity to the public subnet |
| Security Groups | Controlling inbound and outbound traffic |
| NAT Gateway | Temporary internet access during private server installation |

## 🛠️ Technologies Used

- Amazon Linux 2023
- Apache HTTP Server
- PHP
- MySQL 8.0
- HTML
- AWS Networking
- Linux Commands

## 📂 Project Structure

```text
aws-two-tier-web-application/
│
├── index.php
├── dbtest.example.php
├── README.md
└── .gitignore
```

**Note:** `dbtest.example.php` contains placeholder database credentials. Actual database credentials are not included in this repository.

## ⚙️ Deployment Overview

### 1. AWS Network Configuration
- Created a custom VPC.
- Created public and private subnets.
- Attached an Internet Gateway.
- Configured route tables.
- Created separate Security Groups for Web and Database Servers.

### 2. Web Server Configuration
- Launched an Amazon Linux 2023 EC2 instance in the public subnet.
- Installed Apache HTTP Server.
- Installed PHP and MySQL connectivity support.
- Deployed the PHP application files.
- Configured Apache to serve the application.

### 3. Database Server Configuration
- Launched a separate EC2 instance in the private subnet.
- Installed MySQL 8.0.
- Created the `myDatabase` database.
- Created a dedicated database user.
- Created the `guestbook` table.
- Configured MySQL access for the Web Server.

### 4. Application and Database Connectivity
- Configured the application to connect to the private database server.
- Used the private IP address for database communication.
- Tested database connectivity from the Web Server.

## 🔐 Security Implementation

- Web Server deployed in a public subnet.
- Database Server deployed in a private subnet.
- Database Server does not have a public IP address.
- SSH access is restricted through Security Group rules.
- MySQL port 3306 is allowed only from the Web Server Security Group.
- Database credentials are not included in this public repository.

## ✅ Project Testing

Successfully tested the complete application workflow:

1. Accessed the PHP application through the Web Server's public IP.
2. Submitted a Guestbook form with a name and message.
3. Verified that the submitted information was stored in the MySQL database.
4. Confirmed successful communication between the Web and Database tiers.

**Result:** Successfully deployed and tested the PHP application with a separate MySQL database on AWS EC2.

## 💡 Key Learnings

Through this project, I gained practical experience in:

- AWS EC2 instance deployment and management.
- VPC, Subnet, and Route Table configuration.
- Internet Gateway and NAT Gateway concepts.
- Public and Private Network Architecture.
- Security Group configuration.
- Linux server administration.
- Apache and PHP installation.
- MySQL installation and database management.
- Application-to-database connectivity.
- Troubleshooting deployment issues.

## 💰 Cost Management

- Used a temporary NAT Gateway during the installation process.
- Deleted the NAT Gateway after completing the required installations.
- Released the associated Elastic IP address.
- Monitored AWS resources to avoid unnecessary charges.

**Note:** Running EC2 instances and attached EBS volumes may incur AWS charges depending on the account's pricing and free-tier eligibility.

## 👨‍💻 Author

**Cloud Computing / AWS Hands-on Project**

Built as a practical project to demonstrate AWS infrastructure deployment, Linux administration, networking, and database connectivity.
