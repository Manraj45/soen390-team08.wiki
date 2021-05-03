> The change logs can be found [here](https://github.com/nasaku898/soen390-team08/wiki)

## Authentication Service

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838810052738547732/unknown.png)

The `authentication_route` uses the `AuthentificationService`. This last class follows the `singleton` pattern. In fact, we utilize the singleton pattern to avoid having many instances of this service being created. Therefore whenever a class needs to use it, it will always be the same instance. The way we implemented is by making the constructor private thus not allowing the creation outside of this class. Next, we implemented a getter that will instantiate the singleton or return the instance that has already been created.

The `AccountDao` is a class that interact with the `Account` model to fetch the information from the database.

---

## Registration

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838810214165512262/unknown.png)

The `registration_route` uses the `RegistrationService`. This last class follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`.

Like the `AuthentificationService`, the `RegistrationService` deals with the `AccountDao`m which is a class that interact with the `Account` model to fetch the information from the database.

---

## Inventory

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838810340988289034/unknown.png)

The `component_route` uses the `InventoryManagementService`. This last class deals with the `ComponentDao` which fetches the information from the database using the `Component` model.

---

## Account Management

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838810587127480330/unknown.png)

The `account_management_route` uses the `AccountManagementService`. This last class follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. The `AccountManagementService` deals with the `AccountDao` which fetches the information from the database using the `Account` model.

---

## Accounting

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838819325728915466/390_-_Class_diagram_sprint_3-Page-2.png)

The `accounting_routes` uses the `AccountingService`. This last class follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. This last class deals with the `AccountPayableDao` which fetches the information from the database using the `AccountPayable` model.
In addition, the `AccountingService` deals with the `AccountReceivableDao` which fetches the information from the database using the `AccountReceivable` model.

---

## Bike Order

### Class Diagram

![](https://cdn.discordapp.com/attachments/484102130286854144/838810707226918922/unknown.png)

The `bike_routes` uses the `BikeOrderService`. The `BikeOrderService` follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. This last class deals with the `BikeDao` which fetches the information from the database using the `Bike` model.

---

## User Logs

### Class Diagram

![User Log](https://cdn.discordapp.com/attachments/510590723553492992/821899391509463040/unknown.png)

The `user_log_routes` uses the `UserLogService`. The `UserLogService` follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. This last class deals with the `UserLogDao` which fetches the information from the database using the `Bike` model. `BikeOrderService`, `AccountManagementService`. `RegistrationService` and `AccountingService` use the `UserLogService`.

---

## Email Service

### Class Diagram

![Email Service](https://media.discordapp.net/attachments/484102130286854144/829425173660303420/unknown.png?width=494&height=701)

The `email_routes` uses the `EmailService`. The `EmailService` follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. This last class deals with the `EmailDao` which fetches the information from the database.

---

## Reporting Service

### Class Diagram

![Reporting Service](https://media.discordapp.net/attachments/484102130286854144/829425846795239475/unknown.png?width=701&height=701)

The `accouting_routes` uses the `ReportingService`. The `ReportingService` follows the `singleton` pattern. The implementation of this pattern is the same as the `AuthentificationService`. This last class deals with the `ReportDao` which fetches the information from the database.

---

## Triggers

### Class Diagram

![Trigger Service](https://media.discordapp.net/attachments/484102130286854144/829423936197754940/unknown.png?width=522&height=702)

The `triggers_routes` uses the `TriggerService`. This last class deals with the `TriggerDao` which fetches the information from the database.
