# Database Design

- What are the spec roles of this unit? -> list of responsibilities
  - Store the user contact and authentication info
  - Act as a read only proxy for Brown Hope's applicant data
  - Store updated user data for Brown Hope
  - Potentially store human-readable passphrases

- How does this unit interact with the rest of the project?
  - Backend
  - Brown Hope org

- Schema design details:
  - Tables:
    - Form responses
    - User auth
    - User contact info (with most recent update timestamp)
    - User passphrases
  - Database should store on redirect:
    - Record ID
    - Associated human-readable passphrase
  - Rate limit issues:
    - 5 request per second and possibly 1 table per request
    - Testing required:
      - Reliability write/read/assert
      - Load
    - Possible solution: caching proxy

- What technology are we using to implement the database?

[Airtable](www.airtable.com) as a database tech

Database access via [AirTable Javascript Client](https://github.com/Airtable/airtable.js)

![DatabaseSchema.png](images/DatabaseSchema.png)