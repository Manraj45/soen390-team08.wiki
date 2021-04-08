**1. Current Testing**

The first phase of our testing plan consists of implementing unit tests as features are developed. These tests can be found in the second section of this report listing the completed tests. The purpose of these unit tests is to implement white box testing and ensuring that core functions execute and returned the planned data or appropriate errors. These have been implemented using Jest for both the frontend and backend of the project. We have also including testing with Enzyme in conjunction with Jest in order to be able to use assertions in our unit tests

Another type of testing that is currently in progress is user interface testing using Jest. This has been implemented through snapshot testing. This type of testing involves taking a snapshot of the current UI page once the page has been deemed finalized. When the test is run, a new snapshot is taken of the page and compared to the uploaded standard. The test fails if there are any unexpected changes to the UI.

We have also integrated as of Sprint 1 Travis CI into GitHub to ensure continuous integration and testing.

**2. Future Testing**

Further unit and user interface testing will be implemented in the next sprints as the team grows more familiar with the tools at our disposal and writes more robust features. The end to end testing has yet to be implemented as the team is currently preoccupied with learning about the currently used testing frameworks, and it has not been deemed critical for the few features we have implemented thus far.

Regression testing is also not discussed for this sprint, as all the tests that have been written for this sprint, and therefore, there are no previous tests to look at and ensure that they all still pass.

**3. Accepted User Stories and Tests**

The following user stories passed their user acceptance tests and have been closed:

<table style="width:100%">
  <tr>
    <th>Feature Number</th>
    <th>Test Procedure</th>
    <th>Reviewers</th>
    <th>Date</th>
  </tr>
  <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/2">2</a></td>
    <td><ul>User can view the inventory</ul>
        <ul>User can track the quantity available of the inventory</ul>
        <ul>User can view the location of the inventory</ul></td>
    <td><ul>Simon Lim</ul><ul>Manraj Rai</ul><ul> Lauren Lim</ul><ul>Daniela Venuta</ul></td>
    <td> February 24th, 2020 (Sprint 2)</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/9">9</a></td>
    <td>
        <ul>The system monitors user activity</ul>
        <ul>The system logs out the current user after a certain amount of time</ul>
        <ul>The system saves the activity that the user was working on before being logged out.</ul></td>
    <td><ul>Simon Lim</ul><ul>Manraj Rai</ul><ul> Samuel Huang</ul></td>
    <td>February 19th, 2020 (Sprint 2)</td>
  </tr>
   <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/4">4</a></td>
    <td>
        <ul>User can track all financials</ul>
    <td><ul>Simon Lim</ul><ul>Manraj Rai</ul><ul> Samuel Huang</ul></td>
    <td>March 17th, 2020 (Sprint 3)</td>
  </tr>
 <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/7">7</a></td>
    <td>
        <ul>User can access logs</ul>
        <ul>User can audit trails</ul>
        <ul>User can track accountability</ul>
    <td><ul>Simon Lim</ul><ul>Manraj Rai</ul></td>
    <td>March 17th, 2020 (Sprint 3)</td>
  </tr>
   <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/6">6</a></td>
    <td>
        <ul>Admin accesses the "role assignment" page</ul>
        <ul>User can audit trails</ul>
        <ul>The system modifies the role of the users</ul>
    <td><ul>Simon Lim</ul><ul>Samuel Huang</ul></td>
    <td>March 17th, 2020 (Sprint 3)</td>
  </tr>
   <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/1">1</a></td>
    <td>
        <ul>User can view the material list</ul>
        <ul>User can create new list of material</ul>
        <ul>System displays the material needed for a part</ul>
    <td><ul>Simon Lim</ul><ul>Samuel Huang</ul></td>
    <td>March 17th, 2020 (Sprint 3)</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/5">5</a></td>
    <td>
        <ul>User can toggle triggers on and off</ul>
        <ul>Behaviour of application changes based on triggers</ul></td>
    <td><ul>Manraj Rai</ul><ul>Simon Lim</ul><ul>Bowen Song</ul></td>
    <td>April 7th, 2020 (Sprint 4)</td>
  </tr>
 <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/8">8</a></td>
    <td>
        <ul>User can select to generate report</ul>
        <ul>CSV is generated and downloaded for the user</ul>
      <ul>PDF is generated and downloaded for the user</ul></td>
    <td><ul>Manraj Rai</ul><ul>Lauren Lim</ul></td>
    <td>April 7th, 2020 (Sprint 4)</td>
  </tr>
  <tr>
    <td><a href="https://github.com/Manraj45/soen390-team08/issues/8">8</a></td>
    <td>
        <ul>User can receive an email when they order a bike</ul>
        <ul>User can receive an email when they order a component</ul>
      <ul>A user whose role is changed can receive an email</ul></td>
    <td><ul>Manraj Rai</ul><ul>Simon Lim</ul><ul>Bowen Song</ul></td>
    <td>April 7th, 2020 (Sprint 4)</td>
  </tr>
