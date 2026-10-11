1. Production Website Suddenly Becomes Slow
##Question:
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
Cordone node
Drain workloads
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

Kubernetes
Shell
kubectl rollout history deployment nginx
 
kubectl rollout undo deployment nginx
ECS

Rollback previous task definition.

CI/CD
Identify failing stage
Rollback deployment
Notify stakeholders
Conduct RCA
10. ALB Shows Unhealthy Targets
Answer

Check:

Shell
kubectl get pods
 
kubectl get svc
 
kubectl describe ingress

Validate:

Health check path
Application port
Security group
Target group configuration

Very common issue:

Plain Text
Health Check: /health
 
Application exposes: /api/health
``

Mismatch causes failures.

11. Secrets Exposed in GitHub Repository
Question

Developer accidentally committed AWS keys.

Answer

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
Answer

Best practices:

Plain Text
S3 Backend
+
DynamoDB Locking

Recovery:

Restore previous version from S3
Verify resources
Run:
Shell
terraform refresh
 
terraform plan
13. Jenkins Server Down
Question

Builds stopped because Jenkins is unavailable.

Answer

Check:

Shell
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
Answer

Common checks:

Shell
kubectl describe pod pod-name

Errors:

Plain Text
ImagePullBackOff
ErrImagePull

Verify:

ECR repository exists
IAM permissions
Image tag exists
Network access

Check:

Shell
aws ecr describe-images
15. Database Connection Timeout
Question

Application cannot connect to RDS.

Answer

Verify:

Security Groups
NACLs
Route Tables
DB endpoint
DB availability

Test:

Shell
telnet rds-endpoint 3306
 
nc -zv rds-endpoint 3306
16. Memory Leak in Kubernetes Pod
Answer

Check:

Shell
kubectl top pod

Investigate:

Shell
kubectl describe pod

Symptoms:

OOMKilled
Memory keeps increasing

Fixes:

Application analysis
Increase limits
HPA/VPA implementation
17. Auto Scaling Not Launching Instances
Answer

Check:

Plain Text
ASG Activity History

Verify:

Launch template
Subnet availability
Security groups
Instance quota
AMI validity
18. SSL Certificate Expired
Question

Production site SSL expired.

Answer

Check:

Shell
openssl s_client -connect myapp.com:443

Renew:

ACM certificate
Update ALB listener

Best Practice: Enable ACM auto-renewal.

19. One Microservice Cannot Reach Another
Kubernetes Troubleshooting
Shell
kubectl get svc
 
kubectl get endpoints
 
kubectl describe networkpolicy

Verify:

Service name
Namespace
Network policies
DNS resolution

Test:

Shell
nslookup service-name
 
curl service-name
20. How Would You Handle a Sev-1 Production Incident?
Answer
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

Must-Know Scenario Questions for 6+ Years
Design highly available architecture for 10 million users.
Migrate application from EC2 to EKS.
Zero downtime deployment strategy.
Multi-region disaster recovery design.
Blue-Green vs Canary deployments.
Secure AWS environment for PCI compliance.
Reduce AWS bill by 30%.
Recover from region outage.
Handle EKS node failures.
Jenkins to GitHub Actions migration.
Terraform module standardization.
Kubernetes cluster upgrade strategy.
Secrets management across environments.
Database failover strategy.
Complete DR drill execution.

These scenario-based questions are typically asked in L2/L3 DevOps, Senior DevOps Engineer, Cloud Engineer, SRE, and DevOps Lead interviews for candidates with 5-8 years of experience.
