# Objectives 3â€“5: Launch EC2, Security Group + connect, deploy a website

Detailed, executable steps for your project in **ap-south-1**, using AWS CLI profile **raj** (already authenticated on this machine). All Regional resources are created in ap-south-1 only.

Two ways to do each objective: **Console** (browser) and **CLI** (PowerShell). Console is better for your first run and screenshots; CLI is faster and reproducible. Every command below is ready to paste into PowerShell â€” or ask me and I'll run them for you.

---

## Objective 3 â€” Launch and configure an Amazon EC2 instance

### Console path

1. Sign in at the AWS Management Console for your project. Top-right selector: set Region to **Asia Pacific (Mumbai) ap-south-1**. All Regional resources must be created in this Region.
2. Search **EC2** â†’ open the EC2 dashboard â†’ **Launch instance**.
3. Fill the launch form:
   - **Name and tags:** `codomax-web-lab`. Add tags `project=codomax-internship`, `owner=raj` (tagging is how you later find and cost-track the instance).
   - **AMI:** **Amazon Linux 2023 AMI** (free-tier eligible, current kernel, uses `dnf`).
   - **Architecture:** 64-bit (x86).
   - **Instance type:** `t2.micro` or `t3.micro` (free tier, 1 vCPU / 1 GiB).
   - **Key pair (login):** *Create new key pair* â†’ name `codomax-lab-key` â†’ type **RSA** â†’ format **.pem** â†’ **Create**. The `.pem` downloads automatically; move it to `C:\Users\RAJ SAWANT\.ssh\` and keep it â€” it is the only way in.
   - **Network settings â†’ Edit:** VPC **default**, subnet **any** in ap-south-1, **Auto-assign public IP: Enable** (mandatory â€” without a public IP you cannot SSH or serve the site).
   - **Firewall (security groups):** *Create security group* named `codomax-web-sg`, description `HTTP for website, SSH from my IP only`. Allow SSH from **My IP** and HTTP from **Anywhere (0.0.0.0/0)** â€” exact rules in Objective 4.
   - **Configure storage:** 8 GiB, gp3, **check "Encrypted"** (best practice; costs nothing extra meaningful).
   - **Advanced details:** leave defaults. Optionally expand **Detailed CloudWatch monitoring** off (it costs ~$0.14/month per instance; basic monitoring is free and fine for this lab).
4. Review **Summary** (t2.micro, 8 GiB gp3, `codomax-web-sg`) â†’ **Launch instance** â†’ **View all instances**.
5. Wait until **Instance state = Running** and **Status check = 2/2 checks passed** (1â€“3 minutes). Note the **Public IPv4 address** â€” you'll use it for SSH and the browser.

### CLI path (PowerShell)

```powershell
$aws = @{ Region = 'ap-south-1'; Profile = 'raj' }

# 0. Confirm credentials work
aws sts get-caller-identity @aws

# 1. Key pair (skip if you created one in the console)
aws ec2 create-key-pair --key-name codomax-lab-key --query 'KeyMaterial' --output text @aws |
  Set-Content -NoNewline -Encoding ascii "$HOME\.ssh\codomax-lab-key.pem"

# Lock the key file down (Windows equivalent of chmod 400)
icacls "$HOME\.ssh\codomax-lab-key.pem" /inheritance:r /grant:r "RAJ SAWANT:R"

# 2. Latest Amazon Linux 2023 AMI id, resolved from the public SSM parameter
$ami = (aws ssm get-parameter `
  --name '/aws/service/ami-amazon-linux-latest/al2023-ami-kernel-default-x86_64' `
  --query 'Parameter.Value' --output text @aws)

