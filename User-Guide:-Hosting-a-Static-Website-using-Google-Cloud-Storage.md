# User Guide: Hosting a Static Website using Google Cloud Storage

## Concept
### Summary
Google Cloud Platform (GCP) storage provides a free way to host static websites (HTML, CSS, JavaScript) through the use of storage buckets.  

### Detailed Overview
This guide will walk you through how to host a static website with a custom domain (using Google Domains) on Google Cloud storage.

## Task 1: Creating a Storage Bucket 
### Summary
The storage bucket is where you will store all static files for your website. This task explains how to create a storage bucket. 

### Prerequisites 
To complete this task, you will need an active GCP account and a custom domain name registered to you.

### Steps
1. Navigate to console.cloud.google.com to login to your account. 
1. On the left side navigation bar scroll down to the Storage section and click on “Storage.”
1. In the Storage Browser page, click “Create Bucket.”
1. Name the bucket your domain name or subdomain.
1. Click “Continue.”
![](https://lh3.googleusercontent.com/f9KblFCdFv3irtnmJKVgkhmHeJjR46RQIQIkIa-0Zmu45kEcErvLQX0gQNk_DgwQuEm6NI49HdaPJKmk-Um1UPaHL9ZF4V651ZoX2xcP6JOw8DkpFJLt4pCRoKKx4kMlA27dqZbQ)
1. Select Multi-Regional storage class.
1. Click “Continue.”
1. Choose a default storage class. 
1. Click “Continue.”
1. Choose the level of access control. 
1. Click “Continue.”
1. Click “Create.”

Once your bucket is created, it should be listed on the Storage Browser page. 

## Task 2: Configuring a storage bucket
### Summary
In order for your site’s pages and files to be accessed via the internet, you will need to change the storage bucket’s default permissions and settings. This tasks explains how to configure a storage bucket to make it accessible from the internet. 

### Prerequisites 
To complete this task you will need to already have created a GCP storage bucket that has the same name as your custom domain. 

### Steps
1. Navigate to your GCP storage browser.
1. Select the bucket that you want to edit. 
1. On the “Bucket details” page, select Permissions. 
1. Click “Add members.” 
1. Type “allUsers” in the text bar. 
1. Select permission as “Storage Object Viewer.”
1. Click on “Add” to save.

## Task 3: Uploading files to a storage bucket
### Summary
This task explains how to upload HTML, CSS, JavaScript, and image and document files to a GCP storage bucket. 

### Prerequisites 
To complete this task you will need to already have created a GCP storage bucket that has the same name as your custom domain. 

### Steps
1. Navigate to your GCP storage browser. 
1. Select the bucket that you want to add files to.
1. On the “Bucket details” page select upload new file. 
1. Select the file you want to upload from your local machine. 

The file should now be listed in the “Bucket details” page.

## Task 4: Pointing a custom domain to Google Cloud Storage
### Summary
Static sites in Google Cloud have a default URL. This task explains how to point a custom domain to a GCP storage bucket. 

### Prerequisites
To complete this task you will need a verified custom domain, a GCP storage bucket with the same name as the custom domain. For explanatory purposes, we will use Google Domains as the domain registrar. 

### Steps
1. Go to domains.google.com.
1. On the left-side navigation menu select “DNS.”
1. Scroll to the bottom of the page to “Custom resource records.”
1. Create a CNAME record that directs to c.storage.googleapis.com. 
![](https://lh3.googleusercontent.com/5dpDQ-noaPMbkP_dVUgbGBqIB0ERicQc2LyevTEJidwm34O4nW6yhQbw7QkADrgqk4hYSP5nJWHzfXIHTyJKVAJXuCrVkqbhtMw2TiFt5o1WHH8iMQ2yS4VtnnjN2cVZpGatREpm)
1. Access the URL to confirm that the change has been made. 

You should be able to navigate to your site via your custom domain. 


## Task 5: How to enable SSL on a GCP static site with a custom domain with Cloudflare
### Summary 
Google Cloud does not enable SSL on a custom domain. If you want your site to be accessible over HTTPS you can route traffic through Cloudflare. This tasks explains how to route a static GCP site through Cloudflare. 

### Prerequisites
To complete this task, you will need a working site hosted on GCP and a Cloudflare account. 

### Steps
1. Login to your Cloudflare account. 
1. Click “Add site.”
1. Type your custom domain name into the search bar. 
1. Click “begin scan.”
1. Click “continue setup” once the scan is complete. 
1. Verify your DNS records then click “Continue.” 
1. Go to your domain registrar's dashboard and change the nameservers to the one’s listed on your Cloudflare dashboard.

After approximately 24 hours, the nameserver should be updated.  



 
## Reference 
The following are guides on how to set-up accounts for the tools used in this documentation: 
 
* [Getting started with Google Domains](https://support.google.com/domains/answer/3453651?hl=en)
* [Getting started - Google Cloud Platform](https://cloud.google.com/getting-started/)
* [Getting started with Cloudflare](https://support.cloudflare.com/hc/en-us/articles/360027989951-Getting-Started-with-Cloudflare)
 
 
 
