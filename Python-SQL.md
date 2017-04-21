## MySQL

* Use 


## MS SQL

* Microsoft SQL Server - install this
* Check in `Control Panel` -> `Data Sources(x64)` -> `System DSN` -> Create an OBDC
* 

```python


conn.execute("INSERT INTO table (col1, col2) VALUES(?, ?)", (1, 2))
conn.commit() # This commits the changes to the SQL Server - otherwise it will revert your changes
```

