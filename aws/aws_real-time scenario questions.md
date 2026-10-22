1. Production Website Suddenly Becomes Slow
Question:
Users report that the application is responding very slowly. How would you troubleshoot?
Answer:
 My approach: 
  1. Check CloudWatch metrics:
     -> CPU Utilization
     -> Memory usage
     -> Disk utilization
     -> Network traffic
  2. Check Load Balancer metrics:
     -> Target response time
     -> Healthy hosts
  3. Verify application logs.
  4. Check database performance:
     -> Slow queries
     -> Connection count
  5. Check Kubernetes pods:
     Shell:
       # kubectl top pod
       # kubectl top node
  6. Verify recent deployments.
  7. Rollback if issue started after deployment.

Interview Tip: Always start from monitoring dashboards before making assumptions.

2. Entire Application is Down
Question:
Production website is unavailable. What would you do first?
Answer:
Follow Layer-by-Layer troubleshooting:
  DNS
  ↓
  Load Balancer
  ↓
  Ingress
  ↓
  Service
  ↓
  Pods
  ↓
  Database

Commands:
  Shell:
    nslookup myapp.com
    kubectl get ingress
    kubectl get svc
    kubectl get pods
    kubectl logs pod-name

Check:
  DNS resolution
  Load balancer health
  Pod readiness
  Application logs
  Database connectivity

3. Pod Keeps Restarting (CrashLoopBackOff)
Question:
A pod is restarting continuously. How will you troubleshoot?
Answer:
 Shell:
  kubectl get pods
  kubectl describe pod app-pod
  kubectl logs app-pod
  kubectl logs app-pod --previous

Common causes:
  Wrong environment variables
  Memory limits exceeded
  Missing secrets
  Database connection failures
  Application startup failures

4. Node Goes Not Ready in EKS
Question:
One worker node becomes NotReady. What's your action plan?
Answer:
 Shell:
  kubectl get nodes
  kubectl describe node node-name

Check:
  kubelet status
  Disk space
  Memory usage
  Node networking

Login to node:
 Shell:
  systemctl status kubelet
  df -h
  free -m

If unhealthy:
Cordone node: 
A cordon operation marks a Kubernetes node as unschedulable. Existing workloads continue running on the node, but Kubernetes will not schedule any new pods onto it. It is commonly used before node maintenance, upgrades, or troubleshooting activities. After maintenance, the node can be made schedulable again using kubectl uncordon.
Drain workloads: 
kubectl drain is used to safely remove all workload pods from a node so that maintenance can be performed on that node.
Replace node through ASG
 Shell
  kubectl drain node-name --ignore-daemonsets

5. High CPU Utilization in EC2
Question:
An EC2 instance CPU is consistently above 90%.
Answer:
Check:
 Shell:
  top
  htop 
  ps aux --sort=-%cpu
top - provides real-time system monitoring.
htop - is an interactive and user-friendly version of top.
ps aux --sort=-%cpu - displays all processes sorted by highest CPU consumption for troubleshooting performance issues.

Identify:
  Application process
  Memory leak
  Infinite loop

Possible actions:
  Scale vertically
  Scale horizontally
  Optimize application
  Enable Auto Scaling

6. AWS Bill Suddenly Increased
Question:
Your AWS cost doubled this month. How do you investigate?
Answer:
 Check:
  AWS Cost Explorer
  Billing Dashboard
  Resource inventory

Look for:
  Unused EC2 instances
  Idle EBS volumes
  NAT Gateway charges
  Data transfer charges
  Load Balancers
  Large EKS clusters

Use tags for cost allocation.

7. S3 Bucket Accidentally Deleted Production Files
Question:
Critical files were deleted from S3.
Answer:
If versioning enabled:
 S3
  → Versions
  → Restore previous version

Best practices:
  Enable Versioning
  Enable MFA Delete
  Cross-region replication
  Regular backups

8. RDS Database is Running Out of Storage
Answer:
 Check:
  CloudWatch
  → FreeStorageSpace

Actions:
  Increase storage online
  Purge old data
  Enable storage autoscaling
  Archive historical records

Short-term: Increase storage.
Long-term: Retention policy.

9. Deployment Failed in Production
Question:
A deployment failed. What's your rollback strategy?
Kubernetes:
 Shell:
  kubectl rollout history deployment nginx
  kubectl rollout undo deployment nginx

ECS:
 Rollback previous task definition.

CI/CD:
 Identify failing stage
 Rollback deployment
 Notify stakeholders
 Conduct RCA

10. ALB Shows Unhealthy Targets
Answer
Check:
 Shell:
  kubectl get pods
  kubectl get svc
  kubectl describe ingress

Validate:
 Health check path
 Application port
 Security group
 Target group configuration

