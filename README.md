# DevOps CI Pipeline Demo

## Project Overview

This project demonstrates a basic Continuous Integration (CI) pipeline using GitHub Actions.

The pipeline automatically runs when code is pushed to the `main` branch or when a Pull Request is created for the `main` branch.

## Technologies Used

* Node.js
* npm
* Jest
* Git
* GitHub
* GitHub Actions

## Project Structure

```text
devops-ci-demo/
│
├── .github/
│   └── workflows/
│       └── ci.yml
│
├── app.js
├── app.test.js
├── .gitignore
├── package.json
├── package-lock.json
└── README.md
```

## Application

The application contains a simple `add()` function that adds two numbers.

Jest is used to test the function and verify that it works correctly.

## CI Pipeline

The GitHub Actions workflow is located at:

```text
.github/workflows/ci.yml
```

The pipeline performs these steps:

1. Checks out the repository code.
2. Sets up Node.js.
3. Installs project dependencies using `npm ci`.
4. Runs the automated tests using `npm test`.

## Pipeline Trigger

The CI pipeline runs when:

* Code is pushed to the `main` branch.
* A Pull Request is created or updated for the `main` branch.

## CI Workflow

```text
Developer
    ↓
Write Code
    ↓
Git Commit
    ↓
Git Push
    ↓
GitHub
    ↓
GitHub Actions
    ↓
Checkout Repository
    ↓
Setup Node.js
    ↓
Install Dependencies
    ↓
Run Tests
    ↓
Success / Failure
```

## Purpose

The purpose of this project is to understand the basics of Continuous Integration and GitHub Actions.

The pipeline automatically verifies that the application tests pass whenever new code is pushed.

## Result

The CI pipeline successfully installs the dependencies and runs the automated tests. A green check mark in GitHub Actions indicates that the pipeline completed successfully.
