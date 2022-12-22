# Deployment model

## Infrastructure diagram
![Infrastructure diagram](https://user-images.githubusercontent.com/44254379/209220069-b701eec0-b554-469a-a538-a565e27f6b29.png)

## Firebase hosting
Firebase Hosting allows fast and secures hosting for our web application, static and dynamic content, and microservices. It is production-grade web content hosting for developers. We can easily and quickly deploy web apps and serve both static and dynamic content to a global content delivery network with only a single command. We can pair Firebase Hosting with Cloud Function or Cloud Run for building and hosting microservices on Firebase.

Firebase Hosting provides files with the help of fast CDN.

## Key capabilities

| Capability | Description |
| -- | -- |
| Capable of serving content over a secure connection | The modern web is secure. The content is always delivered securely because zero-configuration SSL is built into Firebase Hosting. |
| It hosts static and dynamic content and microservices | It supports all kinds of content for hosting, from our CSS and HTML files to our Express.js microservices or APIs. |
| Quickly deliver content | Each file which we upload is cached on SSDs at CDN edges around the world. No matter where our users are, the content is delivered very fast. |
| Deploying new versions with one command | Using the Firebase CLI, we can get our app up and running in seconds. Command-line tools make it easy to add deployment targets to our build process. |
| Rollback with only one click | Although quick deployments are good, being able to undo mistakes is even better. Firebase Hosting provides full release management and versioning with one-click rollbacks. |

## How does it work?
Firebase Hosting is designed for the modern web developer. Apps and websites are more powerful than ever with the growth of front-end JavaScript frameworks such as Angular and static generator tools like Jekyll. Whether we are deploying a complex progressive web app (PWA) or a simple app landing page, hosting provides us with the infrastructure, tooling, and features to deploy and manage websites and apps.

Using the Firebase CLI, we can deploy files from the local directory on our computer to our hosting server. Beyond serving static content, we can use cloud runs or cloud functions to serve dynamic content to our content and host Microsoft on our sites. All content is delivered over an SSL connection from the closest edge server on the global CDN. Hosting in Firebase has lightweight hosting configuration options for us to build sophisticated PWAs. We can easily set up custom headers or rewrite URLs for client-side routing.

For serving our content, Firebase offers several domain and subdomain options:

* By default, all Firebase projects have free subdomains on the firebaseapp.com and web.app domains. Both serve the same deployed content and configuration.
* We can create multiple sites if we have related apps and sites which serve different content but still share the same Firebase project resources (for example, if we have an admin panel, blog, and public app).
* We can connect our domain name to a Firebase-hosted site.
Firebase automatically provisions SSL certificates for all our domains so that all our content is served securely.

## Why Firebase Hosting?
At present, most web hosting charges us, and the available free hosting services are slow. We also have to pay extra money to get an SSL certificate to convert our website to a secure one with HTTPS.

Firebase Hosting is free, and it would not cost us anymore. Firebase Hosting, by default, provides an SSL certificate and offers impressive speed across several geographical locations without any requirement for a separate CDN on top.

There are the following requirements for using Firebase Hosting:

**1. Google Account**

In the present era, everyone has a Google/Gmail account. The Gmail account is enough to use it. If we don't have one, then create one.

**2. Firebase-CLI**

For installing Firebase-CLI, it is required that we have Node.js on our machine. So, first, we will install Node.js on our machine, and once we have installed NodeJs, we will install the Firebase CLI using npm(Node Package Manager) by running the following command


