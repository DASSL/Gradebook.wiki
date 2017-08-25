This page lists the goals and tasks for Milestone M1. Tasks completed in this milestone contribute to release/version `0.1.0`.

The tasks are designed to make it easier to implement session management, connection pooling, and multi-tenancy in future milestones.

## Database

- [x] Add `Email` field to `Instructor` table: mark `UNIQUE`; permit `NULL` -- **Murthy**
- [x] Develop an update script to set email address of some instructors (for demo purpose) in the Spring 2017 OpenClose CSV file (some CS, at least a couple non-CS) -- **Murthy**
- [x] Add function `getInstructor(email)` to return details of the instructor matching the given email: return all fields in the table (except email) -- **Murthy**
- [x] Fix known issues in `getInstructorInfo.sql` -- **Murthy**
- [x] Rename functions `getYears`, `getSeasons`, _etc_. to `getInstructorYears`, `getInstructorSeasons`, _etc_. -- **Murthy**
- [x] Fix known issues in `humanizeStudentData.sql`: does not have to be perfect -- **Murthy**
- [x] Create a script `initializeDB.sql` or `initializeDB.psql` -- **Murthy**
   - Create the `Gradebook` schema
   - Create table schemas
   - Populate reference data: for example, `Season`
   - Create a DB user `GB_WebApp` -- **Pending**

## Database Import

- [ ] Verify/fix OpenClose import procedure -- **Rollo**
   - See Issues [13](https://github.com/DASSL/Gradebook/issues/13) and [37](https://github.com/DASSL/Gradebook/issues/37) 
- [x] Verify/fix roster import procedure -- **Murthy**
- [x] Add sample attendance data, and the script to import the sample, to directory `/tests/data/attendance/` -- **Figueroa**
- [x] Verify/fix attendance import procedure -- **Figueroa**

## Web server
- [x] Change urls `year`, `season`, _etc_. to plural: `years`, `seasons`, _etc_.  --**Rollo**
- [x] All urls which interact with the DB will continue to receive db connection params: host, port, db name, db user, db user's pwd --**Rollo**
- [x] Respond to url `/login`: receives instructor email address; returns result of executing the DB function `getInstructor(email)` as a JSON object --**Rollo**
   - Return a response such as `login error` and an appropriate return code if email lookup fails 
- [ ] Associate a tool-tip with each Attendance cell so that hovering over a cell says what the cell content means: `X` means `Excused`, `E` means `Explained`, and so on. See the sample Gradebook xlsx file for a legend of the codes. --**Rollo**
   - Actually, use a `SELECT` query over the table `AttendanceStatus` to get the translations
- [ ] It will be nice if columns in the Attendance table have a thin left border in cells directly under the Month name: the borders create a visual separation between entries in each month --**Rollo**
- [ ] Add a simple README describing what needs to be installed to run the server --**Rollo**
  - No need to describe how to install node.js; just ask to install `node.js` and link
  - List the modules that need to be installed with links
  - List the exact `npm install...` commands to execute

## Web client

- [x] Set default database name to `Gradebook` -- **Figueroa**
- [x] Change label `Username` to `DB Username` -- **Figueroa**
- [x] Set default DB user name to `GB_WebApp` -- **Figueroa**
- [x] Change login to accept instructor e-mail and a password: together called _login fields_ -- **Figueroa**
   - Password will be used as DB password for the DB username
   - Instructor e-mail will be used to assert instructor exists
- [x] When `Login` button is activated, invoke the server url `/login` and pass the e-mail address -- **Figueroa**
   - All interactions with the server, which will in turn require the server to interact with the DB, will continue to send all _DB fields_ (host, port, DB, DB username)
- [ ] It will be nice if the DB fields are not always visible -- **Figueroa** - Pending [Pull Request 57](https://github.com/DASSL/Gradebook/pull/57)
   - Those fields (will) have defaults anyway
   - Maybe a `+`, `more`, `>>` or other such text next to the pwd field can cause those fields to be shown
- [ ] It will be nice if only relevant fields are displayed at any time -- **Figueroa** - Pending [Pull Request 57](https://github.com/DASSL/Gradebook/pull/57)
   - [x] Initially show only login fields
   - [x] After login, hide login fields and show `Year`,  `Season` and other _filter fields_
   - There is the issue of whether the filter fields should be same for all data tabs or one per tab, but we don't have to decide that now
   - It is possible to split the current index.html into two pages, but that is easier after server sessions are added
- [X] It will be nice if the instructor name is shown in the banner after successful login -- **Figueroa**
- [ ] It will be nice if the attendance code `P` can be selectively blanked out at user's discretion -- **Figueroa** - Pending [Pull Request 57](https://github.com/DASSL/Gradebook/pull/57)
   - Perhaps it is better to do this on the server where the table is constructed, but that would require a round-trip just to show/not the cell content
   - Perhaps for M1 we could just not show `P` but still show the too-tip `Present` in such a cell: this could be done either on the server (less development effort as of now) or on the client
   - I feel we will eventually want do this on the client with CSS
- [x] Add a tab `Roster` as the first tab and a tab `About` as the last tab -- **Figueroa**
   - The `Roster` tab does not have to show anything yet
   - The `About` tab could probably instead be a link somewhere in the banner, but a tab is good start. We should show appropriate text (perhaps something derived from the README) when the tab is selected. This tab should be enabled always.
- [ ] Check all error messages and update them where necessary to give correct information about the cause of an error, without compromising system security. -- **Figueroa** - Pending [Pull Request 57](https://github.com/DASSL/Gradebook/pull/57)
   - The error messages should also avoid using JavaScript's `alert()` facility, since its behavior is not predictable and usually does not fit in with the rest of the web page.

## Documentation
- [x] README: does not have to be elaborate -- **Murthy**
- [x] License -- **Murthy**