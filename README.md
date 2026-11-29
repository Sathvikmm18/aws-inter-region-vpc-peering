
# AWS Multi-Region Private Network Connectivity

![AWS](https://img.shields.io/badge/AWS-Cloud-FF9900?logo=amazonwebservices)
![VPC](https://img.shields.io/badge/AWS-VPC-8C4FFF)
![EC2](https://img.shields.io/badge/AWS-EC2-FF9900)
![Linux](https://img.shields.io/badge/Linux-Operating_System-FCC624?logo=linux)
![Status](https://img.shields.io/badge/Status-Completed-success)

## Project Overview

Implemented an AWS inter-region VPC peering solution
to establish private, bidirectional network connectivity
between development and production environments located
in different AWS regions within the same AWS account.

This project demonstrates enterprise cloud networking,
network segmentation, cross-region routing and private
infrastructure communication.

## Architecture

```mermaid
flowchart LR
    subgraph AWS["AWS Cloud - Same Account"]
        subgraph DEV["N. Virginia - us-east-1"]
            subgraph VPC1["Development VPC"]
                A["EC2: dev-server<br/>10.0.1.112"]
                B["Route Table"]
                A <--> B
            end
        end

        B <--> P["Inter-Region<br/>VPC Peering"]

        subgraph PROD["N. California - us-west-1"]
            subgraph VPC2["Production VPC"]
                C["Route Table"]
                D["EC2: prod-server<br/>192.168.1.164"]
                C <--> D
            end
        end

        P <--> C
    end
```

## AWS Services Used

| Service | Purpose |
|---|---|
| Amazon VPC | Network isolation |
| Amazon EC2 | Compute infrastructure |
| VPC Peering | Cross-region private connectivity |
| Route Tables | Network traffic routing |
| Security Groups | Network access control |
| Subnets | Network segmentation |

## Infrastructure Configuration

| Component | Development | Production |
|---|---|---|
| Region | us-east-1 | us-west-1 |
| Location | N. Virginia | N. California |
| VPC Name | dev-vpc | prod-vac |
| EC2 Instance | dev-server | prod-server |
| Private IP | 10.0.1.112 | 192.168.1.164 |
| AWS Account | Same Account | Same Account |

## Implementation

### 1. Development VPC Creation

Created a dedicated development VPC in the
N. Virginia AWS region with CIDR 10.0.0.0/16.

![Development VPC](screenshots/01-development-vpc.png)

### 2. Production VPC Creation

Created a separate production VPC in the
N. California AWS region.

![Production VPC](screenshots/02-production-vpc.png)

### 3. EC2 Instance Deployment

Deployed EC2 instances within their respective
VPC environments to simulate development and
production workloads.

![EC2 Deployment](screenshots/03-ec2-deployment.png)

### 4. Inter-Region VPC Peering

Created a VPC peering connection between the
development and production VPCs.

Accepted the peering request in the destination
AWS region.

![VPC Peering](screenshots/04-vpc-peering.png)

### 5. Route Tables and Network Security

- Configured cross-VPC routing.
- Enabled traffic through the VPC peering connection.
- Allowed the required ICMP communication.
- Established bidirectional private network access.

### 6. Development to Production Connectivity

Executed the following command from the development
EC2 instance:

```bash
ping 192.168.1.164
```

Successfully received ICMP responses from the
production server.

![Dev to Prod](screenshots/05-dev-to-prod-test.png)

### 7. Production to Development Connectivity

Executed the following command from the production
EC2 instance:

```bash
ping 10.0.1.112
```

Successfully received ICMP responses from the
development server.

![Prod to Dev](screenshots/06-prod-to-dev-test.png)

## Project Results

| Test | Result |
|---|---|
| Inter-Region VPC Peering | Successful |
| Development to Production | Successful |
| Production to Development | Successful |
| Private IP Communication | Successful |
| Observed Round-Trip Latency | Approximately 58.3 ms |

## Real-World Use Cases

- Enterprise multi-region cloud infrastructure
- Cross-region application communication
- Development and production network integration
- Distributed application architecture
- Disaster recovery network connectivity

## Skills Demonstrated

- AWS Cloud Networking
- Amazon VPC Architecture
- Amazon EC2 Deployment
- Inter-Region VPC Peering
- Network Routing
- IP Addressing and Subnetting
- Network Security
- Linux Administration
- Infrastructure Troubleshooting

## Future Enhancements

- Terraform infrastructure automation
- GitHub Actions for Terraform validation
- VPC Flow Logs for network monitoring
- Application-level connectivity testing
- AWS Transit Gateway integration
- On-premises hybrid connectivity using Site-to-Site VPN

## Cost Management

- Terminate unused EC2 instances.
- Delete unnecessary VPC peering connections.
- Remove unused networking resources.
- Monitor cross-region data transfer charges.
- Monitor public IPv4 and EC2 charges.

## Author

**Sathvik M M**

DevOps | Cloud Engineering | DevSecOps

- Portfolio: https://sathvikmm.in
- GitHub: https://github.com/Sathvikmm18
- LinkedIn: https://linkedin.com/in/sathvik-m-m-a0185332b
