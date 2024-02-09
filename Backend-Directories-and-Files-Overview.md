TakeFlight application files and directories:

## 1.    Server Configuration and Entry Point:
server/server.js: The main entry point for the server-side application.
server/package.json: Defines server-side dependencies and scripts.

## 2.    API and Middleware:
server/apiKeyValidator.js: Middleware for API key validation.
server/authMiddleware.js: Middleware for handling authentication.
server/flightService.js: Contains logic for the flight service.

## 3.    Environment Variables:
server/.env: Base environment configuration (should be kept private).
server/.env.development: Environment variables for development.
server/.env.example: An example or template of the environment configuration.

## 4.    Serverless Framework Configuration:
server/serverless.yml: Defines resources and functions for serverless deployment.
server/.serverless: Contains serverless deployment artifacts.
server/.serverless-offline: Temporary files for serverless offline testing.

## 5.    Lambda Functions:
server/lambda_functions/*.js: Individual lambda function files like connect.js, disconnect.js, message.js, and send_welcome_email.js.
server/lambda_functions/package.json: Defines dependencies for lambda functions.

## 6.    CI/CD and Workflows:
.github/workflows/ci.yml: GitHub Actions workflow for continuous integration.
.github/workflows/cd.yml: GitHub Actions workflow for continuous deployment.
.github/workflows/codeql.yml: GitHub Actions for code quality and security scans.

## 7.    Containerization and Orchestration:
Dockerfile: Defines how to containerize the application.
k8s-config.yaml: Kubernetes configuration for container orchestration.
nginx.conf: Configuration for NGINX if used as a web server or reverse proxy.

## 8.    Infrastructure as Code:
main.tf: Terraform configuration files for provisioning infrastructure.
.terraform: Directory containing Terraform configuration and plugins.

## 9.    Testing:## 
tests: Includes all the test cases for components, pages, store, and utilities.

## 10. Utility and Helper Functions:
server/utils/*.js: Utility functions like api.js, formatUtils.js, and websocket.js that support various server functionalities.
11. Security and Compliance:
.env files are not included in the source code sharing due to sensitive content. Instead, we use .env.example as a reference for necessary variables.

## 12. Documentation:
README.md: Documentation for the repository, providing setup instructions and other necessary information for developers.
13. Version Control Configurations:
.gitignore: Specifies intentionally untracked files to ignore.
.gitattributes: Defines attributes per path in the repository.