Very common issue:
 Health Check: /health
 Application exposes: /api/health

Mismatch causes failures.

11. Secrets Exposed in GitHub Repository
Question:
Developer accidentally committed AWS keys.
Answer:
Immediate actions:
 Disable exposed keys.
 Create new keys.
 Review CloudTrail activity.
 Rotate all impacted credentials.
 Use AWS Secrets Manager.

Prevention:
 GitHub Secret Scanning
 Pre-commit hooks
 IAM Roles instead of access keys

12. Terraform State File Corrupted
Answer:
Best practices:
 S3 Backend
 +
 DynamoDB Locking

Recovery:
 Restore previous version from S3
 Verify resources
 
Run:
 Shell:
  terraform refresh
  terraform plan

13. Jenkins Server Down
Question:
Builds stopped because Jenkins is unavailable.
Answer:
Check:
 Shell:
  systemctl status jenkins
  journalctl -u jenkins

Verify:
 Disk full
 Java issue
 Plugin issue
 Memory issue

Restore:
 Jenkins backup
 EBS snapshot
 Configuration as Code

14. EKS Pods Cannot Pull Docker Images
Answer:
Common checks:
Shell:
 kubectl describe pod pod-name

Errors:
 ImagePullBackOff
 ErrImagePull

Verify:
 ECR repository exists
 IAM permissions
 Image tag exists
 Network access

Check:
 Shell:
  aws ecr describe-images
  
15. Database Connection Timeout
Question:
Application cannot connect to RDS.
Answer:
Verify:
 Security Groups
 NACLs
 Route Tables
 DB endpoint
 DB availability

Test:
 Shell:
  telnet rds-endpoint 3306
  nc -zv rds-endpoint 3306
  
16. Memory Leak in Kubernetes Pod
Answer:
Check:
 Shell:
  kubectl top pod

Investigate:
 Shell:
  kubectl describe pod

Symptoms:
 OOMKilled
 Memory keeps increasing

Fixes:
 Application analysis
 Increase limits
 HPA/VPA implementation

17. Auto Scaling Not Launching Instances
Answer:
Check:
 ASG Activity History

Verify:
 Launch template
 Subnet availability
 Security groups
 Instance quota
 AMI validity

18. SSL Certificate Expired
Question:
Production site SSL expired.
Answer:
Check:
 Shell:
  openssl s_client -connect myapp.com:443

Renew:
 ACM certificate
 Update ALB listener

Best Practice: Enable ACM auto-renewal.

19. One Microservice Cannot Reach Another
Kubernetes Troubleshooting
Shell:
 kubectl get svc
 kubectl get endpoints
 kubectl describe networkpolicy

Verify:
 Service name
 Namespace
 Network policies
 DNS resolution

Test:
 Shell:
  nslookup service-name
  curl service-name

20. How Would You Handle a Sev-1 Production Incident?
Answer:
 Acknowledge incident.
 Create bridge call.
 Assess impact.
 Restore service quickly.
 Rollback if needed.
 Engage relevant teams.
 Continuous updates.
 Root Cause Analysis.
 Prevent recurrence.

Manager Round Answer:
 My first priority is service restoration, not root cause analysis. Once the service is stable, I perform RCA, document findings, and implement preventive actions.

 Real-Time Scenario Questions (Very Common)
Q: An EC2 server is unreachable. How do you troubleshoot?
Answer:
Verify EC2 state.
Check Security Group.
Check NACL.
Verify Route Tables.
Review System Status Checks.
Confirm SSH key.
Review CloudWatch metrics.
Check OS logs.

Q: S3 bucket is accessible publicly. How do you secure it?
Answer:
Enable Block Public Access.
Review Bucket Policy.
Restrict IAM permissions.
Enable encryption.
Enable access logging.

Q: Production EKS application is down. How do you troubleshoot?
Answer:
Shell:
kubectl get pods -A
kubectl describe pod <pod-name>
kubectl logs <pod-name>
kubectl get events
kubectl get svc
kubectl get ingress
kubectl get nodes

Check:
Pod status
Node health
Service endpoints
Ingress configuration
Load Balancer connectivity

HR + Manager Round Question
Tell me about yourself.
Answer (6 Years DevOps):
"I have around 7 years of experience in DevOps and Cloud engineering. My expertise includes AWS, Kubernetes, Docker, Terraform, Ansible, Jenkins, GitHub Actions, Linux, and
Monitoring tools. I have designed and managed CI/CD pipelines, automated infrastructure provisioning using Terraform, implemented containerized workloads on EKS, and handled
production deployments with high availability and security. Currently, I am focused on Kubernetes administration, AWS cloud operations, and infrastructure automation."

