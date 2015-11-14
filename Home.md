Welcome to the engineering-inventory wiki!

# _#equipment.php class reference_
## **equipment Class**
A class that contains that contains an add function. It connects to “adb.php” which is a class that encapsulates mysql php fuctions.

Method
add_equipment ($name, $time_purchased, $description, $price)
Insert an equipment into the assigned table in the database and runs query on an existing database connection.  If there is no connection it creates a new connection and it returns true if query is successful, else false.


### _#addEquipment.php class reference_
### **addEquipment Class**
A class that includes the equipment class and checks if the function “add_equipment ($nam,$time_purchase,$description,$price)”works.  Returns successfully added if query result is true, else returns an error message. It has a form which takes user input of equipment details in order to add the equipment into the assigned table.	
