# Postman API Testing Portfolio

A practical API testing portfolio demonstrating API testing, automation, documentation, and continuous integration using Postman and Newman.

**Author:** Abdullahi Ahmad Bose

## Project Overview

This project demonstrates practical API testing skills through authentication workflows, automated assertions, test data, mock servers, monitoring, and command-line execution.

## Skills Demonstrated

* HTTP methods and status codes
* Basic Auth, Bearer Token, and API Key authentication
* Environment and collection variables
* JavaScript pre-request and post-response scripts
* Automated assertions
* Chained requests and dynamic variables
* Collection Runner
* Data-driven testing
* Authentication and error-response testing
* API documentation
* Mock servers
* API monitoring
* Newman command-line testing
* Git and GitHub
* GitHub Actions automation

## Project Structure

* .github/workflows/newman.yml
* CI regression folder: `06 - CI Regression Suite` in the Postman collection
* test-data/login-data.json
* .gitignore
* Postman API Testing Portfolio.postman\_collection.json
* README.md

## Test Data

The test-data folder contains two public DummyJSON demo-account test cases for data-driven login testing.

## Automated Testing

The collection includes assertions for HTTP status codes, response properties, authentication, product information, and error messages.

## Running with Postman

1. Import the collection JSON file into Postman.
2. Configure the required variables.
3. Run individual requests or use Collection Runner.

## Running with Newman

Install Newman:

npm install -g newman

Run the deterministic CI regression folder:

```bash
newman run "Postman API Testing Portfolio.postman_collection.json" --folder "06 - CI Regression Suite"
```

The CI regression folder covers single-resource retrieval, filtered lists, create, replace, partial update, delete, and a missing-resource response. JSONPlaceholder simulates write operations; they do not persist server-side.

## Continuous Integration

GitHub Actions automatically executes the `06 - CI Regression Suite` folder on pushes and pull requests targeting `main`. The workflow publishes a JUnit report as an artifact and supports manual execution.

## Tools Used

* Postman
* Newman
* JavaScript
* Node.js
* Git
* GitHub
* GitHub Actions
* PowerShell

## Execution Evidence

The screenshots below document the API testing workflow across GitHub Actions, Postman monitoring, and local Newman execution.

<p align="center">
  <img src="evidence/github-actions-success.png" alt="GitHub Actions workflow completed successfully" width="85%" />
</p>

<p align="center">
  <img src="evidence/postman-monitor-overview.png" alt="Postman monitor overview" width="85%" />
</p>

<p align="center">
  <img src="evidence/newman-cli-success.png" alt="Newman command-line test execution" width="85%" />
</p>

## Project Purpose

To demonstrate the ability to design, document, automate, execute, and manage API tests using industry-relevant tools.

## Evidence Files

The evidence folder contains screenshots documenting successful execution:

* github-actions-success.png
* postman-monitor-overview.png
* newman-cli-success.png

