# AWS WordPress Ansible Deployment

Role-based Ansible project to provision an Ubuntu 24.04 EC2 instance and deploy WordPress with Nginx, MySQL, PHP-FPM, optional Let's Encrypt TLS, S3 backups and CloudWatch log collection.

## Architecture

- AWS EC2 (Ubuntu 24.04 LTS), encrypted gp3 root volume, security group, optional Elastic IP
- Nginx + PHP 8.3-FPM
- MySQL with a dedicated WordPress database user
- WordPress installed using WP-CLI
- Optional Certbot TLS, S3 backups and CloudWatch Agent

## Prerequisites

1. An AWS account and an IAM identity with permissions for EC2, VPC security groups, SSM parameter reads and Elastic IPs.
2. A VPC and public subnet with a route to an Internet Gateway.
3. An EC2 key pair already created in the selected region.
4. Ansible, AWS CLI and Python AWS SDK installed on the control machine.
5. DNS A record for the domain pointing to the Elastic IP before enabling TLS.
6. For S3 backups, an instance profile/role attached to EC2 with least-privilege S3 permissions. Do not put AWS access keys on the instance.

## Install on Ubuntu control machine

```bash
sudo apt update
sudo apt install -y python3-venv python3-pip
python3 -m venv .venv
source .venv/bin/activate
pip install ansible boto3 botocore
ansible-galaxy collection install -r requirements.yml
aws configure
```

The AWS identity should be allowed to manage the required EC2 resources. Prefer AWS IAM Identity Center or short-lived credentials where possible.

## Configure

Edit `group_vars/all.yml`:
- `aws_region`, `aws_vpc_id`, `aws_subnet_id`, `aws_key_name`
- `aws_ssh_allowed_cidr` with your actual public IP in `/32` format
- `wordpress_domain` and admin email
- `aws_allocate_elastic_ip: true` for a stable public IP

Create the encrypted secrets file:

```bash
cp group_vars/vault.example.yml group_vars/vault.yml
# Edit vault.yml and set unique long random secrets.
ansible-vault encrypt group_vars/vault.yml
```

Do not commit `vault.yml`, decrypted secrets, AWS credentials or private SSH keys.

## Deploy

```bash
ansible-playbook playbooks/site.yml --ask-vault-pass
```

The AWS role adds the new instance to Ansible's in-memory inventory, so the second play configures it immediately. The key file is expected at `~/.ssh/<aws_key_name>.pem`; change the path in `roles/aws/tasks/main.yml` if yours is elsewhere.

## DNS and TLS

After deployment, point the domain's A record to the Elastic IP. Confirm DNS has propagated and ports 80/443 are reachable. Then set:

```yaml
enable_ssl: true
letsencrypt_email: you@example.com
```

Run the playbook again. Certbot will request a certificate and configure the Nginx HTTPS redirect. Test renewal with:

```bash
sudo certbot renew --dry-run
```

## Optional S3 backups

Set `enable_s3_backups: true`, configure the bucket and prefix, and attach an EC2 instance profile with least-privilege permissions to write to that bucket. Enable S3 bucket versioning and default encryption. The backup job dumps the database and archives WordPress files, then uploads them to S3.

The backup role assumes `/root/.my.cnf` exists from the MySQL role. Test recovery regularly; a backup is not proven until a restore has been tested.

## Optional CloudWatch logs

Set `enable_cloudwatch_agent: true` and attach an EC2 instance role with CloudWatch Agent permissions (for example, CloudWatchAgentServerPolicy, scoped further where practical). The role collects Nginx access and error logs.

## Verify

```bash
ansible-playbook playbooks/verify.yml --ask-vault-pass
```

## Security and production notes

