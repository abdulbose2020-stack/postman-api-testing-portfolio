# Postman API Testing Portfolio

A practical API testing portfolio demonstrating API testing, automation, documentation, and continuous integration using Postman and Newman.

## Project Overview

This project demonstrates practical API testing skills through authentication workflows, automated assertions, test data, mock servers, monitoring, and command-line execution.

## Skills Demonstrated

- HTTP methods and status codes
- Basic Auth, Bearer Token, and API Key authentication
- Environment and collection variables
- JavaScript pre-request and post-response scripts
- Automated assertions
- Chained requests and dynamic variables
- Collection Runner
- Data-driven testing
- Authentication and error-response testing
- API documentation
- Mock servers
- API monitoring
- Newman command-line testing
- Git and GitHub
- GitHub Actions automation

## Project Structure

- .github/workflows/newman.yml
- test-data/login-data.json
- .gitignore
- Postman API Testing Portfolio.postman_collection.json
- README.md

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

Run the health-check folder:

newman run "Postman API Testing Portfolio.postman_collection.json" --folder "05 - API Monitoring Practice"

## Continuous Integration

GitHub Actions automatically executes Newman health-check tests on pushes and pull requests targeting main. Manual execution is also supported.

## Tools Used

- Postman
- Newman
- JavaScript
- Node.js
- Git
- GitHub
- GitHub Actions
- PowerShell

## Execution Evidence

The GitHub Actions workflow provides evidence of automated Newman test execution.

## Project Purpose

To demonstrate the ability to design, document, automate, execute, and manage API tests using industry-relevant tools.

## Evidence Files

The evidence folder contains screenshots documenting successful execution:

- github-actions-success.png
- postman-monitor-overview.png
- newman-cli-success.png

## Evidence Files

The evidence folder contains screenshots documenting successful execution:

- github-actions-success.png
- postman-monitor-overview.png
- newman-cli-success.png
