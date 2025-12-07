### This project simulates real-world API testing as a QA automation engineer, demonstrating complete CRUD validation, dynamic variable handling, and CI-ready test execution.

# Restful Booker API Test Suite (Postman + Newman)
## Overview

This project contains an automated API test suite for the Restful Booker application.
It demonstrates a full QA workflow using Postman for test development and Newman for command-line execution and HTML reporting.
The suite includes positive, negative, and authentication test scenarios covering CRUD operations for bookings.

## Tech Stack

- Postman
- Newman (CLI)
- Node.js
- JavaScript (Postman test scripts)
- JSON

## Features Tested
### Authentication

- POST /auth
- Validates login and extracts authentication token

### Booking CRUD

- POST /booking – Create a new booking
- GET /booking/{id} – Retrieve booking by ID
- PUT /booking/{id} – Update booking details
- DELETE /booking/{id} – Delete booking

### Negative Test

- Validate that a deleted booking returns 404 Not Found

## Assertions Covered

- Status code validation (200, 201, 204, 404)
- JSON response parsing
- Token validation
- Field validation (firstname, lastname, totalprice, etc.)
- Dynamic environment variables
- Post-delete verification

## Project Structure

project-folder/
│
├── Restful Booker – API Tests.postman_collection.json
├── restful-booker-dev.postman_environment.json
├── newman-report.html
└── README.md

## Setup Instructions

- Install Newman

npm install -g newman newman-reporter-html

- Run the test collection

newman run "Restful Booker – API Tests.postman_collection.json" ^
  -e "restful-booker-dev.postman_environment.json" ^
  --reporters cli,html ^
  --reporter-html-export newman-report.html

## Test Assertions

All assertions should pass, including:

- Successful login and token extraction
- Booking creation and retrieval
- Field update validation
- Successful booking deletion
- Deleted booking returns 404

A formatted HTML Newman report will be generated as newman-report.html.

## Deliverables

- Postman Collection (.postman_collection.json)
- Postman Environment (.postman_environment.json)
- Newman HTML Report (newman-report.html)
- README documentation (README.md)

These files provide complete reproducibility of the test suite.

## References

- Restful Booker API Docs: https://restful-booker.herokuapp.com/apidoc/index.html
- Newman Documentation: https://learning.postman.com/docs/collection-runs/using-newman-cli/
- Postman Documentation: https://learning.postman.com/

## Author

Chriso Christudhas
QA Engineer | API Testing | Test Automation
GitHub: https://github.com/doki2212

## License
This project is open-source and free to use.
