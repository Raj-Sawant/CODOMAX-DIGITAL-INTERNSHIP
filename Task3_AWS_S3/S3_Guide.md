# Task 3 — Amazon S3: buckets, objects, access control, static hosting

Project Region: **ap-south-1** · AWS CLI profile: **raj** · Bucket: **raj-portfolio-127531829866**
Live site: **http://raj-portfolio-127531829866.s3-website.ap-south-1.amazonaws.com/**

## Objective-by-objective notes

### 1. Buckets, objects, permissions, storage classes (theory)

- **Bucket** — the top-level container. Name is globally unique across all AWS customers; it lives in exactly one Region (this one: ap-south-1). Buckets hold an unlimited number of objects.
- **Object** — a file plus its metadata: key (full name including "folders", e.g. `images/me.png`), value (bytes), metadata (content type, cache control), and version id if versioning is on. Objects are stored redundantly across multiple facilities in the Region.
- **Permissions** — three layers control access:
  - *IAM policies* — what the caller (user/role) may do account-wide.
  - *Bucket policy* — a resource-based JSON policy attached to the bucket, evaluated together with IAM; it can allow or deny other accounts and anonymous principals.
  - *Block Public Access (BPA)* — an account- and bucket-level guard switch that overrides policies: with BPA on, even a "public read" policy serves nothing. New buckets ship with BPA enabled; we disabled it **only on this bucket** because static website hosting requires public reads.
  - ACLs are legacy; buckets now use "Bucket owner enforced" ownership, so policies are the access-control mechanism.
  - Evaluation: an explicit **Deny** always wins; otherwise an explicit Allow from IAM *or* bucket policy grants access; everything else is implicitly denied.
- **Storage classes** — S3 Standard (frequent access, this portfolio), Standard-IA / One Zone-IA (infrequent), Glacier Instant / Flexible / Deep Archive (archive), Intelligent-Tiering (auto-moves objects between tiers on access patterns). Transition between classes with lifecycle rules and per-object `--storage-class` on upload.

### 2. Create and configure the bucket (executed)

```powershell
$env:Path = "$env:Path;C:\Users\RAJ SAWANT\AppData\Local\Programs\Amazon\AWSCLIV2"

aws s3api create-bucket --bucket raj-portfolio-127531829866 `
  --create-bucket-configuration LocationConstraint=ap-south-1 `
  --region ap-south-1 --profile raj

aws s3api put-bucket-encryption --bucket raj-portfolio-127531829866 `
  --server-side-encryption-configuration '{"Rules":[{"ApplyServerSideEncryptionByDefault":{"SSEAlgorithm":"AES256"},"BucketKeyEnabled":true}]}' `
  --region ap-south-1 --profile raj        # SSE-S3 encryption at rest + bucket key

aws s3api put-bucket-website --bucket raj-portfolio-127531829866 `
  --website-configuration file://website-config.json `
  --region ap-south-1 --profile raj        # index.html + error.html documents
```

`website-config.json` (kept in this folder):
```json
{ "IndexDocument": { "Suffix": "index.html" }, "ErrorDocument": { "Key": "error.html" } }
```

### 3. Upload and manage files (executed)

```powershell
aws s3 cp portfolio\index.html s3://raj-portfolio-127531829866/index.html --content-type text/html --region ap-south-1 --profile raj
aws s3 cp portfolio\error.html s3://raj-portfolio-127531829866/error.html --content-type text/html --region ap-south-1 --profile raj

aws s3 ls s3://raj-portfolio-127531829866 --recursive --region ap-south-1 --profile raj   # list objects
aws s3 rm s3://raj-portfolio-127531829866/error.html --region ap-south-1 --profile raj     # delete one object
aws s3 sync portfolio s3://raj-portfolio-127531829866 --delete --region ap-south-1 --profile raj  # mirror a folder
```

Management notes: `sync` mirrors the local folder (use `--delete` carefully); `--storage-class STANDARD_IA` would upload straight into a cheaper class; versioning (`put-bucket-versioning`) would keep old copies per object.

### 4. Basic access control (executed)

Enable anonymous public read **for this hosting bucket only**, because website endpoints ignore IAM auth:

```powershell
# bucket-level Block Public Access off — required for static hosting
aws s3api put-public-access-block --bucket raj-portfolio-127531829866 `
  --public-access-block-configuration BlockPublicAcls=false,IgnorePublicAcls=false,BlockPublicPolicy=false,RestrictPublicBuckets=false `
  --region ap-south-1 --profile raj

# public-read policy (checked first: get-bucket-policy returned NoSuchBucketPolicy, so nothing was overwritten)
aws s3api put-bucket-policy --bucket raj-portfolio-127531829866 `
  --policy file://bucket-policy.json --region ap-south-1 --profile raj
```

`bucket-policy.json` grants only `s3:GetObject` on this bucket's objects — read-only public access; no writes, no listing of the whole bucket, nothing on other buckets:

```json
{ "Version": "2012-10-17",
  "Statement": [ { "Sid": "PublicReadGetObjectForWebsiteHosting",
      "Effect": "Allow", "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::raj-portfolio-127531829866/*" } ] }
```

Least-privilege takeaway: every other bucket should keep Block Public Access on; public-read policy + BPA-off is the deliberate exception made solely because the objective is public static hosting.

### 5. Static portfolio website deployment (executed, verified)

Website endpoint (different from the REST endpoint; HTTP only):

```
http://raj-portfolio-127531829866.s3-website.ap-south-1.amazonaws.com/
```

Verified externally: HTTP 200 with the portfolio page served. `error.html` answers missing keys with the styled 404 page. Any browser can open the URL above — that is Objective 5 complete.

Optional hardening later: front the bucket with CloudFront (TLS) using origin access control and re-enable Block Public Access so the bucket is private again; HTTPS via S3 website endpoints is not supported.

## Cleanup

```powershell
aws s3 rm s3://raj-portfolio-127531829866 --recursive --region ap-south-1 --profile raj
aws s3api delete-bucket-website --bucket raj-portfolio-127531829866 --region ap-south-1 --profile raj
aws s3api delete-bucket --bucket raj-portfolio-127531829866 --region ap-south-1 --profile raj
```

## Report evidence checklist

1. `create-bucket` output with BucketArn (Objective 2)
2. `get-bucket-encryption` / `get-bucket-website` outputs (Objective 2)
3. `s3 ls --recursive` showing both objects (Objective 3)
4. `get-bucket-policy` showing the GetObject-only public policy + BPA settings (Objective 4)
5. Browser screenshot of the portfolio URL returning HTTP 200 (Objective 5)
