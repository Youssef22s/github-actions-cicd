# GitHub Actions CI/CD Pipeline

A practical CI/CD project demonstrating automated testing, dependency security scanning, and workflow execution using **GitHub Actions**.

## Overview

This project implements a CI workflow for a Python application, automating code validation and security checks whenever changes are pushed.

## Pipeline Workflow

The pipeline is triggered by:

- Push events to `main` and `feature/**` branches.
- Manual execution using `workflow_dispatch`.

### Pipeline Jobs

| Job | Description |
|---|---|
| Testing | Runs automated tests using Pytest. |
| Security Scanning | Scans project dependencies for known vulnerabilities using pip-audit. |

## Technologies Used

- **GitHub Actions:** CI/CD workflow automation.
- **Python:** Application development.
- **Pytest:** Automated testing.
- **pip-audit:** Dependency vulnerability scanning.
- **Git & GitHub:** Version control and repository management.

## Project Structure

```text
github-actions-cicd/
├── .github/
│   └── workflows/
│       └── ci.yml
├── tests/
│   └── test_app.py
├── app.py
├── requirements.txt
└── README.md
```

## Running Locally

Clone the repository:

```bash
git clone https://github.com/Youssef22s/github-actions-cicd.git
cd github-actions-cicd
```

Install dependencies:

```bash
pip install -r requirements.txt
```

Run automated tests:

```bash
pytest
```

Run dependency security scanning:

```bash
pip-audit
```

## Key Learnings

- Creating and configuring GitHub Actions workflows.
- Automating CI pipelines using workflow triggers.
- Running automated tests with Pytest.
- Integrating dependency security scanning.
- Understanding CI job execution and failure handling.

## Author

**Youssef Mohamed Anwar**
