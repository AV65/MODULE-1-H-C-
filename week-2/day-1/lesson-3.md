# Lesson 3 - Deployment: Bringing Your Website to Life on Render.com 🚀

## Learning Objectives

- Understand the concept of deployment in web development.
- Learn how to deploy a static website on Render.com.

## What is Deployment? 🤔

Deployment is the process of making a web application or website accessible to users on the internet. This involves transferring your code from your local development environment to a hosting server where it can be accessed by anyone with an internet connection.

Deployment is a crucial step in the web development process because it allows your website or application to be live and available to users. Proper deployment ensures that your site is reliable, scalable, and secure.

## Why Deployment Matters

- **Accessibility**: Deployment makes your website accessible to users worldwide.
- **Collaboration**: It allows team members and stakeholders to view and interact with the latest version of your site.
- **Feedback**: A deployed site can receive feedback from users, which is critical for continuous improvement.
- **Scaling**: Deployment to a robust hosting platform can handle increased traffic and demand as your site grows.

## How to Deploy a Static Website on Render.com

Render.com is a modern cloud platform that makes it easy to deploy web applications and static websites. Here are the steps to deploy a static website on Render.com:

### Step-by-Step Deployment Guide

### Step 1: Create a Render Account

1. Go to the [Render website](https://render.com/).
2. Sign up for a free account or log in if you already have one.

### Step 2: Connect Your GitHub/GitLab Repository

1. After logging in, go to the **Dashboard**.
2. Click on the **New** button and select **Static Site**.

<div style="text-align:center;">
    <img src="/assets/render_1.png" alt="Render" style="width:30%;">
</div>

3. Connect your GitHub or GitLab account to Render if you haven't already. This allows Render to access your repositories.

<div style="text-align:center;">
    <img src="/assets/render_2.png" alt="Render" style="width:30%;">
</div>

### Step 3: Select Your Repository

1. Choose the repository that contains your static website code.

<div style="text-align:center;">
    <img src="/assets/render_4.png" alt="Render" style="width:30%;">
</div>

2. Select the branch you want to deploy (typically `main` or `master`).

<div style="text-align:center;">
    <img src="/assets/render_5.png" alt="Render" style="width:30%;">
</div>

### Step 4: Configure Build Settings

1. **Name**: Enter a name for your site.
2. **Build Command**: If your site needs to be built (e.g., using a static site generator like Jekyll or Hugo), enter the appropriate build command. For simple HTML/CSS/JS sites, this can be left blank.
3. **Publish Directory**: Specify the directory where your built site files are located. For example, `_site` for Jekyll or `public` for Hugo. For simple HTML/CSS/JS sites, this is usually the root directory (`/`).

<div style="text-align:center;">
    <img src="/assets/render_7.png" alt="Render" style="width:30%;">
</div>

### Step 5: Deploy Your Site

1. Click the **Create Static Site** button.
2. Render will start the deployment process. You can view the progress in the logs.

<div style="text-align:center;">
    <img src="/assets/render_8.png" alt="Render" style="width:30%;">
</div>

3. Once the deployment is complete, your site will be live, and you will be provided with a URL where your site can be accessed.

<div style="text-align:center;">
    <img src="/assets/render_10.png" alt="Render" style="width:30%;">
</div>

### Step 6: Continuous Deployment

Render supports continuous deployment. This means that any changes you push to the connected branch on GitHub/GitLab will automatically trigger a new deployment, keeping your live site updated with the latest changes.

### Step 7: Custom Domain (Optional)

1. To add a custom domain, go to the **Settings** tab of your site in the Render dashboard.
2. Follow the instructions to add your custom domain and update your DNS settings.

## Summary

Deploying a website is a crucial step in making your web project available to users. Render.com offers an easy and efficient way to deploy static websites, with features like continuous deployment and custom domain support. By following the steps outlined above, you can get your static site live on the internet quickly and reliably.

## Learn More

- Explore the [Render Documentation](https://render.com/docs) for more advanced deployment options and configurations.

### You're on your way to mastering website deployment! 🌐 Keep deploying and iterating! 💻