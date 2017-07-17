This is a **draft design document** to use a database connection pool in the web server:

## In the DBMS

- Permissions
   - For now skip permissions, privileges, etc. 
   - Let any user connect, read, write, and execute anything
   - Can later apply knowledge from ClassDB with relative ease 

- Create a script `initializeDB.sql`
   - Create the `Gradebook` schema
   - Create server roles `Gradebook_User` (with `NOLOGIN`)
   - Create a user (that is, a server role with `LOGIN`) named `WebApp` (tentative name)
   - Make user `WebApp` a member of `Gradebook_User`

- User management
   - Gradebook users will NOT be server roles; instead they use a proxy "app user" such as `WebApp` to use the DB 
   - Add field `Email` to table `Instructor`: make it unique and permit `NULL` (for now)
   - Create table `User (Email VARCHAR(256) NOT NULL PRIMARY KEY, pwd VARCHAR, IsManager BOOLEAN DEFAULT FALSE)` 
   - `User.pwd` is either a password hash or an encrypted password: see module [pgcrypto](https://www.postgresql.org/docs/9.6/static/pgcrypto.html) or [chpass](https://www.postgresql.org/docs/9.6/static/chkpass.html)
   - There are many, many ways to store passwords and authenticate users, but the scheme outlined here is a start
   - `User.Email` could reference `Instructor.Email`, but that imposes an order of row creation: highly likely user record is created **after** instructor record is created (via `importOpenClose`)
   - `User.IsManager` denotes if user is a manager: an instructor could additionally be a "manager"
   - Many other fields possible in table `User` (CanLogin, LastLogin, etc.), but ignore for now

- Add function getInstructors() to return name and ID of all instructors associated with a section

## In the web server

- Create all DB connections with the user WebApp
- Use a connection pool manager such as [node-pg-pool](https://github.com/brianc/node-pg-pool) to create a pool
   - As much as possible, use the helper method [query](https://github.com/brianc/node-pg-pool/blob/master/README.md) to execute queries: this approach simplifies pool management greatly
- Receive user e-mail address and password from client and authenticate user against a row in the table `User`
   - If authenticated, return value from fields IsManager and InstructorID if user is also an instructor (check email against `Instructor` table: can optimize by using computed field, but later)

- Add REST entry point `/instructor` to return the result of calling the DB function `getInstructors()`

## In the web client
- Create a login screen
   - Accept user e-mail address and password
   - If user is both manager and instructor (a numeric ID is returned), ask which role user wants to play: permit either manager or instructor
- In the main page:
   - If user is instructor (only or user chose instructor role), hide instructor field: use fixed instructor ID in REST calls
   - If user is manager (only or user chose manager role), show an instructor drop down populated with all instructors; use ID of selected instructor in REST calls