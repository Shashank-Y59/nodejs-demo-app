# nodejs-demo-app

TASK 1: Automate Code Deployment Using CI/CD Pipeline

A containerized Node.js Express web application featuring an automated **GitHub Actions CI/CD pipeline** that runs unit tests, security scans, builds a Docker image, and pushes verified images to **Docker Hub** on every push to `main`.

---

## Project Structure

```text
nodejs-demo-app/
├── .github/
│   └── workflows/
│       └── main.yml        # GitHub Actions CI/CD workflow
├── .dockerignore           # Excludes unnecessary files from Docker build context
├── .gitignore              # Prevents node_modules, logs, and .env secrets from being committed
├── Dockerfile              # Multi-stage/Alpine container definition for Node.js
├── index.js                # Express HTTP server entry point
├── package.json            # Project metadata, dependencies, and npm scripts
├── package-lock.json       # Locked dependency tree for deterministic CI installs
├── README.md               # Project overview and setup instructions
└── test.js                 # Automated smoke/unit tests executed in CI
