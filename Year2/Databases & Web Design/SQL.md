	Structured Query Language
## PostgreSQL
	Database Management System
#### PSQL CLI Commands
- **\du**: List all database roles/users and their attributes
- **\c \<database> \<user>**: Connect to a specific database as a specified role
- **\d \<table>**: Inspect a table's structure, column types and constraints
- **\dv**: List all created views in the current database
### DB Administration
#### Creating roles/users
`CREATE ROLE testuser NOINHERIT LOGIN PASSWORD 'password';`
#### Creating Databases
```SQL
CREATE DATABASE room_booking
	WITH OWNER = cs_staff
	ENCODING = 'UTF8'
	CONNECTION LIMIT = -1;
```
#### Privilege Management
- **Granting permissions:**
	`GRANT SELECT ON public.todo_item TO testuser;`
- **Revoking permissions:**
	`REVOKE SELECT ON public.todo_item FROM testuser;`
- **Schema permissions:**
	`GRANT CREATE ON SCHEMA public TO cs_staff;`

