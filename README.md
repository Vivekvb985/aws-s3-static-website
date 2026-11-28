<picture><source media="(prefers-color-scheme: dark)" srcset="https://nextwork.ai/static/nextwork-logo-paper.svg" /><img src="https://nextwork.ai/static/nextwork-logo-leather.svg" alt="NextWork" width="300" /></picture>

# Host a Website on Amazon S3

**Project Link:** [View Project](https://nextwork.ai/projects/70e2d059-31ab-5f67-8c58-f5edbd451140)

**Author:** Vivek V B

---

## Introducing Today's Project!

### Project overview

In this project, I will demonstrate how to use S3 to host a static website. I am doing this project to learn about AWS and cloud services and how they can store objects in the cloud and host a website.

### Tools and concepts

Services I used were Amazon S3. Key concepts I learnt include bucket policies, uploading static website files, index.html, bucket endpoint URLs and ACLs and how they control access to my  bucket's objects.

### Time, challenges, and wins

This project took me approximately 2 hrs including quiz and secret mission time.The most challenging part was resloving the 403 forbidden error. It was most rewarding to see my webpage load live and be public to all.

### ❤️ Thanks for doing this project!

I chose to do this project today because it's day ONE of the AWS Beginners challenge. Something that would make learning with NextWork even better is with more secret missions...

## How I Set Up an S3 Bucket

### What I did in this step

In this step, I will open up Amazon S3 and then create a storage space inside to start storing website files.

### How long it took to create the bucket

Creating an S3 bucket took me less than 10 minutes.I needed to learn some new concepts like ACLs and block public access. So once that learning is done, it can be done even in shorter time in the future.

### Region selection

The Region I picked for my S3 bucket was Mumbai because it's the region that's closest to me. Because it lowers time to retrieve our things (Latency).

### Understanding bucket name uniqueness

S3 bucket names are globally unique! This means no two Amazon S3 bucket in the entire world can have the same name. They have to be completely unique.

![How I Set Up an S3 Bucket](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_ba6d42ad)

## Upload Website Files to S3

### What I did in this step

In this step, I will upload the website files into my Amazon S3 bucket. This is important because no files means no website, and my bucket is still empty right now, so I will upload the files needed to host the website.

### Files I uploaded

I uploaded two files to my S3 bucket - they were an index.html file (this determines the structure i.e what is going inside your website.) and folder of images and assets (that fill in the website with images and things look at.)

### How the files work together

Both files are necessary for this project as index.html acts like the blueprint for the website, and the image/asset folder holds the pictures and media that index.html links to so everything displays properly.

![Upload Website Files to S3](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_a265af88)

## Static Website Hosting on S3

### What I did in this step

In this step, I will make my website available to the world. This is called static hosting, and it's important because our website files stay as "just files' and not turn into a website if we don't do this step.

### Understanding website hosting

Website hosting means putting our website files on a web server, that store website files and deliver them to people across the internet.

### How I enabled website hosting

To enable website hosting with my S3 bucket, I went into the Properties tab of my bucket, enabled static website hosting, and for the Index document I entered index.html.

### Access Control Lists (ACLs)

An ACL (Access Control Line) is a way to configure permission setting inside a bucket. I enabled ACLs so that we can control access our website files later.

![Static Website Hosting on S3](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_c22c54c0)

## Bucket Endpoints

### Understanding bucket endpoint URLs

Once static website hosting is enabled, S3 produces a bucket endpoint URL, which is just like a regular URL. It lets people visit your S3 bucket's files as a website.

### What I saw when I tested the endpoint

When I first visited the bucket endpoint URL, I saw a 403 Forbidden (Access Denied) error. This happened because although static website hosting was enabled on my Amazon S3 bucket, the uploaded HTML and image files were still private. Objects are private by default to help keep account data secure.

![Bucket Endpoints](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_22ce4daf)

## Success!

### What I did in this step

In this step, I will go into the files that we've uploaded into our bcket. and make them public too because this will enable us to actually view the contents of our website.

### How I resolved the 403 error

To resolve this 403 Forbidden error, I updated the access setting of the files inside created bucket. Using ACLs, I made my bucket's files public.

### ✅ What were the key services and concepts you learnt in this project?

Services I used were Amazon S3. Key concepts I learnt include bucket policies, uploading static website files, index.html, bucket endpoint URLs and ACLs and how they control access to my  bucket's objects.

### ✅ How long did it take you to complete this project?

This project took me approximately 2 hrs including quiz and secret mission time.The most challenging part was resloving the 403 forbidden error. It was most rewarding to see my webpage load live and be public to all.

### ❤️ Thanks for doing this project!

I chose to do this project today because it's day ONE of the AWS Beginners challenge. Something that would make learning with NextWork even better is with more secret missions.

![Success!](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_5d4474f9)

## Bucket Policies

### What I did in this extension

In this project extension I'm about to use bucket policies to control access to our bucket's files. I'm doing this so that we can stop people from deleting our objects inside the file.

### Understanding bucket policies

An alternative to ACLs are bucket policies, which are JSON rules used to allow or deny specific actions on S3 resources. The benefit of using bucket policies is finer control over actions like preventing object deletion, while ACLs are useful for setting simple permissions on individual files.

![Bucket Policies](https://nextwork.ai/lighthearted_vermilion_calm_ackee/uploads/70e2d059-31ab-5f67-8c58-f5edbd451140_sm2sm2sm)

### What my bucket policy does

My bucket policy denies everyone from deleting my index.html file in the bucket. I tested this by trying to delete index.html and I saw permission denied error.

## Project Portfolio

View my completed project documentation, AWS implementation screenshots, and learning progress on NextWork:

[View Project on NextWork](https://nextwork.ai/lighthearted_vermilion_calm_ackee/docs/70e2d059-31ab-5f67-8c58-f5edbd451140)

## Project Status

- AWS S3 static website hosting completed.
- Project documentation and screenshots available.
- S3 bucket deleted after project completion to avoid ongoing charges.