- Restrict SSH to a trusted IP or use AWS Systems Manager Session Manager and remove inbound SSH.
- Never expose MySQL port 3306 to the internet.
- Use a dedicated EC2 instance role for S3 and CloudWatch; do not store AWS keys on the host.
- Keep secrets in Ansible Vault or a secrets manager. Rotate the sample values before use.
- The sample configuration is a single-instance baseline, not a highly available architecture. For production-critical workloads, consider a managed database (RDS), private subnets, ALB, WAF, CloudFront, automated AMI/EBS backups, monitoring alarms and tested disaster recovery.
- Review OS and WordPress updates in a staging environment before production rollout.
- Validate the playbook against your AWS account and selected region before running it. AWS resource creation incurs charges.

## Cleanup

This project intentionally does not destroy resources automatically. Review the EC2 instance, Elastic IP, security group and EBS volume in AWS before manually deleting them. Releasing an unused Elastic IP avoids ongoing charges.

## GitHub Actions CI/CD

The repository includes `.github/workflows/deploy.yml`.

- Pull requests and pushes to `main` run dependency installation and Ansible syntax checks.
- Production deployment runs only when manually started from **Actions → Ansible CI and AWS WordPress deployment → Run workflow**.
- The deployment job uses a GitHub `production` environment. Configure required reviewers in GitHub environment protection rules.
- AWS authentication uses GitHub OIDC; no long-lived AWS access keys are stored in GitHub.

### GitHub repository setup

Create these **Actions secrets** (preferably at the `production` environment level):

| Secret | Value |
|---|---|
| `AWS_ROLE_TO_ASSUME` | ARN of the AWS IAM role trusted by this GitHub repository's OIDC identity |
| `WORDPRESS_SSH_PRIVATE_KEY` | Full PEM private key for the EC2 key pair |
| `ANSIBLE_VAULT_PASSWORD` | Password used to encrypt `group_vars/vault.yml` |

Create this **Actions variable**:

| Variable | Value |
|---|---|
| `AWS_REGION` | Same AWS region configured in `group_vars/all.yml` |

Create a GitHub environment named `production` under **Settings → Environments** and configure required reviewers and deployment branch restrictions.

### Prepare the encrypted vault file

```bash
cp group_vars/vault.example.yml group_vars/vault.yml
# Edit vault.yml and use unique random passwords.
ansible-vault encrypt group_vars/vault.yml
```

Commit the encrypted `group_vars/vault.yml` to the private repository. Store its encryption password only as the `ANSIBLE_VAULT_PASSWORD` GitHub secret. Never commit an unencrypted vault file, plaintext passwords, SSH private keys or AWS access keys.

### Configure AWS GitHub OIDC

In AWS IAM, create an identity provider for GitHub Actions if one does not already exist:

- Provider URL: `https://token.actions.githubusercontent.com`
- Audience: `sts.amazonaws.com`

Create an IAM role with a trust policy restricted to your exact GitHub owner/repository and the `production` environment. Example trust-policy condition (replace placeholders):

```json
{
  "StringEquals": {
    "token.actions.githubusercontent.com:aud": "sts.amazonaws.com",
    "token.actions.githubusercontent.com:sub": "repo:YOUR_GITHUB_OWNER/YOUR_REPOSITORY:environment:production"
  }
}
```

Attach a least-privilege permissions policy for the required EC2, security-group, Elastic IP and SSM Parameter Store operations. Review the exact API actions required by your installed `amazon.aws` collection and chosen AWS resources. Do not use AdministratorAccess as a permanent solution.

### Deployment procedure

1. Push the project to GitHub.
2. Add the three secrets and the `AWS_REGION` variable.
3. Configure the AWS OIDC role and GitHub `production` environment approval.
4. Confirm `group_vars/all.yml` contains the intended AWS region, VPC, subnet, key pair and SSH CIDR.
5. Manually run the workflow from the Actions tab.
6. Approve the `production` environment deployment when GitHub requests approval.
7. Review the Ansible deployment and verification logs.

The workflow deliberately does not deploy automatically on every push. Production deployment is manually triggered and can be protected by environment approval.
