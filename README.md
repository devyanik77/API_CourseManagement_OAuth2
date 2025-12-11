
# API Course Management OAuth2 Collection 

This repository contains a complete Postman API testing suite for learning, validating, and automating OAuth 2.0 flows and protected API endpoints.
The project is based on the Course Management API.


**Project Structure**

                  API_CourseManagement_OAuth2/
                  │
                  ├── collections/
                  │   └── API_CourseManagement_OAuth2.postman_collection.json       # Main Postman Collection
                  │
                  ├── environment/
                  │   └── QA.postman_environment.json               # Environment Variables (optional)
                  │
                  ├── newman-report/
                  │   └── (Reports generated when running with Newman)
                  │
                  └── README.md                                     # Project Documentation (this file)


**Purpose of This Project**

              This repository is designed to help learners & automation testers practice:
              
              OAuth 2.0 Client Credentials Flow
              
              Token generation and validation
              
              Using access tokens to access protected APIs
              
              Writing automated tests for API responses
              
              Validating course details and protected resources
              
              Using Newman (CLI) for CI/CD execution

**Clone the repository**

      git clone https://github.com/devyanik77/API_CourseManagement_OAuth2.git
      cd API_CourseManagement_OAuth2

**Import the Postman Collection**

      Open Postman →
      File → Import → Upload:
      
      /collections/RS_OAuth2.0.postman_collection.json
      
      /environment/QA.postman_environment.json (optional)

**Execute OAuth Token Request**
AuthorizationServer

          Run this request to generate the OAuth access token.
          
          Token is saved in Postman as a collection variable:
          {{rs_access_token}}

GetCourseDetails
          If token is valid → API returns course data
          (Status may still show 401, this API is intentionally built for learning)


**Postman Tests Included**

The collection contains tests such as:

          Validate response structure
          
          Validate course titles
          
          Validate pricing of Selenium / Cypress / API / Mobile courses
          
          Validate instructor
          
          Validate total number of courses
          
          Negative token tests (invalid/expired scenarios)






📦 Organizing Postman collections professionally
