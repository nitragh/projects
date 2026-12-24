AWS Three-Tier Web Application Infrastructure Implementation

Project Overview

This project demonstrates the design and implementation of a secure and scalable web application hosting environment on Amazon Web Services (AWS).

The project follows a simulated business requirement in which a company wants to migrate its existing website and database infrastructure to AWS.

Business Requirements

- Host an existing web application on AWS.
- Make the application accessible through a public domain.
- Secure the database from direct internet access.
- Implement load balancing.
- Configure infrastructure monitoring.
- Establish database backup and recovery.

AWS Services Used

Service| Purpose
Amazon VPC| Network isolation
Public and Private Subnets| Network segmentation
Internet Gateway| Public connectivity
NAT Gateway| Private outbound connectivity, if required
Amazon EC2| Application hosting
Application Load Balancer| Traffic distribution
Amazon RDS MySQL| Database management
Amazon S3| Object storage
AWS IAM| Identity and access management
Amazon CloudWatch| Monitoring and alerting
Amazon Route 53| DNS management
AWS Certificate Manager| SSL/TLS certificates

Architecture

<img width="1536" height="1024" alt="AWS Three-Tier Architecture Infographic" src="https://github.com/user-attachments/assets/bd6c4679-195f-407c-a650-84b33b0bf1d6" />


Implementation Phases

1. Customer requirement gathering.
2. Business and technical requirement documentation.
3. AWS architecture design.
4. VPC and networking implementation.
5. EC2 application server configuration.
6. RDS MySQL implementation.
7. Application Load Balancer configuration.
8. Domain and HTTPS configuration.
9. Security implementation.
10. CloudWatch monitoring and backup.
11. Application testing and documentation.

Security Considerations

- Database deployed without public accessibility.
- Security groups configured using least privilege.
- IAM permissions restricted to required actions.
- HTTPS enabled for application access.
- Monitoring and backup procedures established.

Testing

Document actual results for:

- Website accessibility.
- Application-to-database connectivity.
- Load balancer health checks.
- HTTPS connectivity.
- CloudWatch alarms.
- Database backup and restoration.

Project Status

Hands-on portfolio project. Implementation status and test results are documented phase by phase.

Author

Nithiya Ananthi

AWS Cloud Computing Trainer | AWS Infrastructure Implementation

Disclaimer

This is a simulated customer business scenario developed as a hands-on AWS portfolio project. It does not represent a paid customer deployment.