# 3. Security group (details in Objective 4)
$vpcId = (aws ec2 describe-vpcs --filters 'Name=is-default,Values=true' `
  --query 'Vpcs[0].VpcId' --output text @aws)
$sgId = (aws ec2 create-security-group --group-name codomax-web-sg `
  --description 'HTTP public, SSH from my IP only' --vpc-id $vpcId `
  --query 'GroupId' --output text @aws)

$myIp = '223.191.89.240/32'   # your current public IP; re-check if your network changes
aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 22 --cidr $myIp @aws
aws ec2 authorize-security-group-ingress --group-id $sgId --protocol tcp --port 80 --cidr 0.0.0.0/0 @aws

# 4. Launch the instance (hardened defaults: IMDSv2 required, encrypted gp3 root volume)
aws ec2 run-instances `
  --image-id $ami `
  --instance-type t2.micro `
  --key-name codomax-lab-key `
  --security-group-ids $sgId `
  --associate-public-ip-address `
  --metadata-options 'HttpTokens=required,HttpPutResponseHopLimit=1' `
  --block-device-mappings '[{"DeviceName":"/dev/xvda","Ebs":{"VolumeType":"gp3","VolumeSize":8,"Encrypted":true}}]' `
  --tag-specifications 'ResourceType=instance,Tags=[{Key=Name,Value=codomax-web-lab},{Key=project,Value=codomax-internship}]' `
  --count 1 @aws

# 5. Wait until running, then capture the public IP
aws ec2 wait instance-running --instance-ids <InstanceId> @aws
aws ec2 describe-instances --filters 'Name=tag:Name,Values=codomax-web-lab' `
  --query 'Reservations[0].Instances[0].[InstanceId,PublicIpAddress,State.Name]' --output text @aws
```

If launch fails with *InsufficientCapacity*, retry or switch to `t3.micro`/another subnet. If the instance terminates immediately, get the reason with `aws ec2 get-console-output --instance-id <id> --query 'Output' --output text @aws` (usually too-small EBS or a bad AMI/architecture pairing).

---

## Objective 4 â€” Configure the Security Group and connect

### Security group rules (stateful instance firewall)

Console path: EC2 â†’ **Security Groups** â†’ select `codomax-web-sg` â†’ tab **Inbound rules** â†’ **Edit inbound rules**:

| Type  | Protocol | Port | Source            | Why |
|-------|----------|------|-------------------|-----|
| SSH   | TCP      | 22   | `223.191.89.240/32` (My IP) | Administration only; a 0.0.0.0/0 SSH rule is the single most common way cloud servers get compromised |
| HTTP  | TCP      | 80   | `0.0.0.0/0`       | The website is intentionally public |

Everything else stays closed â€” no ICMP, HTTPS, or database ports â€” and outbound stays the default allow-all. That is least privilege applied at the network layer. If your home IP changes (laptop moved networks), edit the SSH source again or SSH will start timing out.

### Connect with SSH (PowerShell)

```powershell
ssh -i "$HOME\.ssh\codomax-lab-key.pem" -o StrictHostKeyChecking=accept-new ec2-user@<PUBLIC-IP>
```

- Login user for Amazon Linux is `ec2-user`.
- If ssh complains the key file is "too open", rerun the `icacls` lockdown command from Objective 3.
- If it hangs then times out, in order: check the instance is running with a public IP, check the security group's SSH rule still matches your current public IP (`irm https://checkip.amazonaws.com`), and check the route table of the subnet has an internet gateway route.
- Permission denied after login: wrong key file or wrong user â€” must be `ec2-user`, not root or admin.

Console alternative for screenshots: select the instance â†’ **Connect** tab â†’ **EC2 Instance Connect / browser client**. This needs port 22 reachable from AWS's Instance Connect service range, so the key-pair SSH route above is the reliable one.

Once logged in you are a normal OS user: use `sudo` only for privileged commands. That is least privilege at the OS layer.

---

## Objective 5 â€” Install a web server and deploy the site

The site file already exists in this workspace at `website/index.html`.

### On the instance (via the SSH session)

```bash
# 1. Patch the OS first
sudo dnf update -y

# 2. Install Apache and start it now + at every boot
sudo dnf install -y httpd
sudo systemctl enable --now httpd

# 3. Verify the service locally (works regardless of the security group)
systemctl status httpd --no-pager
curl -sI http://localhost/ | head -1     # expect: HTTP/1.1 403 Forbidden â€” normal, no page yet
```

### Deploy the page â€” easiest: paste it in

```bash
sudo tee /var/www/html/index.html > /dev/null <<'EOF'
<!-- paste the full contents of website/index.html here -->
EOF
ls -l /var/www/html/index.html
```

### Deploy the page â€” cleaner: scp from your laptop

```powershell
scp -i "$HOME\.ssh\codomax-lab-key.pem" "c:\Users\RAJ SAWANT\Downloads\CODOMAX INTERNSHIP\Task2_AWS_IAM_EC2\website\index.html" ec2-user@<PUBLIC-IP>:/home/ec2-user/
```

then inside the SSH session:

```bash
sudo install -o root -g root -m 0644 /home/ec2-user/index.html /var/www/html/index.html
```

### Verify

```bash
# From inside the instance
curl -s http://localhost/ | head -3
```

From your laptop's browser: `http://<PUBLIC-IP>/` â€” you should see the "Hello from the Codomax Internship lab" page.

If the browser fails but `curl localhost` works on the instance: the security group HTTP rule is missing or was edited to a restricted source, or the instance has no public IP.

### Persistence check (recommended)

EC2 console â†’ instance â†’ **Instance state â†’ Reboot**, then reload `http://<PUBLIC-IP>/`. The page should return without any manual action because `systemctl enable` made Apache start at boot. Optionally also rerun `aws ec2 describe-instances ... @aws` and note that the public IP changed after a stop/start (reboot keeps it); if you ever stop/start, update any saved URLs.

---

## Evidence checklist for the report

1. Launch summary page (AMI, t2.micro, key pair, SG) â€” Objective 3.
2. Inbound rules table showing exactly SSH-from-my-IP and HTTP-anywhere â€” Objective 4.
3. PowerShell SSH login banner inside the instance â€” Objective 4.
4. `systemctl status httpd` output â€” Objective 5.
5. Browser showing the site at the instance public IP â€” Objective 5.

## Cleanup when finished

```powershell
aws ec2 terminate-instances --instance-ids <InstanceId> @aws
aws ec2 delete-security-group --group-id $sgId @aws     # only after the instance is gone
aws ec2 delete-key-pair --key-name codomax-lab-key @aws
```

Deleting the instance stops compute charges; the encrypted 8 GiB root volume and its snapshot-less state go away with it. Say the word and I'll ask whether to keep or remove each artifact once you've captured your screenshots.
