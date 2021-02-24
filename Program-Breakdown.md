# Components
### User login > `Authentication Service`
* Login through email + password
    * password encryption
* If necessary, redirect to account registration (account creation)

* Login message (nice to have)

### User registration > `Registration Service`
* Registration
    * email + password
    * first name, last name
    * recovery questions, recovery answers,
    * organization

### User settings > `Account Management Service`
* Modify email, password, FN/LN, role
* Delete account

# Core Features
### Keeping track of the inventory > `Inventory Management Service`
* Create new items
* Edit and track quantities

### Ordering goods > `Order Service`
* Order components to be manufactured at specified factories
* Order bikes to be shipped to specified retailers
* Track order

### Viewing accounts > `Accounting Service`
* Accounts payable (from company to manufacturer)
* Accounts receivable (from retailer to company)

### Sending emails > `Emailing Service`
* Send emails to concerned parties (late production, delivery delay, etc.)