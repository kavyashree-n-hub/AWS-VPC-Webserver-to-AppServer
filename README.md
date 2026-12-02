# AWS VPC Project – Connecting a Web Server to an App Server

A hands-on project building a custom AWS VPC from scratch, with public and private subnets, routing, security groups, and a NAT Gateway — then launching a web server and an app server and connecting them securely.

## Architecture

![VPC architecture diagram](images/vpc-architecture-diagram.png)

<details>
<summary>Mermaid source (renders automatically on GitHub)</summary>

```mermaid
flowchart TB
    IGW([Internet Gateway<br/>IGW_Project])

    subgraph VPC["VPC_Project — 10.0.0.0/16"]
        subgraph Public["Public Subnet — 10.0.1.0/24"]
            Web["Web_Server_1<br/>Public SG<br/>Public IP"]
            NAT["NAT Gateway<br/>NGW_Project"]
        end
        subgraph Private["Private Subnet — 10.0.2.0/24"]
            App["App_Server_1<br/>Private SG<br/>No public IP"]
        end
        PubRT[("Public Route Table<br/>0.0.0.0/0 → IGW")]
        PrivRT[("Private Route Table<br/>0.0.0.0/0 → NAT")]
    end

    Internet((Internet)) --- IGW
    IGW --- Web
    Web -- "SSH (private IP)" --> App
    App -- "outbound only" --> NAT
    NAT --> IGW
    Public -.-> PubRT
    Private -.-> PrivRT
```

</details>

## What this project covers

- Creating a custom VPC (`10.0.0.0/16`) instead of using the default one
- Splitting it into a **public subnet** (`10.0.1.0/24`) and a **private subnet** (`10.0.2.0/24`)
- Attaching an **Internet Gateway** and routing public subnet traffic through it
- Setting up a **NAT Gateway** so the private subnet gets outbound internet access without being publicly reachable
- Creating two **security groups** — a public one open to the web server, and a private one that only accepts traffic from the public SG
- Launching two EC2 instances: a **web server** in the public subnet and an **app server** in the private subnet
- Connecting from the web server to the app server over SSH using their private IP, and verifying the app server reaches the internet through the NAT Gateway

## Steps

### 1. Create the VPC
- VPC only, name `VPC_Project`, CIDR `10.0.0.0/16`

### 2. Create subnets
- `Public_Subnet` — `10.0.1.0/24`
- `Private_Subnet` — `10.0.2.0/24`

### 3. Create and attach an Internet Gateway
- `IGW_Project`, attached to `VPC_Project`

### 4. Create route tables
- `Public_Route_table` — route `0.0.0.0/0` → Internet Gateway, associated with `Public_Subnet`
- `Private_Route_table` — configured in step 9 once the NAT Gateway exists

### 5. Create security groups
- `Public_SG` — inbound: all TCP from anywhere
- `Private_SG` — inbound: all TCP, source restricted to `Public_SG`

### 6. Launch the web server (public subnet)
- Amazon Linux, `t3.micro`/`t3.small` (free tier), `Public_Subnet`, auto-assign public IP enabled, `Public_SG`

### 7. Launch the app server (private subnet)
- Amazon Linux, same instance type, `Private_Subnet`, auto-assign public IP disabled, `Private_SG`, reused the web server's key pair

### 8. Create a NAT Gateway
- `NGW_Project`, in the public subnet, with an automatically allocated Elastic IP

### 9. Configure the private route table
- Add route `0.0.0.0/0` → NAT Gateway, associate with `Private_Subnet`

### 10. Connect the web server to the app server
- SSH into the web server using its public IP
- From the web server, SSH into the app server using its **private** IP
- Confirmed the app server has outbound internet access (via the NAT Gateway) by pinging `google.com`

## Verification

Connected to the app server (private subnet) and confirmed outbound internet connectivity through the NAT Gateway:

![SSH connectivity test](images/ssh-connectivity-test.png)

## Key learnings

- How a VPC's subnets, route tables, and gateways work together to separate public-facing and internal resources
- Why a NAT Gateway is needed: it lets private-subnet instances reach the internet for updates/packages without being directly reachable from it
- Security group chaining — restricting the private SG's inbound source to the public SG's ID, instead of an IP range, so only traffic from the web tier reaches the app tier
- Validating connectivity end-to-end: public → web server → app server (private) → internet via NAT

## Tools used

AWS VPC, EC2, Internet Gateway, NAT Gateway, Route Tables, Security Groups, SSH (MobaXterm/PuTTY)
