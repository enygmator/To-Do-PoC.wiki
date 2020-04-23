# SQLite DataBase Management (SQLiteDBMS.py)

In this document ToDo Database will be referred to as TDDB

[This site](https://www.tutorialspoint.com/sqlite/sqlite_python.htm) has almost all information on uasge of SQLite in Python.

We have implemented the following code:
1. 


> Download the [SQLite DataBase browser](https://github.com/sqlitebrowser/sqlitebrowser/releases/download/v3.11.0-beta3/DB.Browser.for.SQLite-3.11.0-beta3-win64.msi) to the todo database file. Database files are named (*.db)

IMPORTANT:
1. Every time there is a change to the values assigned to a todo, the database structure will change. So we will be using the first column of the database to check for version number of the database and open it only if it is the latest version and we must also change the TDDB default template `ToDo.db` to reflect our code.