# HTML Deployment on EC2 â€” Commands Used

Records the exact commands used to deploy the HTML website to the running EC2 instance for the Codomax internship (AWS IAM & EC2 objectives).

- **Instance public IP:** 35.154.221.47
- **AMI:** Ubuntu (login user `ubuntu`, package manager `apt`, web server package `apache2`)
- **Key pair file:** `C:\Users\RAJ SAWANT\Downloads\Intern.pem`
- **Region:** ap-south-1 (project Region)
- **Site file:** `website\index.html` in this workspace

Run all commands from PowerShell on the local machine unless marked "on the instance".

## 1. Connect to the EC2 instance

```powershell
ssh -i "C:\Users\RAJ SAWANT\Downloads\Intern.pem" ubuntu@35.154.221.47
```

First connection accepts the host key fingerprint (`StrictHostKeyChecking=accept-new` was used non-interactively). Other login users (`ec2-user`, `admin`, `root`) were tested and rejected with `Permission denied (publickey)` â€” `ubuntu` is the correct user for a Ubuntu AMI.

## 2. Copy the HTML file to the instance

```powershell
scp -i "C:\Users\RAJ SAWANT\Downloads\Intern.pem" `
  "c:\Users\RAJ SAWANT\Downloads\CODOMAX INTERNSHIP\Task2_AWS_IAM_EC2\website\index.html" `
  ubuntu@35.154.221.47:/home/ubuntu/index.html
```

## 3. Install the web server and deploy the page

Run over SSH from PowerShell (single remote command), or interactively inside the SSH session from step 1:

```powershell
ssh -i "C:\Users\RAJ SAWANT\Downloads\Intern.pem" ubuntu@35.154.221.47 `
  "sudo apt-get update -qq && `
   sudo DEBIAN_FRONTEND=noninteractive apt-get install -y -qq apache2 && `
   sudo systemctl enable --now apache2 && `
   sudo install -o root -g root -m 0644 /home/ubuntu/index.html /var/www/html/index.html"
```

What each part does:

| Command | Purpose |
|---|---|
| `sudo apt-get update -qq` | Refreshes package indexes (Ubuntu) |
| `sudo apt-get install -y apache2` | Installs the Apache web server |
| `sudo systemctl enable --now apache2` | Starts Apache now and at every boot |
| `sudo install -o root -g root -m 0644 ... /var/www/html/index.html` | Places the page in Apache's document root with safe ownership/permissions |

## 4. Verify the deployment

On the instance (inside the SSH session):

```bash
systemctl is-active apache2          # expected: active
systemctl status apache2 --no-pager   # screenshot evidence for the report
curl -sI http://localhost/ | head -1  # expected: HTTP/1.1 200 OK
```

From the local machine (checks public reachability through the security group's port 80 rule):

```powershell
Invoke-WebRequest -Uri 'http://35.154.221.47/' -UseBasicParsing
```

This returned **HTTP 200** with the deployed page's HTML â€” Objective 5 complete.

## 5. Optional: update the page later

After editing `website\index.html` locally:

```powershell
scp -i "C:\Users\RAJ SAWANT\Downloads\Intern.pem" `
  "c:\Users\RAJ SAWANT\Downloads\CODOMAX INTERNSHIP\Task2_AWS_IAM_EC2\website\index.html" `
  ubuntu@35.154.221.47:/home/ubuntu/index.html

ssh -i "C:\Users\RAJ SAWANT\Downloads\Intern.pem" ubuntu@35.154.221.47 `
  "sudo install -o root -g root -m 0644 /home/ubuntu/index.html /var/www/html/index.html"
```

No Apache restart is needed for static HTML; refresh the browser.

## 6. Cleanup (after screenshots are captured)

```powershell
$aws = @{ Region = 'ap-south-1'; Profile = 'raj' }

aws ec2 terminate-instances --instance-ids <InstanceId> @aws
# then, after the instance is fully terminated:
aws ec2 delete-security-group --group-id <GroupId> @aws
aws ec2 delete-key-pair --key-name <KeyName> @aws
```
