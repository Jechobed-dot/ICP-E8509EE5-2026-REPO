# Static Website with Amazon S3 and CloudFront CDN

## 1. Project Overview

This project involved deploying a static website using Amazon S3 and Amazon CloudFront.

The goal was to create a website that could be accessed globally with improved performance through a Content Delivery Network (CDN).

### Technologies Used

* Amazon S3
* Amazon CloudFront
* HTML
* CSS
* AWS Management Console

### Expected Outcome

A static website hosted on Amazon S3 and distributed globally through Amazon CloudFront.

---

## 2. Project Architecture

The final architecture is:

```text
User
  |
  v
CloudFront CDN
  |
  v
S3 Static Website
  |
  v
HTML / CSS / Website Assets
```

Amazon CloudFront caches website content at edge locations around the world. This allows users to receive cached content from a CloudFront edge location instead of repeatedly requesting the content directly from the origin.

---

## 3. Implementation Process

### Step 1: Created the Website Files

I created the basic website files locally:

```text
static-website/
├── index.html
└── style.css
```

The website was tested locally before being uploaded to AWS.

---

### Step 2: Created an S3 Bucket

I created an Amazon S3 bucket to store the website files.

The bucket was configured for static website hosting.

---

### Step 3: Uploaded Website Files

I uploaded the website files into the S3 bucket.

The main files included:

* `index.html`
* `style.css`

---

### Step 4: Enabled Static Website Hosting

I went to:

**S3 → Bucket → Properties → Static website hosting**

Static website hosting was enabled and `index.html` was configured as the index document.

---

### Step 5: Resolved the Initial 403 Error

When I first tested the S3 website, I received a **403 Forbidden** error.

The problem was related to access permissions.

I checked the S3 public access settings and bucket permissions and configured the bucket so that the website objects could be accessed.

After making the required permission changes, the S3 website loaded successfully.

---

### Step 6: Created a CloudFront Distribution

I created an Amazon CloudFront distribution to act as the CDN for the S3 website.

The S3 static website endpoint was configured as the CloudFront origin.

The origin was configured as a public custom origin because the S3 website endpoint was being used.

AWS supports using an S3 static website endpoint as a CloudFront custom origin.

---

### Step 7: Configured CloudFront

The CloudFront distribution was configured with:

* S3 website endpoint as the origin
* Public origin access
* Default behavior
* `GET` and `HEAD` requests
* HTTP to HTTPS redirection
* `index.html` as the default root object

---

### Step 8: Troubleshooting CloudFront

After creating the CloudFront distribution, I tested the CloudFront URL.

The website initially returned an **AccessDenied** error.

I investigated the CloudFront origin configuration and confirmed that the S3 website endpoint was being used.

The CloudFront behavior and default root object were then checked.

The default root object was configured as:

```text
index.html
```

After correcting the CloudFront configuration and allowing the distribution to finish deploying, I tested the CloudFront URL again.

The website loaded successfully.

---

## 4. Challenges Encountered

### Challenge 1: S3 403 Forbidden Error

**Problem:**

The S3 website initially returned a 403 Forbidden error.

**Cause:**

The website content was not accessible with the configured bucket permissions.

**Solution:**

I reviewed the S3 Block Public Access settings and bucket policy and configured the required permissions.

---

### Challenge 2: CloudFront AccessDenied Error

**Problem:**

After creating the CloudFront distribution, the CloudFront URL returned an `AccessDenied` error.

**Investigation:**

I checked the CloudFront origin configuration and verified that the S3 static website endpoint was being used.

**Solution:**

I reviewed the CloudFront behavior configuration and configured the default root object as:

```text
index.html
```

After the distribution finished deploying, the CloudFront URL successfully displayed the website.

---

### Challenge 3: Understanding S3 Origin Types

One of the confusing parts of the project was understanding the difference between an S3 bucket origin and an S3 static website endpoint.

For this implementation, I used the S3 static website endpoint as the CloudFront origin.

This is supported by CloudFront when the S3 bucket is configured as a website endpoint.

---

## 5. Final Result

The static website was successfully deployed using Amazon S3 and Amazon CloudFront.

The final setup allows users to access the website through the CloudFront distribution rather than directly using the S3 website endpoint.

The CloudFront URL successfully displayed the website.

---

## 6. What I Learned

Through this project, I learned:

* How to host a static website using Amazon S3.
* How S3 static website hosting works.
* How bucket permissions affect website accessibility.
* What a CDN is and why it is useful.
* How Amazon CloudFront distributes content through edge locations.
* How to configure an S3 website endpoint as a CloudFront origin.
* How to configure a default root object.
* How to troubleshoot HTTP 403 and `AccessDenied` errors.
* How to verify a CloudFront distribution after deployment.
* How to document AWS infrastructure and troubleshooting steps.

---

## 7. Project Status

| Component                 | Status      |
| ------------------------- | ----------- |
| Website files             | ✅ Complete  |
| S3 bucket                 | ✅ Complete  |
| S3 static website hosting | ✅ Complete  |
| S3 permissions            | ✅ Complete  |
| CloudFront distribution   | ✅ Complete  |
| CloudFront testing        | ✅ Complete  |

## 8. Conclusion

This project demonstrated how a static website can be hosted using Amazon S3 and delivered globally using Amazon CloudFront.

The project also provided practical experience troubleshooting AWS access and configuration issues, particularly S3 `403 Forbidden` and CloudFront `AccessDenied` errors.

