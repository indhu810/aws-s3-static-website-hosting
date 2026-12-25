# Amazon S3 Static Website Hosting — Password Generator

**By Indhu K** · Aspiring Java Developer  
LinkedIn: https://www.linkedin.com/in/indhu-k-278530346 · GitHub: https://github.com/indhu810

A hands-on AWS project where I hosted a **Password Generator** static website publicly on **Amazon S3** and verified it live.

## 🌐 Live Website

**https://indhu-4-pro.s3.ap-south-1.amazonaws.com/index.html**

> The public object URL above was verified working. A static-website-hosting endpoint is a planned next step.

## 📌 Project Overview

| Item | Detail |
|---|---|
| AWS Service | Amazon S3 |
| Bucket name | `indhu-4-pro` |
| Region | Asia Pacific (Mumbai) `ap-south-1` |
| Website | Password Generator |
| Files uploaded | `index.html` (1.7 KB), `style.css` (1.4 KB), `script.js` (2.1 KB) |
| Object Ownership | ACLs disabled — Bucket owner enforced |
| Encryption | SSE-S3 (Amazon S3 managed keys) |
| Storage class | Standard |
| Access | Public read via bucket policy (`s3:GetObject` only) |
| Date | 25 December 2026 |

## 🏗️ Architecture / Flow

```text
User opens public URL
        ↓
Amazon S3 bucket: indhu-4-pro (ap-south-1)
        ↓
Bucket policy allows s3:GetObject (read only)
        ↓
index.html + style.css + script.js load in browser
        ↓
Password Generator runs client-side
(generate password + copy to clipboard)
```

## 🛠️ Steps I Followed

1. Created a general-purpose S3 bucket named `indhu-4-pro` in `ap-south-1`.
2. Kept **Object Ownership = ACLs disabled (Bucket owner enforced)** so access is controlled by policies.
3. Unchecked **Block all public access** and acknowledged that objects may become public (needed for a public website).
4. Kept bucket versioning disabled, SSE-S3 encryption enabled, and Standard storage class.
5. Uploaded `index.html`, `style.css`, and `script.js` to the bucket root.
6. Added a public-read bucket policy (below) and saved it.
7. Opened the public object URL and tested password generation and copy-to-clipboard — both worked.

## 🔐 Bucket Policy

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Sid": "PublicReadGetObject",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject",
      "Resource": "arn:aws:s3:::indhu-4-pro/*"
    }
  ]
}
```

- `Principal: "*"` — anyone on the internet.
- `s3:GetObject` — view/download objects **only** (no upload, no delete).
- `arn:aws:s3:::indhu-4-pro/*` — all objects inside this bucket.

## 📄 Documentation

The full visual documentation with screenshots, procedure, interview Q&A and production use cases is in this repository:

- `indhu-k-aws-s3-static-website-infographic-v2.pdf` (21 pages, indigo/coral/gold edition)

Owner ID, ETag and sample generated passwords are masked in the PDF for safe sharing.

## 🎤 Interview Q&A (Summary)

- **What is Amazon S3?** Object storage for files/objects in buckets; highly durable and scalable.
- **Bucket vs object?** A bucket is the container; objects are files stored with a key (name).
- **Why bucket policy instead of ACLs?** ACLs are disabled (Bucket owner enforced); policies centrally control access.
- **What does `s3:GetObject` allow?** Reading/downloading objects only — not upload or delete.
- **Why uncheck Block Public Access?** Public website objects need public access; the bucket policy then grants read permission.
- **S3 website endpoint vs object URL?** The website endpoint serves index/error documents; an object URL opens one object directly.

## 🚀 Real-Time Production Use Cases

- Portfolio, landing pages and documentation sites.
- Hosting static frontends (HTML/CSS/JS, React/Angular builds) behind CloudFront CDN.
- Storing images, backups, logs and data-lake files (in private buckets).
- Distributing downloads and media at low cost.

## ⚠️ Safety Notes

- Never upload private files to a public bucket — anyone can read them.
- Keep private data in private buckets with least-privilege policies.
- Enable versioning/encryption where needed.
- Delete practice resources after learning to avoid charges.

## 🔭 Next Steps

- Enable the static website hosting endpoint.
- Add CloudFront + HTTPS and a custom domain.
- Automate deployment from GitHub (CI/CD).

---

**Indhu K** · [LinkedIn](https://www.linkedin.com/in/indhu-k-278530346) · [GitHub](https://github.com/indhu810) · AWS Builder Center: [@indhucloud10](https://builder.aws.com/community/@indhucloud10/)

## 📬 Connect With Me

- LinkedIn: https://www.linkedin.com/in/indhu-k-278530346
- GitHub: https://github.com/indhu810
- Portfolio: https://indhu810.github.io/
- AWS Builder Center: https://builder.aws.com/community/@indhucloud10/
