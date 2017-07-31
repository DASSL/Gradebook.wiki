This is a **draft design document** to maintain sessions in the web server:

## Criteria

- Ideally, do not want to use client-side cookies, but ok to use them in the initial implementation
   - Not using cookies means a "session ID" needs to be sent back and forth in each interaction, but that is OK
   - Session IDs can make book-marking difficult in browsers, but we don't expect many pages in Gradebook

- Want the simplest server-side solution that is effective and maintainable
   - Reuse a solution that exists: see [express-session](https://github.com/expressjs/session)
   - OK to start with memory-based storage, but graduate to persistent storage
   - If using a DB to store, consider the simplest DB with a small footprint
   - If using Postgres DB, consider something like [connect-pg-simple](https://www.npmjs.com/package/connect-pg-simple)