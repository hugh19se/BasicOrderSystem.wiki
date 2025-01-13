By default, the `IOrderRetriever` interface uses `JSONOrderRetriever` to simulate db calls as I can't currently host a SQL Server instance for this project. If you want to test the SQL Server capability in `SQLServerOrderRetriever`, you will need to follow the below steps using SQL Server Management Studio

 ## Creating the database
Right click your Databases folder and click "Create Database"

![image](https://github.com/user-attachments/assets/c7aec584-7433-44f5-909b-f36d764ef576)

Name the database `OrderDB` and click Ok

![image](https://github.com/user-attachments/assets/a4d4134c-2c1f-473f-a1a2-36bd1043eb05)

 ## Running the script
The "SQL Server Setup" folder in the repo contains a file called "OrderDB.sql". Open it in SSMS and run it

![image](https://github.com/user-attachments/assets/c6c26a62-b418-4fe9-9d67-793d586d3269)

you should now be able to query the `Customers` and `Orders` tables, as well as being able to execute the `GetCustomers` and `GetOrders` stored procedures.

 ## If you have already created an account on your SQL Server instance with necessary permissions, you can skip to [Adding the SQL Server user to the App Settings](https://github.com/hugh19se/BasicOrderSystem/wiki/SQL-Server-Setup#adding-the-sql-server-user-to-the-app-settings)

 ## User creation
Right click the Logins folder on the server level, and click "New Login"

![image](https://github.com/user-attachments/assets/817f4111-a831-44ac-a325-af30ff5673bd)

Set the Login name, the Password, and the Default database. I have set the Login name to `WebAPIUser`, you may chose another

![image](https://github.com/user-attachments/assets/18c763c1-b244-4530-8ba5-7560171a10ea)

Click Ok

Next, in the Security/Users folder of your database, right click the Users folder and click "New User"

![image](https://github.com/user-attachments/assets/7f61b33a-61bd-4257-9ee9-4e9429fb106e)

Set the User name and the Login name to the same as the login you just created on the server level, and set the Default schema to guest

![image](https://github.com/user-attachments/assets/d2a78568-80de-43ca-922a-ee007e3f3d24)

Click on the Securables tab, then "Search"

![image](https://github.com/user-attachments/assets/cc44218d-e4dd-4c32-bbfa-eb031eaf97e8)

Select "All objects of the types..."

![image](https://github.com/user-attachments/assets/3358f2d1-a565-4183-a32e-2ac6dcc1203e)

Then select "Stored Procedures"

![image](https://github.com/user-attachments/assets/a5abc155-c217-47c6-acea-6be5f06a37bd)

Click Ok

Once you have done this, a list of stored procedures should show. For all of the user created stored procedures, you need to select the stored procedure, and tick the "Grant" box under the "Execute" permission

![image](https://github.com/user-attachments/assets/419e7573-f225-4345-9918-5ff640ffeff2)

Once this is done, click the Ok button. The user is now set up and ready for use

 ## Adding the SQL Server user to the App Settings
In `appsettings.json`, there should be an `OrderDB` key that looks like this:

```
"OrderDB": {
  "ConnectionString": {
    "Server": "",
    "Database": "",
    "Username": "",
    "ApplicationName": "BasicOrderSystem.WebAPI"
  },
  "GetCustomersStoredProcedure": "dbo.GetCustomers",
  "GetOrdersStoredProcedure": "dbo.GetOrders"
}
```

You need to set the Server, database, and username values accordingly. Provided you followed the login setup guide, the Database and Username values should be , `OrderDB` and `WebAPIUser` respectively.

The password can be added as an extra key in the ConnectionString json, but ideally it should be added to the user secrets. This can be done either via the command line or Visual Studio

 ### Adding User Secrets from command line/terminal
Go to the path for the BasicOrderSystem.WebAPI project (same folder as the .csproj file) and run the following commands:
```
dotnet user-secrets init
dotnet user-secrets set "OrderDB:ConnectionString:Password" "YourLoginPassword"
```

 ### Adding User Secrets from Visual Studio
Right click the BasicOrderSystem.WebAPI project and select "Manage User Secrets"

![image](https://github.com/user-attachments/assets/c99a9c5a-b9f9-4008-9e78-2b2e7ec30459)

This should open a new file, secrets.json. Add the following text to the file:
```
{
  "OrderDB:ConnectionString:Password": "YourLoginPassword"
}
```

Finally, to enable SQL Server connectivity, go to either `appsettings.Development.json` or `appsettings.json` depending on target and change `OrderDBDriver` from `JSON` to `SQLServer`\
Before:
```
...
  "OrderDBDriver": "JSON",
  "OrderDB": {
    "ConnectionString": {
...
```
After:
```
...
  "OrderDBDriver": "SQLServer",
  "OrderDB": {
    "ConnectionString": {
...
```