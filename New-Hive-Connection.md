New Hive Connection

The tool's method of connecting to Hive databases is consistent with database tools like Datagrip. 
If you have other database tools installed, you can refer to their database connection information for guidance.

Server: Enter the server address where the Hive database is installed. If it's on your local computer, you can use "localhost" or "127.0.0.1". If it's on a remote server, enter the server's IP address.

Port: Input the Hive port number. The default port number is 10000. If a custom port number was used during installation, input that instead.
Username: Provide the username permitted to connect to the Hive database. Ensure this user has the necessary permissions for tool usage, such as CRUD operations.

Password: Enter the corresponding password for the provided username. If you encounter connection errors, verify the accuracy of the password.

Database: Specify the name of the existing database you want to connect to.

![image](https://github.com/ryjfgjl/ExcelToDatabase/assets/39375647/6001597a-70a2-4210-8f74-263a8c729de1)

Advanced Options: By default, data import uses the "insert into" statement, suitable for smaller files. For larger datasets, it's recommended to use the "load" write method. When using "load" write, you need to input the server information where Hive is installed in the advanced options interface. Additionally, for the first use, you'll need to log in to the server using WinSCP and save the session.