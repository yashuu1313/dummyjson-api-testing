\# DummyJSON E-commerce API Testing



Manual API testing of the DummyJSON practice API using Postman.



\## Test plan

\- Objective: check that the products, authentication (login) and cart APIs return the correct status codes, data and error messages.

\- Application under test: DummyJSON (https://dummyjson.com), a free practice API that works like an e-commerce backend.

\- Scope: product list, single product, search, category filter and pagination; login and current user; add and get cart; add, update and delete product.

\- Types of testing: functional, negative, authentication, response time, response data.

\- Tool: Postman (collection, environment variables, test scripts, Collection Runner).

\- Test data: user emilys (from DummyJSON docs), product ids 1 and 99999, search word phone.

\- Authentication: login returns an access token, saved in an environment variable and sent as a Bearer token.

\- Not covered: performance, load and security testing.



\## Test summary

\- Date of execution: 13-12-2026

\- Total test cases: 16

\- Total checks (assertions) in Postman: 47

\- Passed: 47

\- Failed: 0

\- Average response time: 438 ms

\- Defects found: 0



\## What I learned and noticed

\- Add, update and delete calls on DummyJSON are simulated. The server answers correctly but does not save the change, so a later GET still returns the old data.

\- The login also sets cookies. Postman sends them automatically, so a request without a token still returned 200 until I deleted the cookies. Before testing a no-token case, I clear the cookies.

\- Check text such as error messages exactly, including capital letters.



\## Files

\- API Test Cases.pdf: the 16 test cases with expected and actual results

\- Postman Requests.md: all 16 requests with method, URL, body and test scripts

\- collection-run.png: Collection Runner result (47 tests, 0 errors)



\## How to run

1\. Install Postman

2\. Create the requests from Postman Requests.md and put them in one collection

3\. Create an environment with the variables baseUrl and token

4\. Run the collection

5\. Delete cookies for dummyjson.com before running the no-token test

