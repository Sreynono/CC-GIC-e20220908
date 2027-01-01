# Cloud Lab 3 Challenge Submission — Secure S3 Bucket

Copy this template to `cc-lab-YOUR_ID/lab3-challenge/README.md` in your own repository. Follow [the challenge](lab3-challenge.md). Put your screenshots in `lab3-challenge/images/` and your policy in `lab3-challenge/bucket-policy.json`.

- **Student name:Soeury Sreyno**
- **Student ID: e20220908**
- **Learner Lab user name:voclabs/user5623409=SOEURY_SREYNO**
- **Bucket name: clab-datastore-20220908**
- **Date completed: 26/12/2026**

---

## 1. Bucket

![Bucket list](images/01-bucket.png)

## 2. Object ownership

![Object Ownership](images/02-object-ownership.png)

## 3. Public access policy

![Bucket policy](images/03a-bucket-policy.png)

![Public object loaded in the browser](images/03b-public-object.png)

![Private object denied](images/03c-private-object.png)

My policy is in [bucket-policy.json](bucket-policy.json). Explain which line limits public access to the `public/` folder:

## 4. Versioning

![Versioning enabled](images/04-versioning.png)

## 5. Lifecycle rule

![Lifecycle rule](images/05-lifecycle.png)

---

## Questions

1. You turned off parts of **Block Public Access** for this bucket. Why was that needed, and why is it still safe for the objects outside `public/`?

- Why was that needed: By default, S3's Block Public Access settings block bucket policies that grant public access (Principal: "*"). Turning off Block all public access was required so S3 would accept the bucket policy exposing public/*.
- Why objects outside public/ stay safe: The bucket policy explicitly scopes Resource to arn:aws:s3:::clab-datastore-20220908/public/* (and S3 denies by default unless explicitly allowed), so root files like private.txt and any other prefixes remain private.

1. What is a **noncurrent version**? Give an example from your own test.

- **noncurrent version** means iIn a versioning-enabled S3 bucket, a noncurrent version is an earlier version of an object that is no longer the active/latest version because the object was overwritten or deleted.
- Example from my test: When I upload an updated index.html to public/index.html (or delete/overwrite private.txt with versioning enabled), the previous index.html / private.txt becomes a noncurrent version while the newly uploaded file becomes the current version.

2. Why move noncurrent versions to S3 Standard-IA instead of deleting them?

- Cost vs. recovery trade-off: Older versions are rarely read, so transitioning them to S3 Standard-IA after 30 days lowers storage costs compared to S3 Standard while still preserving rollback/audit history for accidental overwrites or deletions

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] All object versions deleted and the bucket deleted.
