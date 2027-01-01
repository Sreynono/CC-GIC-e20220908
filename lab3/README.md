# Cloud Lab 3 Submission — AWS Storage Options

Copy this template to `cc-lab-YOUR_ID/lab3/README.md` in your own repository. Follow [the instructions](lab3-instruction.md). Put your screenshots in `lab3/images/` with the file names below.

- **Student name: Soeury Sreyno**
- **Student ID: e20220908**
- **Learner Lab user name: voclabs/user5623409=SOEURY_SREYNO**
- **Date completed: 26/12/2026**

---

## Part 2.1 — Amazon S3

### Bucket list

![S3 bucket list](images/01-s3-bucket-list.png)

### Uploaded files

![Objects in the bucket](images/02-s3-objects.png)

### Static website

![Static website in the browser](images/03-s3-website.png)

---

## Part 2.2 — Amazon EBS

### Volumes page

![Backup Volume in use](images/04-ebs-volumes.png)

### Attached volume (`lsblk`)

![lsblk output](images/05-ebs-lsblk.png)

Which device name did your volume get (`xvdf`, `nvme1n1`, ...)?

### File read on instance-2

![testfile.txt on instance-2](images/06-ebs-second-instance.png)

---

## Part 2.3 — Amazon EFS

### File system and mount targets

![clab-efs and its mount targets](images/07-efs-file-system.png)

### File created on instance-1

![Writing the file on instance-1](images/08-efs-write.png)

### File listed on instance-3

![Reading the file on instance-3](images/09-efs-read.png)

---

## Questions

1. After you turned on static website hosting, the endpoint first answered **403 Forbidden**. Why, and what changed after you added the bucket policy?

S3 objects are private by default, and enabling static website hosting does not grant public read access. Without a bucket policy allowing s3:GetObject (and appropriate public-access settings), anonymous HTTP requests are denied.
Adding the bucket policy granting public s3:GetObject access to the bucket/objects authorized public reads, so the endpoint returned 200 OK with your site content instead of 403 Forbidden.

2. `testfile.txt` was still there after you moved **Backup Volume** to `instance-2`. What would have happened to a file saved on `instance-1`'s **root** volume after terminating `instance-1`?

By default, an EC2 root EBS volume has DeleteOnTermination enabled, so terminating instance-1 deletes the root volume and any file saved only on it is lost. (If DeleteOnTermination were disabled, the volume and file would persist as an unattached EBS volume.)

3. Why did you run `mkfs` on `instance-1` but not on `instance-2`?

mkfs creates a filesystem (formats a block device). You formatted the new Backup Volume once on instance-1 so Linux could mount it. Once formatted, that filesystem lives on the EBS volume itself—so when you detached it and attached it to instance-2, it already had a filesystem and did not need to be formatted again

4. Why could `instance-1` and `instance-3` use the EFS file system at the same time, when an EBS volume had to be detached first? Why did they have to be in the subnets of the mount targets?

- Simultaneous access: Amazon EFS is a managed network file system (NFSv4) designed for concurrent multi-instance reads/writes, whereas standard single-attach EBS volumes can only be mounted by one EC2 instance at a time without breaking filesystem integrity.

- Subnet/AZ requirement: EFS mount targets are regional/AZ network interfaces with private IPs in specific subnets; instances mount EFS over NFS through a mount target in their VPC/AZ (and matching security group/NACL rules) for low-latency, reliable connectivity.

5. For each need, choose S3, EBS or EFS and give one reason: (a) a website's images, (b) the disk of a database server, (c) a folder shared by several web servers.

- (a) Website's images- S3: Built for durable, low-cost object storage and direct HTTP/CDN delivery of static files.
- (b) Disk of a database server - EBS: Provides low-latency, consistent block-level storage that a database engine can format and attach directly.
- (c) Folder shared by several web servers - EFS: Supports concurrent POSIX/NFS mounting across multiple EC2 instances at the same time.

## Problems and how I solved them (optional)

## AI note (optional)

One suggestion an AI tool gave you and how you checked it.

## Clean up

- [x] Instances `instance-1`, `instance-2`, `instance-3` terminated.
- [x] `clab-efs` and **Backup Volume** deleted.
- [x] Security groups `efs-sg` and `ec2instances-sg` deleted.
- [x] S3 bucket emptied and deleted.

