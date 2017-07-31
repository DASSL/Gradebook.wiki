This page lists the goals for Milestone M1. Milestone M1 will cause a release version `0.1.0`.

## Database

- [ ] Add `Email` field to `Instructor` table: mark `UNIQUE`; permit `NULL`
- [ ] Develop an update script to set email address of some instructors (for demo purpose) 
- [ ] Add function `getInstructor(email)` to return details of the instructor matching the given email: return all fields in the table
- [ ] Fix known issues in `getInstucrorInfo.sql`
- [ ] Make `humanizeStudentData.sql` usable: does not have to be perfect
- [ ] Create a script `initializeDB.sql` or `initializeDB.psql` 
   - Create the `Gradebook` schema
   - Create table schemas
   - Populate reference data: for example, _Season_
   - Create a DB user `GB_WebApp`

## Web server
- [ ] Create DB connections only as user `GB_WebApp`: use a fixed pwd; ignore any password received from client
- [ ] Change urls `year`, `season`, _etc_. to plural: `years`, `seasons`, _etc_.
- [ ] respond to url `/login`: receives instructor email address and a pwd; returns result of executing the DB function `getInstructor(email)`
   - Return a response such as `login error` if email lookup fails 
   - Ignore pwd received: this url will in future change to perform authentication, etc.

## Web client

- [ ] Change login to accept instructor e-mail address
   - Collect and transmit a password: the server won't use pwd, but UI should still collect it
- [ ] Remove DB user name from login
- [ ] Set default database name to `Gradebook`
- [ ] It will be nice if the row of fields with host, port, and DB is not automatically/always visible
   - All those fields (will) have defaults
   - Maybe a `+`, `more`, `>>` or other such text next to the pwd field can cause those fields to be shown
- [ ] It will be nice if only relevant fields are displayed at any time
   - Initially show only login-related fields
   - After login, hide login-related fields and show `Year`,  `Season` and other _filter fields_
   - There is the issue of whether the filter fields should be same for all data tabs or one per tab, but we don't have to decide that now
   - It is possible to split the current index.html into two pages, but that is easier after server sessions are added
- It will be nice if the instructor name is shown in the banner after successful login
