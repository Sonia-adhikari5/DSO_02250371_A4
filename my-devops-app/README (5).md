# Assignment IV – Deploy Your First Web App using GitHub & Render

**Module:** DSO101 – Continuous Integration and Continuous Deployment  
**Programme:** Bachelor of Engineering in Software Engineering (SWE)  
**Submission Date:** 13th May 2026  
**Student ID:** 02250371  

---

## Table of Contents

1. [Overview](#overview)
2. [Tools Used](#tools-used)
3. [Project Structure](#project-structure)
4. [Step-by-Step Implementation](#step-by-step-implementation)
   - [Step 1 – Install Git](#step-1--install-git)
   - [Step 2 – Create GitHub Account & Repository](#step-2--create-github-account--repository)
   - [Step 3 – Create the Web Application](#step-3--create-the-web-application)
   - [Step 4 – Push Code to GitHub](#step-4--push-code-to-github)
   - [Step 5 – Set Up GitHub Actions (CI/CD)](#step-5--set-up-github-actions-cicd)
   - [Step 6 – Deploy on Render](#step-6--deploy-on-render)
   - [Step 7 – Verify Deployment](#step-7--verify-deployment)
5. [CI/CD Pipeline Explanation](#cicd-pipeline-explanation)
6. [Marking Criteria Met](#marking-criteria-met)
7. [Live URL](#live-url)
8. [Common Errors & Fixes](#common-errors--fixes)

---

## Overview

This assignment demonstrates the basics of CI/CD by building and deploying a simple static HTML web application using:

- **GitHub** for version control and source code hosting
- **GitHub Actions** for automated CI/CD pipeline
- **Render** for cloud hosting and deployment

Every time code is pushed to the `main` branch, GitHub Actions automatically triggers, and Render re-deploys the updated application.

---

## Tools Used

| Tool | Purpose |
|---|---|
| Git | Version control |
| GitHub | Code hosting & CI/CD automation |
| GitHub Actions | Automated workflow on push |
| Render | Cloud deployment platform |
| HTML & CSS | Web application |

---

## Project Structure

```
my-devops-app/
│
├── index.html              # Main web page
├── style.css               # Styling
├── README.md               # This file
│
└── .github/
    └── workflows/
        └── deploy.yml      # GitHub Actions CI/CD workflow
```

---

## Step-by-Step Implementation

### Step 1 – Create the Web Application

Created a simple static website with two files:

**`index.html`**
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>My DevOps App</title>
  <link rel="stylesheet" href="style.css" />
</head>
<body>
  <div class="container">
    <h1>Hello DevOps! 🚀</h1>
    <p>This app was deployed using GitHub Actions and Render.</p>
  </div>
</body>
</html>
```

**`style.css`**
```css
body {
  margin: 0;
  font-family: Arial, sans-serif;
  background-color: #f0f4f8;
  display: flex;
  justify-content: center;
  align-items: center;
  height: 100vh;
}

.container {
  text-align: center;
  background: white;
  padding: 40px;
  border-radius: 12px;
  box-shadow: 0 4px 12px rgba(0,0,0,0.1);
}

h1 { color: #2d6a4f; }
p  { color: #555; }
```


### Step 2 – Push Code to GitHub

Opened a terminal inside the project folder and ran the following commands:

```bash
git init
git add .
git commit -m "--"
git push 



### Step 5 – Set Up GitHub Actions (CI/CD)

Created the workflow file at `.github/workflows/deploy.yml`:

```yaml
name: Deploy to Render

on:
  push:
    branches: [ "main" ]

jobs:
  deploy:
    runs-on: ubuntu-latest

    steps:
    - name: Checkout code
      uses: actions/checkout@v3

    - name: Dummy step
      run: echo "Code pushed successfully!"
```



### Step 6 – Deploy on Render

1. Went to [https://render.com](https://render.com)
2. Signed in with GitHub
3. Clicked **New +** → **Static Site**
4. Connected the `my-devops-app` GitHub repository
5. Configured settings:
   - **Branch:** `main`
   - **Build Command:** _(left blank)_
   - **Publish Directory:** `.`
6. Clicked **Create Static Site**
7. Waited for deployment to complete


### Step 7 – Verify Deployment

Opened the live URL provided by Render to confirm the web app is running correctly.



## CI/CD Pipeline Explanation

The CI/CD pipeline works as follows:

1. Developer pushes code to the `main` branch on GitHub
2. GitHub Actions is automatically triggered by the `push` event
3. The workflow checks out the code and runs the defined steps
4. Render detects the new commit (connected via GitHub integration) and re-deploys the latest version of the site automatically

This means every code change goes live without any manual deployment steps.

---


---

## Live URL

🌐 **https://dso-02250371-a4.onrender.com**

📁 **GitHub Repository:** https://github.com/Sonia-adhikari5/DSO_02250371_A4.git

---

## Common Errors & Fixes

| Problem | Solution |
|---|---|
| `Not Found` on Render | Set Publish Directory to `.` (a single dot) in Render settings |
| App not showing after deploy | Trigger a Manual Deploy from Render dashboard |
| Git push rejected | Run `git pull origin main --rebase` then push again |
| GitHub Actions not showing | Confirm `.github/workflows/deploy.yml` was pushed to the repo |
| Build failed on Render | Make sure the file is named exactly `index.html` in the root folder |
