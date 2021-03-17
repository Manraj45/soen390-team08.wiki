# Bike Representation in Database
![Bike E/R](https://cdn.discordapp.com/attachments/484102130286854144/821511667946487828/bike_er.png)

Like shown in the image, the Bike is composed of many tables.

### component

The table `component`'s primary key is `component_id`, it is an auto-incrementing `int`.

The `price` is a `float` and the `quantity` is as `int`. As for the `specificComponentType`, it is a `TINYTEXT`.

There rest of the attributes are of type `ENUM`:
* `component_type`:
    * `FRAME`
    * `WHEEL`
    * `SEAT`
    * `DRIVE_TRAIN`
    * `HANDLE`
* `component_status`:
    * `AVAILABLE`
    * `UNAVAILABLE`
    * `INCOMING`
* `size`:
    * `LARGE`
    * `MEDIUM`
    * `LARGE`

### component_location

This table only has two attributes:
* `component_id`, an `int`
* `location_name`, a `VARCHAR`

The primary key of this table is a superkey composed of the two attributes.

### bike

The primary key of this table is `bike_id`. This attribute is stored as an auto-incrementing `int`.

The `price` attribute is a `float` and the `quantity` attribute is an `int`.

There are two attributes that are `TINYTEXT`:
* `color`
* `grade`

The `bike_description` is a `MEDIUMTEXT`.

Lastly, the `size` of type `ENUM`:
* `LARGE`
* `MEDIUM`
* `SMALL`

### frame

The primary key is the `frame_id`. It is an auto-incrementing `int`. This key references the `component_id` from the `component` table.

The `frame_type` is an `ENUM`:
* `UTILITY`
* `TOURING`
* `MOUNTAIN`

### handle

The primary key is the `handle_id`. It is an auto-incrementing `int`. This key references the `handle_id` from the `handle` table.

The `handle_type` is an `ENUM`:
* `FLAT`
* `BULLHORN`
* `DROP`

### wheel

The primary key is the `wheel_id`. It is an auto-incrementing `int`. This key references the `wheel_id` from the `wheel` table.

The `wheel_type` is an `ENUM`:
* `UTILITY`
* `TOURING`
* `MOUNTAIN`

### seat

The primary key is the `seat_id`. It is an auto-incrementing `int`. This key references the `seat_id` from the `seat` table.

The `seat_type` is an `ENUM`:
* `PERFORMANCE`
* `CUSHIONED`

### drive_train

The primary key is the `drive_train_id`. It is an auto-incrementing `int`. This key references the `drive_train_id` from the `drive_train` table.

The `drive_train_type` is an `ENUM`:
* `NOVICE`
* `INTERMEDIATE`
* `ADVANCED`
* `EXPERT`

### composed_of

The table `composed_of` is a table that references the IDs of the following:
* `bike`
* `handle`
* `wheel`
* `frame`
* `seat`
* `drive_train`

Its primary is a superkey composed of all these attributes.

# Account Representation in Database
![Account E/R](https://cdn.discordapp.com/attachments/484102130286854144/812456386478080081/Account.png)

The `account` entity is constituted of many attributes. 

Its primary key is `account_id`, which is an auto-incrementing `int` key. There is also a candidate key which is `email`. In fact, `email` is a `UNQIUE` `VARCHAR`.

There is also one attribute that is an `ENUM`. This is the `role` attribute and the enum is composed of:
* `ADMIN`, 
* `MANAGER`, 
* `EMPLOYEE`, 
* `CUSTOMER`.

The rest of the attributes are normal attributes that are a `TINYTEXT`:
* `first_name`, 
* `last_name`
* `password`
* `recovery_question1`
* `recovery_question1_answer`
* `recovery_question2`
* `recovery_question2_answer`
*  `organization`).

# Account Payable Representation in Database
![Account Payable E/R](https://cdn.discordapp.com/attachments/484102130286854144/812456390131580988/AccountPayable.png)

The Account Payable relation is represented as multiple tables in the database.

### account_payable

The primary key of the `account_payable` table is the `account_payable_id` which is an auto-incrementing `int`.

There are three other attributes in this table:
* `total`, a `float`
* `payable_date`, a `datetime`
* `account_id` that references `account_id` from the `account` table.

### transaction_item

The primary key of the `transaction_item` is `transaction_id`, which is an auto-incrementing `int`.

These are the other attributes composing this table:
* `cost`, a `float`
* `quantity_bought`, an `int`
* `component_id`, an `int` that references the `component_id` of the table `component`.

### consist_of

The primary key of the `consist_of` table is the the `transaction_id` which is an `int` that references the `transaction_id` of the `transaction_item` table.

The other attribute in this table is the `account_payable_id` which is an `int` that references the `account_payable_id` of the `account_payable` table.

# Account Receivable Representation in Database
![Account Receivable](https://cdn.discordapp.com/attachments/484102130286854144/821511127803363348/Account_receivable.png)

The primary key is the `account_receivable`, which is an auto-incrementing `int`.

The other attribute of this table is the `email` , `total` and `payable_date`

# User Logs Representation in Database
![User Logs E/R](https://cdn.discordapp.com/attachments/576241136079863838/821877731561570304/User_Logs.png)

The `user_logs` entity is constituted of attributes `log_id` which is an auto-incrementing primary key, `email`, `activity` and `timestamp`.