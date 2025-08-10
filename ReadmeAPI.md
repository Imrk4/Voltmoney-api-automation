
Voltmoney API Automation Assessment
Framework Overview

This project uses Postman to automate API tests for the Voltmoney service. It covers:

•	Authentication: Retrieving and storing an API key.
•	Account Management (CRUD): Creating, reading, updating, and deleting accounts.
•	Transaction Processing: Testing valid and invalid money transfers between accounts.
•	Data Validation & Cleanup: Verifying transaction history and cleaning up test data.


Tests are organized into folders in the Postman collection. Each request includes pre-request scripts to generate dynamic data and test scripts to validate responses.
Setup & Run Instructions
1.	Install Postman
Download and install Postman from https://www.postman.com/downloads/.

2.	Import Collection
o	Open Postman
o	Click Import → Upload Files → select Voltmoney-API-Automation-Assessment.postman_collection.json

3.	Configure Environment
o	Create a new environment in Postman
o	Add a variable named baseUrl with value:
https://template.postman-echo.com


4.	Run Authentication Test
o	In the "1. Authentication Tests" folder, run "Get API Key"
o	Confirm you receive a 200 response and an apiKey variable is set

5.	Run Collection Runner
o	Open Runner (top-left lightning icon)
o	Select the imported collection and your environment
o	Click Run
o	Review results—tests should pass within acceptable response times