</table>

**4. Completed Tests**

The following links are to the relevant files related to testing that have been implemented in our project:

# Frontend Tests:

## [Idle Timer Container (Sprint 2)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/src/test/IdleTimerContainer/IdleTimerContainer.test.tsx)
1. Test if the component can render without crashing by creating a shallow render with `Enzyme`
2. Snapshot test to compare current render with a saved snapshot

## [Inventory (Sprint 2)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/src/test/Inventory/Inventory.test.tsx)
1. Test if the inventory component can render without crashing by creating a shallow render with `Enzyme`
2. Snapshot test to compare current render with a saved snapshot

## [Login Page (Sprint 2)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/src/test/LoginPage/LoginPage.test.tsx)
1. Test if the component can render without crashing by creating a shallow render with `Enzyme`
2. Snapshot test to compare current render with a saved snapshot

## [Registration (Sprint 2)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/src/test/RegistrationPage/RegistrationPage.test.tsx)
1. Test if the component can render without crashing by creating a shallow render with `Enzyme`
2. Snapshot test to compare current render with a saved snapshot

## [User Logs (Sprint 3)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/src/test/UserLogs/UserLogs.test.tsx)
1. Test if the component can render without crashing by creating a shallow render with `Enzyme`
2. Snapshot test to compare current render with a saved snapshot

# Backend Tests:

## [Authentication Service (Sprint 2)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/backend/src/test/services/authenticationService/authenticationService.test.ts)

Tests the authentication service to check the following cases:

Login:

* Correct password and email
* Incorrect password and correct email
* Correct password and incorrect email

Logout:

* Logout Successfully

Generating new access token:

* Refresh token is null
* Refresh token is invalid
* New access token generated successfully 

## [Registration Service (Sprint 2)](https://github.com/Manraj45/soen390-team08/blob/development/bike-erp/backend/src/test/services/registrationService/registrationService.test.ts)

Tests the registration service to check the following cases:

* Correct name, password and email
* Incorrect name, correct password and correct email
* Correct name, incorrect password and correct email
* Correct name, correct password and incorrect email

## [Inventory Service (Sprint 2)](https://github.com/Manraj45/soen390-team08/blob/development/bike-erp/backend/src/test/services/inventoryManagementService/inventoryService.test.ts)

Tests the inventory management service to check the following cases, on several combinations of the following:

* Invalid identification number input when fetching components
* Not a number input for identification when fetching components
* Invalid quantity number input when fetching components
* Not a number input for quantity when fetching components

## [Accounting Service (Sprint 3)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/backend/src/test/services/accountingService/accountingService.test.ts)

Tests the accounting service to check the following cases, on several combinations of the following:

* Create account payable successfully
* Get account payables for user successfully
* Create account receivable
* Get account receivable successfully

## [Account Management Service (Sprint 3)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/backend/src/test/services/accountManagementService/AccountManagementService.test.ts)

Tests the account management service to check the following cases, on several combinations of the following:

* Updating user role with valid role and email
* Updating user role with invalid role and valid email
* Updating user role with valid role and invalid email
* Updating user role of the current user

## [Bike Order Service (Sprint 3)](https://github.com/nasaku898/soen390-team08/blob/development/bike-erp/backend/src/test/services/bikeOrderService/bikeOrderService.test.ts)

Tests the bike order service to check the following cases, on several combinations of the following:

* Updating/create bike  
* Verify valid data type for quantity
* Verify valid data type for price
* Verify positive quantity
* Verify positive price

## [Reporting Service (Sprint 4)](https://github.com/Manraj45/soen390-team08/blob/development/bike-erp/backend/src/test/services/reportingService/reportingService.test.ts)

Tests the reporting service to check the following cases, on several combinations of the following:

Sales Report:

* Verify if the start date is entered
* Verify if the end date is entered
* Verify if the start date is greater than end date
* Verify if we can fetch the information

Expenses Report:

* Verify if the start date is entered
* Verify if the end date is entered
* Verify if the start date is greater than end date
* Verify if we can fetch the information

Test Coverage:
To generate the test coverage, you can run the following command under backend: `npm run testCoverage`

![Code Coverage](https://cdn.discordapp.com/attachments/484102130286854144/829433375995461734/unknown.png)

![Detail Coverage](https://cdn.discordapp.com/attachments/484102130286854144/829434640770793553/unknown.png)