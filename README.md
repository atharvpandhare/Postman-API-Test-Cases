# Postman-API-TestREST API TESTING – JSONPLACEHOLDER

PROJECT OVERVIEW

This project documents REST API testing performed on the JSONPlaceholder
demo API using Postman. The test suite contains 25 test cases covering
GET, POST, and PUT requests, along with response validation and
additional API behaviour checks.

API UNDER TEST

Name: JSONPlaceholder Base 
URL: https://jsonplaceholder.typicode.com/
Tool: Postman Project Type: Independent API Testing Practice Project
Total Test Cases: 25 Execution Status in Workbook: 25 Pass, 0 Fail
Executed QA Name: Atharv Pandhare

PROJECT OBJECTIVES

-   Test REST API endpoints using Postman.
-   Validate HTTP response status codes and response data.
-   Verify JSON response structures and fields.
-   Test query parameters and resource retrieval.
-   Exercise create and update request methods.
-   Document expected results, actual results, and execution status.

TOOLS AND TECHNOLOGIES

-   Postman – sending API requests and inspecting responses
-   JSON – request and response data format
-   REST API – API architecture and HTTP methods
-   JSONPlaceholder – demo API used for testing

TEST SCOPE

The 25 test cases cover the following areas:

1.  GET Requests
    -   Retrieve the collection of posts.
    -   Retrieve a single post using an ID.
    -   Request a non-existent post.
    -   Retrieve comments for a post.
    -   Filter posts using query parameters.
    -   Retrieve the users collection.
    -   Limit the number of returned posts.
    -   Verify the response Content-Type.
2.  POST Requests
    -   Create a post using a valid JSON request body.
    -   Verify the Content-Type header.
    -   Observe behaviour when the title is missing.
    -   Observe behaviour when an empty JSON object is submitted.
3.  PUT Requests
    -   Update an existing post.
    -   Observe behaviour when updating a non-existent post.
    -   Verify updated fields in the response.
4.  Response and Validation Checks
    -   Verify that the response body is valid JSON.
    -   Verify resource IDs and returned query results.
    -   Observe response time and response headers.
    -   Request an unsupported endpoint.
    -   Check a query that returns no matching records.
    -   Observe malformed JSON request handling.
    -   Observe behaviour with an unsupported HTTP method.
    -   Compare collection and single-resource response structures.

TESTING ACTIVITIES

-   Creating and sending GET, POST, and PUT requests in Postman
-   Setting request URLs, query parameters, headers, and JSON bodies
-   Inspecting HTTP status codes
-   Validating JSON response fields and structures
-   Comparing actual responses with expected results
-   Recording test execution results and status
-   Maintaining API test documentation

EXECUTION SUMMARY

According to the completed Excel test case workbook:

-   Total test cases: 25
-   Passed: 25
-   Failed: 0

The workbook records Atharv Pandhare as the executing QA. Actual Result
entries and execution statuses are documented in the test case workbook.

IMPORTANT NOTES ABOUT JSONPLACEHOLDER

JSONPlaceholder is a fake online REST API intended for testing and
prototyping. POST and PUT requests simulate creation and updates;
changes are not permanently stored by the service.

For negative and behaviour-observation test cases, the workbook records
the observed response. Do not assume that the demo API enforces the same
validation rules as a production API. Exact status codes and response
details should be taken from the recorded Postman execution.

HOW TO REVIEW OR RE-RUN THE TEST CASES

1.  Open Postman.
2.  Use the JSONPlaceholder base URL:
    https://jsonplaceholder.typicode.com/
3.  Open the Excel test case workbook.
4.  Review the precondition and execution steps for a test case.
5.  Configure the HTTP method, URL, headers, query parameters, and
    request body as specified.
6.  Click Send in Postman.
7.  Inspect the response status, headers, response time, and JSON body.
8.  Compare the observed response with the Expected Result.
9.  Record the actual response in Actual Result.
10. Mark the test case Pass or Fail based on the observed outcome.


AUTHOR

Atharv Pandhare Aspiring Manual Tester | QA Engineer

FEEDBACK

This project is part of my learning and QA portfolio. Suggestions for
improving API test coverage and test documentation are welcome.
