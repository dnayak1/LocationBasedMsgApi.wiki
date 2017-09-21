### Database consist of two tables - 
1. User Table and
2. Message Table

## USER table
1. Username - VARCHAR(40) - Primary Key, Non Null
2. Password - VARCHAR(45) - Non Null
3. First Name - VARCHAR(45) - Non Null
4. Last Name - VARCHAR(45) - Non Null


## MESSAGE table
1. messageId - INT(11) - Primary Key, Non null, Unique Index, Auto increment
2. Sender - VARCHAR(45) - Non Null
3. Receiver - VARCHAR(45) - Non Null
4. Message - VARCHAR(45) - Non Null
5. isRead - TINYINT(1) - Non Null
6. isLocked - TINYINT(1) - Non Null
7. Date - DATETIME - Non Null
