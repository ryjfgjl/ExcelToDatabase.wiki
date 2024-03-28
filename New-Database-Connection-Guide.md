# ExcelToDatabase New Database Connection Guide
## Getting Help
Email: [ryjfgjl.zhang@gmail.com](mailto:ryjfgjl.zhang@gmail.com)
Email1: [ryjfgjl@qq.com](mailto:ryjfgjl@qq.com)
WeChat: ryjfgjl
## Create a New MySQL Connection
The tool uses TCP/IP protocol for database connection, similar to the connection method used by Navicat and other database tools. If you have other database tools installed, you can refer to their database connection information for filling in.
Server: Enter the server address where the MySQL database is installed.
For a local database connection, you can enter localhost, 127.0.0.1, or your computer's IP address.
For a remote database connection, enter the server's IP address.

Port: Enter the MySQL port number. The default port number is 3306. If you used a custom port number during installation, please enter that instead.
Username: Enter the username that is allowed to connect to the MySQL database and has the necessary permissions to use the tool (e.g., for CRUD operations).
Password: Enter the corresponding password for the username provided. If the connection fails, double-check that the password is correct.
Database: Enter the name of the database where you want to import data.
Step 1: Fill in the necessary connection information and click "Test Connection".
Step 2: After a successful connection prompt, provide a connection name, select the database you want to import, and click "OK".
Common Issues:
ERROR 1045: Access denied for user 'root'@'localhost' (using password: YES)

Password mismatch: Double-check the password and re-enter it.

Host is not allowed to connect to this MySQL server

