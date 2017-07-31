## Database

- [ ] Add function `getInstructors()` to return a list of instructors: return name (last, first middle) and ID
- [ ] Fix known issues in `getInstucrorInfo.sql`
- [ ] Make `humanizeStudentData.sql` usable: does not have to be perfect
- [ ] Add `Email` field to `Instructor` table: mark `UNIQUE`; permit `NULL`
- [ ] Add function `getInstructor(email)` to return details of instructor with given address

## Web server

- [ ] Change urls `year`, `season`, etc. to plural number
- [ ] Add url `instructors` to call DB function `getInstructors`
- [ ] Add url `login` to receive instructor email address and a pwd, looks up the DB, and returns instructor id
   - This url will in future change to perform authentication, etc.

## Web client

- [ ] Change login to use instructor e-mail address
- [ ] Use