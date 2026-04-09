# Deployment Guide: GitHub & Vercel

This guide will help you push your AI Internship website to GitHub and then deploy it to Vercel.

## Part 1: Push to GitHub

Since the repository `https://github.com/MohdAdnan075/AI-Internship` already exists and contains a `README.md`, follow these steps in your terminal (located in the project folder):

1. **Initialize Git** (if not already done):
   ```bash
   git init
   ```

2. **Add the Remote Repository**:
   ```bash
   git remote add origin https://github.com/MohdAdnan075/AI-Internship.git
   ```

3. **Pull existing content** (to merge the README):
   ```bash
   git pull origin main --rebase
   ```

4. **Add and Commit your files**:
   ```bash
   git add .
   git commit -m "Add professional AI Internship website files"
   ```

5. **Push to GitHub**:
   ```bash
   git push origin main
   ```

---

## Part 2: Publish to Vercel Manually

Now that your code is on GitHub, follow these steps to deploy it:

1. **Log in to Vercel**:
   Go to [vercel.com](https://vercel.com/) and log in using your **GitHub account**.

2. **Start a New Project**:
   Click the **"Add New..."** button and select **"Project"**.

3. **Import Repository**:
   - You will see a list of your GitHub repositories.
   - Find `AI-Internship` and click **"Import"**.

4. **Configure Project**:
   - **Project Name**: You can leave it as `ai-internship`.
   - **Framework Preset**: Vercel should automatically detect **"Other"** or **"Plain HTML/CSS"**.
   - **Root Directory**: Leave it as `./`.
   - **Build and Output Settings**: Since this is a static site, you don't need to change anything here.

5. **Deploy**:
   Click the **"Deploy"** button.

6. **Wait and View**:
   Vercel will build the project in a few seconds. Once finished, you'll see a preview of your site and a production URL (e.g., `ai-internship.vercel.app`).

> [!TIP]
> Every time you push new changes to your GitHub repository, Vercel will automatically redeploy your site!

---

## Alternative: Fast Push Script
I have created a script called `push_to_github.bat` in your project folder. You can just **double-click it** to run all the commands at once (make sure you are logged into Git on your machine).
