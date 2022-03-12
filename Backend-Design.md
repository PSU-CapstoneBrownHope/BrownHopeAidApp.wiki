# Backend Design

- What are the spec roles of this unit? -> list of responsibilities
  - Provide user authentication
  - Send users email notifications to:
    - Reset a user's password
    - Verify user identity during sign-up
    - Notify users about changes to application status or contact info
  - Get data from AirTable database
  - Update data in the AirTable database
  - Establish routing API for:
    - Logging users in and out
    - Serve application for aid status info
    - Serve user info
    - Update update user info

- How does this unit interact with the rest of the project?
  - Frontend
  - Database

- Code snippet example of interactions with external components:

- What technology are we using to implement the backend?

User authentication via [Passport](https://www.passportjs.org/)

Database access via [AirTable Javascript Client](https://github.com/Airtable/airtable.js)

HTTPS server implemented with [Express](https://expressjs.com/)

Password hashing implemented with [bcrypt](https://www.npmjs.com/package/bcrypt)

[dotenv](https://www.npmjs.com/package/dotenv) for importing environmental variables

Notes:

[Example of caching proxy with AirTable and NodeJS](https://itnext.io/how-we-serve-millions-of-pageviews-using-a-nodejs-airtable-proxy-fdb4ec693720) 
[Another example](https://github.com/daniloc/airtable-api-proxy)
