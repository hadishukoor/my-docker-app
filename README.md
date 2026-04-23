# Practical #1: GitHub Actions Workflow with Docker

This project demonstrates a simple CI/CD pipeline using Docker and GitHub Actions with a Flask application.

---

## Objective

To create a Flask application, containerize it using Docker, and automate the Docker image build process using GitHub Actions.

---

## Project Structure

```text
my-docker-app/
│
├── app.py
├── requirements.txt
├── Dockerfile
│
└── .github/
    └── workflows/
        └── ci-cd.yml
```

---

## Step 1: Create Project Folder

Open PowerShell and run:

```powershell\mkdir my-docker-app
cd my-docker-app
```

---

## Step 2: Create Required Files

Create the following files:

* `app.py`
* `requirements.txt`
* `Dockerfile`
* `.github/workflows/ci-cd.yml`

Commands:

```powershell
notepad app.py
notepad requirements.txt
notepad Dockerfile
mkdir .github
cd .github
mkdir workflows
cd workflows
notepad ci-cd.yml
```

---

## Step 3: Add `app.py`

```python
from flask import Flask
app = Flask(__name__)

@app.route('/')
def home():
    return "Hello from Docker CI/CD!"

if __name__ == "__main__":
    app.run(host='0.0.0.0', port=5000)
```

---

## Step 4: Add `requirements.txt`

```txt
Flask
```

---

## Step 5: Add `Dockerfile`

```dockerfile
FROM python:3.9-slim
WORKDIR /app
COPY . .
RUN pip install -r requirements.txt
CMD ["python", "app.py"]
```

### Important Note

Make sure the file name is exactly:

```text
Dockerfile
```

NOT:

```text
Dockerfile.txt
```

Otherwise Docker build will fail.

---

## Step 6: Add GitHub Actions Workflow

File path:

```text
.github/workflows/ci-cd.yml
```

Content:

```yaml
name: CI-CD Pipeline

on:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout Code
        uses: actions/checkout@v4

      - name: Build Docker Image
        run: docker build -t my-docker-app .

      - name: List Docker Images
        run: docker images
```

---

## Step 7: Run Application Locally (Important for Viva)

### Build Docker Image

```powershell
docker build -t my-docker-app .
```

### Run Docker Container

```powershell
docker run -p 5000:5000 my-docker-app
```

### Open in Browser

```text
http://localhost:5000
```

### Expected Output

```text
Hello from Docker CI/CD!
```

---

## Step 8: Push Project to GitHub

### Initialize Git

```powershell
git init
git add .
git commit -m "Initial Docker CI/CD project"
```

### Rename Branch to Main

```powershell
git branch -M main
```

### Connect GitHub Repository

```powershell
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/my-docker-app.git
```

### Push Code

```powershell
git push -u origin main
```

---

## Common Errors and Fixes

---

### Error 1: `src refspec main does not match any`

### Reason

Git created the default branch as `master`, but you tried pushing to `main`.

### Fix

```powershell
git branch -M main
```

---

### Error 2: `Repository not found`

### Reason

The GitHub repository was not created yet or the remote URL was wrong.

### Fix

1. Go to GitHub
2. Create a new repository named `my-docker-app`
3. Do NOT add README
4. Re-add remote URL

```powershell
git remote remove origin
git remote add origin https://github.com/YOUR_USERNAME/my-docker-app.git
```

---

## Viva Questions

### What is CI/CD?

CI/CD stands for Continuous Integration and Continuous Deployment.
It automates building, testing, and deployment of applications.

---

### Why Docker is used?

Docker provides containerization, which helps run the application consistently across different environments.

---

### Why GitHub Actions is used?

GitHub Actions automates CI/CD workflows directly from the GitHub repository.

---

### What happens after `git push`?

GitHub Actions automatically triggers the workflow, checks out the code, builds the Docker image, and lists Docker images.

---

## Final Result

Successfully completed:

* Flask application creation
* Docker containerization
* Local Docker execution
* GitHub repository setup
* GitHub Actions CI/CD workflow automation

---

## Author

Mohammad Hadi Shukoor
