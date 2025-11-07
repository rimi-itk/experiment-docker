```shell name=start
docker compose pull --ignore-buildable
docker compose up --detach --build
```

---

1. <https://hub.docker.com/r/microsoft/mssql-server/>
2. <https://github.com/microsoft/mssql-docker/tree/master/linux/preview/examples/mssql-customize>

```shell name=test-sql-query
# -C is important here! (https://learn.microsoft.com/en-us/answers/questions/1320162/how-to-fix-error-microsoft-odbc-driver-18-for-sql)
docker compose exec db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P HatOgBriller87 -C  -Q "SELECT name, database_id, create_date FROM sys.databases;"
docker compose exec db /opt/mssql-tools18/bin/sqlcmd -S localhost -U sa -P HatOgBriller87 -C  -Q "USE hests; SELECT * FROM stuff"
```

```sql
CREATE DATABASE mytest;
GO

USE mytest;

CREATE TABLE stuff (id INT PRIMARY KEY IDENTITY (1, 1), title VARCHAR (255) NOT NULL);
GO

SELECT * FROM stuff;
```

```sql
# SHOW TABLES
SELECT name, database_id, create_date FROM sys.databases;
GO
```