When connecting to a remote database, ensure that the remote database allows remote connections. Refer to [Host is not allowed to connect to this MySQL server](https://blog.csdn.net/weixin_43989637/article/details/112009123) for details.

## Create a New Oracle Connection
The tool's connection method is consistent with Navicat, PL/SQL Developer, and other database tools. If you have other database tools installed, you can refer to their database connection information for filling in.
Note:
The tool directory should not contain Chinese characters, or else the connection may fail.
Avoid using superusers like SYSDBA or SYSTEM for connection. Imported tables will be under the connected user.

Server Name: Enter the server address where the Oracle database is installed.
For a local database connection, you can enter LOCALHOST, 127.0.0.1, or your computer's IP address.
For a remote database connection, enter the server's IP address.

Port: Enter the Oracle port number. The default port number is 1521. If you used a custom port number during installation, please enter that instead.
Service Name/SID: Enter the service name or SID.
Username: Enter the username that is allowed to connect to the Oracle database and has the necessary permissions to use the tool (e.g., for CRUD operations).
Password: Enter the corresponding password for the username provided. If the connection fails, double-check that the password is correct.
Step 1: Fill in the necessary connection information and click "Test Connection".
Step 2: After a successful connection prompt, provide a connection name and click "OK". Common Issues:
DPI-1047: Cannot locate a 64-bit Oracle Client library

The tool directory should not contain Chinese characters. Move the tool to a directory with English characters and try again.

Create a New SQL Server Connection
The tool supports both Windows authentication and SQL Server authentication. The method of filling in the information differs between the two. You can refer to SQL Server Management Studio or Navicat for database connection details.
Windows Authentication:
Server Name: You can enter the computer's hostname, localhost, 127.0.0.1, or the computer's IP address.
Username: Defaults to the computer's hostname\username when logged in.
Password: Leave blank by default.
Database: Enter the name of the database you want to import into.
Schema: The default schema is dbo. If you want to import into a different schema, enter its name.
Step 1: Click "Test Connection" directly.
Step 2: Select the database and schema you want to import data into, fill in the connection name, and click "OK".
SQL Server Authentication
To connect using SQL Server Authentication, ensure that mixed mode authentication is specified during the database installation; otherwise, the connection will fail.
Server: Enter the server address where the SQL Server database is installed.
For a local database connection, you can enter the computer's hostname, localhost, 127.0.0.1, or your computer's IP address.
For a remote database connection, enter the server's IP address.

Username: Enter the username that is allowed to connect to the SQL Server database and has the necessary permissions to use the tool (e.g., for CRUD operations).
Password: Enter the corresponding password for the username provided. If the connection fails, double-check that the password is correct.
Database: Enter the name of the database you want to connect to.
Schema: The default schema is dbo. If you want to connect to a different schema, enter its name.
SQL Server Management Studio with SQL Server Authentication is depicted in the following image:
Step 1: Choose SQL Server Authentication for authentication, enter the connection information, and click "Test Connection".
Step 2: Select the database and schema you want to connect to, enter the connection name, and click "OK".
ODBC Driver: In the advanced options interface under ODBC Driver, the installed ODBC drivers on your computer are listed. The tool automatically selects the highest version for connection. If this option is empty, it means there are no available ODBC drivers on your computer, and you need to install them before connecting. If the ODBC driver version is too low, it might also cause connection issues. Download and install the latest ODBC driver and then restart the tool to try again. [Download Microsoft ODBC Driver 18 for SQL Server (x64)](https://go.microsoft.com/fwlink/?linkid=2242886)
New PostgreSQL Connection
The tool's method of connecting to PostgreSQL is similar to that of Navicat and other database tools. If you have other database tools installed, you can refer to their database connection information for guidance.
Server: Enter the server address where PostgreSQL is installed.
For a local database connection, you can use localhost, 127.0.0.1, or your computer's IP address.
For a remote database connection, enter the server's IP address.

Port: Enter the PostgreSQL port number. The default port number is 5432. If you customized a different port during installation, please provide that port number.
Username: Enter the username allowed to connect to the PostgreSQL database, with appropriate permissions for tool usage (e.g., CRUD operations).
Password: Enter the corresponding password for the provided username. If the connection fails, double-check the correctness of the password.
Database: Enter the name of the existing database you want to connect to.
Schema: The default schema is 'public'. If you want to connect to a different schema, enter its name.
Step 1: Enter the database connection information and click "Test Connection".
Step 2: Choose the schema you want to import, enter the connection name, and click "OK".
Common Issues:
If you encounter the error "utf-8' codec can't decode byte 0xd6 in position 62: invalidcontinuation byte", please double-check the correctness of the connection information.

New Access Connection
To create a new Access connection, follow these steps:
Select an Access database file. If you don't have one, create a new file first.

Once selected, click "Start". If you see the message "Database connected, starting import", it indicates that the database connection was successful.
If you encounter an error indicating that the driver program is not found, you need to [download and install the ODBC driver program](https://www.microsoft.com/zh-cn/download/details.aspx?id=13255).
If you see an error stating that the file is being used by another program, please close the Access file before importing.
If you encounter an error stating that the tool's path cannot contain Chinese characters, move the tool to a path that does not include Chinese characters and try again.

New SQLite Connection
To establish a new SQLite connection, follow these steps:
Choose an existing SQLite database file. If you don't have one, you can create a new file or input a filename for the tool to automatically create.

The SQLite database does not require installation; you only need to provide a file.

New Hive Connection
The tool's method of connecting to Hive databases is consistent with database tools like Datagrip. If you have other database tools installed, you can refer to their database connection information for guidance.
Server: Enter the server address where the Hive database is installed. If it's on your local computer, you can use "localhost" or "127.0.0.1". If it's on a remote server, enter the server's IP address.
Port: Input the Hive port number. The default port number is 10000. If a custom port number was used during installation, input that instead.
Username: Provide the username permitted to connect to the Hive database. Ensure this user has the necessary permissions for tool usage, such as CRUD operations.
Password: Enter the corresponding password for the provided username. If you encounter connection errors, verify the accuracy of the password.
Database: Specify the name of the existing database you want to connect to.

Advanced Options: By default, data import uses the "insert into" statement, suitable for smaller files. For larger datasets, it's recommended to use the "load" write method. When using "load" write, you need to input the server information where Hive is installed in the advanced options interface. Additionally, for the first use, you'll need to log in to the server using WinSCP and save the session.
New DM Connection
The tool's connection method with DM Management Tool is consistent. You can refer to its database connection information for guidance.
Server: Enter the server address where the DM database is installed. Use "LOCALHOST" or "127.0.0.1" for local installations or the server's IP address for remote installations.
Port: Input the port number for DM. The default port number is 5236. If a custom port was used during installation, input that instead.
Username: Provide the username permitted to connect to the DM database. Ensure this user has the necessary permissions for tool usage, such as CRUD operations.
Password: Enter the corresponding password for the provided username. If you encounter connection errors, verify the accuracy of the password.
Schema: Specify the schema where you want to import the data.# ExcelToDatabase: Automatically convert excel to database
<img width="959" alt="首页" src="https://github.com/ryjfgjl/ExcelToDatabase/assets/39375647/b7f15080-d4ed-42c4-b9e7-047bcf0c4ed9">


## What is it?
**ExcelToDatabase** is an automated tool that can batch import excel (xls/xlsx/xlsm/xlsb/csv/txt) into the database (mysql/oracle/sql server/postgresql/access/hive/sqlite/dm). ***Automation*** is its main feature, because it can automatically generate table information based on excel to establish contact with the database, and finally import the data into the database table. ***Batch*** is another feature of it, because it can be automated, so you can import thousands of tables at one time instead of importing them one by one. ***Scheduled*** import and export, real-time refresh, to achieve seamless connection between Excel data and database table data.

## Features
### Automatic
  The tool can automatically generate table names, column names, column types and lengths based on excel, and finally create tables and import data, or automatically match and append or update data based on the generated table information and database tables.
  
### Batch
  Usually you can only use other tools to manually import excel into the database one by one, but now, you can import thousands of tables at once.

### Simple
  Just provide the excel file location and target database connection information, and the tool will start working until all excel is imported.

### Fast
  It takes 3s to import all 10 excel sheets with 10,000 rows x 20 columns x 1MB each. 
  It only takes 3m24s to import a large excel with 1 million rows x 50 columns x 300MB.
  It only takes 5m35s to import a giant csv with 10 million rows x 30 columns x 4GB. 
  and importing a giant excel with 10 sheets totaling 10 million rows x 50 columns x 2GB only takes 31m25s 
  (normal notebook test)

### Smart
  Do you often encounter errors when importing manually? do not worry! Tools can easily avoid or automatically correct them.

### Timing
  You can use the built-in scheduled task function or combine it with other scheduled task programs to achieve scheduled import.

### Real-time
  Using scheduled tasks, when excel data is updated, it can be updated synchronously to the database in real-time.
  
### Security
  The software is green and requires no installation, and can work under any network conditions.


## Supported Environment: 
  * Windows
  * MySQL/Oracle/SQLServer/PostgreSQL/Access/Hive/SQLite/DM
  * Excel(xls,xlsx,xlsm,xlsb,csv,txt)

## Where to get it

   [Download](https://sourceforge.net/projects/exceltodatabase/files/latest/download)
    
## Usage

1. Click ExcelToDatabase.exe to start the program
2. Create a new database connection
3. Create a new configuration after the database connection is successful.
4. Select the Excel to be imported, the target table and the import mode (required)
5. Adjust advanced options as needed (optional)
6. Click Start

## API
The tool provides API capabilities that can be called by other applications for background import without a graphical interface.

For example: ExcelToDatabase.exe "Test connection 1" "Test configuration 1"

Command: ExcelToDatabase.exe

Parameter 1: Test connection 1--connection name

Parameter 2: Test configuration 1--configuration name

## Getting Help
  Email: ryjfgjl.zhang@gmail.com

  Email1: ryjfgjl@qq.com
  
  WeChat: ryjfgjl

## Left Options Introduction:

### Excel：
  Select the excel directory or file that needs to be imported.

  Select files: Select one or more excel files, the selected files will be imported
  
  Select directory: Select a folder, and all excel files under this folder will be imported.

### Target table: 
  Auto Generate: The tool automatically generates the table name through the excel file name and sheet name.

  Input or Select: select or enter a table name

### Mode：
  Append: Add records to the target table
  
  Update: Delete the same records in the target table and re-import the data from Excel
  
  Overwrite: Delete all records in the target table and re-import the data from Excel
  
  Rebuild: Delete the target table and re-import the data from Excel
  
## Right Options Introduction:
### Excel options:
  #### Read Engine
    Default engine: supports all options
    Fast engine: faster, but some functions are limited, including: Excel needs to be installed on the computer. 
    It is only effective when the file format is xls/xlsx. It 
    does not support specifying the label of the imported column. 
    This option will lock the excel file and occupy more space. Computer resources, 
    it is recommended to only enable it when the file is large
  #### Recurse Subdirectories
    Traverse all excel files in the selected directory and its subdirectories. 
    This is only valid when the data source selects a folder.
  #### Skip files that have not been updated since the last import
    Record the modification time of each successfully imported excel. The next time you import, 
    only the excel with updated modification time or the newly added excel will be imported.
    (Invalid after the data source folder is changed)
  #### Select the Sheet's
    Name: For example: Sheet1,Sheet2
    Index: 1,2
    Multiple sheets are separated by commas. If not filled in, all will be imported by default.
  #### Select the Header's
    Name: name,age,birthday
    Index: 1,2,3
    Label: A:C
    If left blank, all columns will be imported by default. CSV/TXT does not support labels.
  #### Field Name Row
    Specify which row to use as the column name. The first row starts from 1. If left blank, it defaults to 1.
    Supports multi-level headers, example: 1-3
    You can fill in 0, which means the data starts from the first row, and the column names are A, B, and C. . . name,
  #### First Data Row
    The number of data starting rows. If not filled in, the default is the number of rows in the header + 1
  #### Import Rows
    Specify the number of rows to import, default is all rows
  #### Skip Footer Rows
    The number of lines to skip at the end of the file. If left blank, the default value is 0.
    Note: This option and the number of rows to be imported are mutually exclusive.
  #### Encoding
    The default is automatic identification, which means the tool automatically detects. 
    If the encoding of all CSV/TXT files can be determined,
    Can be specified (optional and input) for efficiency. AI recognition has a certain probability of failure.
    If it fails and reports encoding format related issues, 
    please save it as a utf8 encoding format file or save it as xlsx and re-import it.
  #### Delimiter
    Specify the column delimiter of the csv file, the default is comma,
  #### Lineterminator
    Specify the line separator of the csv file, the default is \n
  #### Chunck Size
    Import large csv/txt files in batches to avoid insufficient memory, such as 100000
  #### Password of Excel
    Enter the password to encrypt excel
  #### Field Mapping
    Specify field matching rules:
    By Name: Match database table fields based on excel header names
    By Index: Match database table fields according to excel header order
    Custom: Match database tables and fields based on custom files. 
    The template is located in "Field Matching Custom Template.xlsx" in the files directory under the tool directory.

### Data Clean Options
  #### Replace the values of these cells with null
    For common excel error cells or a specific value, enter them separated by commas.
    These cell values will be replaced with null. For example: #NA,null,0, if not filled in, it will not be replaced by default.
  #### Replace these characters with the empty string
    Multiple values are separated by commas, for example: ---, ,(, if not filled in, it will not be replaced by default
  #### Trim Cell Values
    Remove the leading and trailing spaces from the cell value, that is, execute the trim function
  #### Skip Blank Lines
    Delete rows with all blank cells
  #### Deduplicate data by these columns
    Multiple columns are separated by commas, for example: col1, col2. Fill in * to remove duplicates in the entire row. 
    If not filled in, no duplicates will be deleted by default.
  #### Fill the blank cells of these columns with the values from the previous row
    Use the data from the previous row to complete the blank cells of the filled columns. Multiple columns are separated by commas,
    for example: col1,col2
  #### Fill blank cells with field default value
    Fill blank cells with field default value
  #### Fill blank cells of numeric type fields with 0
    Fill blank cells of numeric type fields with 0
  #### Use empty string as null
    Use empty string as null
  #### When excel data and table records are duplicated
    When a primary key or unique index exists in a database table and data duplication occurs:
    Ignore excel data based on unique key of database table: Append mode applies
    Update excel table records based on unique key of database table: update mode applies
    Replace database table records based on specified column: Manually specify fields, 
    no need to set unique keys in the database table, and separate multiple columns with commas.
  ### Database Options
  #### Table Naming Rule
    Auto: when there is only one sheet, use the Excel file name as the table name; 
    when there are multiple sheets, use the Excel file name + Sheet name as the table name
    Use Excel file name + Sheet name: Use Excel file name + Sheet name as table name
    Only Use Excel Name: Use only Excel file name as table name
    Only Use Sheet Name: Use only Sheet name as table name
  #### Regularly Extract Table Name
    Use regular expressions to extract the table name from the excel file name. 
    If not filled in, the default is the original excel file name.
  #### Replace the symbols in the table name with _
    Replace all symbols in the table name (colons, quotes, etc.) with underscores_,
    If there are special symbols in the excel name, check this option to avoid import failure.
  #### Add prefix to table name
    Add prefix to table name
  #### Add suffix to table name
    Add suffix to table name
  #### Table Name Case
    Origin: stay as is
    Upper: Use uppercase characters
    Lower: Use lowercase characters
  #### When the generated table names are repeated, regard as
    Different Table
    Same Table
  #### Replace the symbols in the field name with _
    Replace the symbols (colon quotes, etc.) in the field name with underscore_,
    If there are special symbols in the field, check this option to avoid import failure.
  #### Field Name Case
    Origin: stay as is
    Upper: Use uppercase characters
    Lower: Use lowercase characters
  #### Add an auto-increment field when creating a table
    Add a column to the database table when creating the table. 
    This column will store the automatically growing number and serve as the primary key of the table.
  #### Save import time to field
    Save the import time to the filled in column
  #### Save the excel file name (supports regular extraction) to the field
    Save the excel file name to the filled-in column. 
    You can apply a regular expression to the excel file name to extract it and then use it as a column value.
  #### Field Data Type
    All Use Character Types: use varchar/nvarchar as data types
    Automatically Recognize Date and Numeric Types: only valid for xls/xlsx/xlsm/xlsb
  #### When there are extra columns in excel
    Nothing: do nothing
    Ignore Extra Column: only import matching column data
    Add a New Field in the Table: Add a new column to the database table and perform the alter table add column operation.
  #### Automatically extend the field length when it is not long enoug
    Automatically extend the field length when it is not long enoug
  #### Insert Way
    Fast: fast
    Load: fast, suitable for large files and the database is mysql/hive, where hive needs to fill in the server login information in other options
    Bcp: fast, suitable for large files and sql server, the computer needs to have the bcp tool installed (CMD command line input: bcp)
    Sqlldr: fast, suitable for large files and Oracle, requires the computer to have installed the sqlldr tool adapted to the database (CMD command line input: sqlldr)
    Parallel: Fast, 5 connections are enabled for parallel writing by default, suitable for large files
    General: Slower, good for small to medium files, and able to print and skip written lines with errors
  #### Commit Way
    Once Commit: One-time submission after data writing is completed. Failure can be rolled back.
    Batch Commit: Submit every 1000 rows
    Auto Commit: auto-submit

### Other Options
  #### Truncate Logs Before Start
  #### Run Sql Before Starting
    When starting import, run sql in the sql file choosed before
  #### Run Sql After Comleting
    When complete import, run sql in the sql file choosed after
  #### Run Query After Comleting Export to


