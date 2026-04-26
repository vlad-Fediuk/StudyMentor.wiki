# Swagger Documentation

## What is Swagger?

Swagger (OpenAPI) is a tool that automatically generates interactive API documentation. It allows you to explore and test all available endpoints directly in the browser without any additional tools like Postman.

## How to Open Swagger

1. Run the project locally
2. Open your browser and navigate to: `https://localhost:{port}/swagger`
3. The Swagger UI page will load automatically

## How to Use Swagger

### Exploring Endpoints

- All available API endpoints are listed and grouped by controller
- Click on any endpoint to expand it and see details

### Testing an Endpoint

1. Click on the endpoint you want to test
2. Click **"Try it out"** button
3. Fill in the required parameters or request body
4. Click **"Execute"**
5. See the response below — status code, headers, and body

### Authorization (if required)

1. Click the **"Authorize"** button at the top right
2. Enter your token in the format: `Bearer {your_token}`
3. Click **"Authorize"** and close the dialog