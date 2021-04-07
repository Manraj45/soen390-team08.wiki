> The change logs can be found [here](https://github.com/nasaku898/soen390-team08/wiki)

## Login & Registration
Login | Registration
:----:|:------------:
[[images/desktop_login.png]] | [[images/desktop_registration.png]]

The user is presented with the Login page upon landing on our website. They have two options: either they log in, assuming their credentials match one of the ones in our database, or they can register, where they will be redirected to the Registration page.

Should the user try to log in with invalid credentials, a message will prompt the user to either revise their credentials (for a wrong username or a wrong password) and to make sure they have an account (otherwise to click the REGISTER button).

A user wishing to create an account will be redirected to the Registration page, where they will be prompted to complete fields pertinent to their account creation. The `organization` field refers to the company name. The newly registered user will be be able to choose from a list of existing organizations and, should their organization not be part of the list, they will have the option to create their account using a custom company name.

***

## Account Settings
Account customization | Payment history
:--------------------:|:---------------:
[[images/desktop_user_customization.png]] | [[images/desktop_user_history.png]]

The user will have the posibility to tailor their account settings, for a more personalized and immersive use of the ERP. The FN/LN fields will become the user's display name, within their chosen organization and to other users. Users will also have the option to change their password or chose a file to upload as a profile picture. This will allow them to distinguish themselves from other users.

Users will also have the option to permanently delete their account. This option will be doubly-protected, with a two-step confirmation, so no erronous account deletions happen.

> `Nice to have`: Users should be able to modify their recovery questions. 

The users will also have the possibility to check out their transaction history, detailing their previous orders' cost and date. Each row will refer to an invoice, which the user will be able to access and review.

***

## Ordering
Ordering bicycles | Ordering components 
:----------------:|:-------------------:
[[images/desktop_order_bikes.png]] | [[images/desktop_order_components.png]]

Ordering bicycles is a functionality connecting the company with retailers, such that retailers will be able to order bicycles from the company through an interface, defining the bicycles according to the available components. Retailers can bulk order bikes from the company, which will subsequently create an Accounts Receivable invoice, complete with order number, content and calculated shipping.

Ordering components is an internal functionality called upon from the company to the machinery and assembling factories to make sure they don't run out of stock. Companies can bulk order components from factories, which will subsequently create an Accounts Payable invoice and add demands to the production line. If there is a problem with the production factory, be it for a delay in production or a low stock of raw material, the manager will be a alerted via email.

***

## Miscellanious
Permission management | Inventory
:--------------------:|:---------:
[[images/desktop_permissions_managements.png]] | [[images/desktop_inventory.png]]

Permission management allows the manager of the company to add or restrict permissions to the employees also using the ERP, should they want to make component orders, manage invoices, change the configuration of automated emails, or more.

The inventory page will allow the company to keep track of their factory productions, sorted by location. The inventory should display what has been produced, what is currently being produced, and what is queued to be produced.

***

## Payment
Payment Page
:--------------------:
[[images/desktop_payment.png]]

Payment page allows the user to process a transaction of their recent order. This is page is accessible right after the user clicks on proceed on the order component or the order page.

***

## Updated UI for Order Bike
![Order Bike UI Updated](https://cdn.discordapp.com/attachments/484102130286854144/829410410880958514/Order_Bike_Updated_UI.png)
***
## Mobile mockups can be found [here](https://github.com/nasaku898/soen390-team08/wiki/UI-Mockups-(mobile)).