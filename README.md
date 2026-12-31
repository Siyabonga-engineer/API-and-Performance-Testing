# API-and-Performance-Testing
Application Programming Interface (API) Testing Using Tools Such as Postman and Performance Testing including Load Testing Using Tools Such as JMeter

## Tools Used
- Jira
- Postman
- Apache Jmeter

## API tests
- Create a booking
- Read it and check the details
- Update the price
- Delete it

## Bugs found
- Creating a booking without a first name returns 500 instead of 400
- Logging in with a wrong password returns 200 instead of 401

## Performance test
The load test runs against a small website on my own computer, because you should never load test a system without permission.

## How to run the API tests
1. Import `restful_booker_tests.json` into Postman
2. Run the requests from top to bottom




