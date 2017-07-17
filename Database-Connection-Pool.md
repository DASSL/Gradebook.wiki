This is a starter documentation towards adding a database connection pool to the web server

## In the DBMS

- For now skip permissions, privileges, etc. 
- Let any user connect, read, write, and execute
- Can apply knowledge from ClassDB with relative ease 

- Create a script initializeDB.sql
   - Create the Gradebook schema
   - Create server roles `Gradebook_User` (with NOLOGIN)
   - Create a user (that is, a server role with LOGIN) named `WebApp` (tentative name)
   - Make user `WebApp` member of `Gradebook_User`

- User management
   - Gradebook users will NOT be server roles; instead they use a proxy "app user" such as `WebApp` to use the DB 
   - Create table `GradebookUser (Email VARCHAR(256) NOT NULL PRIMARY KEY, pwd VARCHAR, IsManager BOOLEAN DEFAULT FALSE, IsInstructor BOOLEAN DEFAULT FALSE)` 
   - pwd is either a password hash or an encrypted password: see module [pgcrypto](https://www.postgresql.org/docs/9.6/static/pgcrypto.html) or [chpass](https://www.postgresql.org/docs/9.6/static/chkpass.html)
   - Many other fields possible (CanLogin, LastLogin, etc.), but ignore for now

## In the web server

- Create all DB connections with the user WebApp
- Use a connection pool manager such as [node-pg-pool](https://github.com/brianc/node-pg-pool) to create a pool
   - As much as possible, use the helper method [query](https://github.com/brianc/node-pg-pool/blob/master/README.md) to execute queries: this approach simplifies pool management greatly
