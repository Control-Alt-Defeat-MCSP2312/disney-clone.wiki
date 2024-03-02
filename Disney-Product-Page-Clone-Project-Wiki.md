# Disney Product Page Clone Project Wiki

## Overview

* Introduction: Brief description of the project and its goals.
* Team Structure: Overview of team members and their roles.

[Link]

## Technologies Used

* **Frontend Framework:** React
* **Backend Framework:** Express
* **Database:** PostgreSQL

[Link]

## Development Process

## Deployment Details

For the deployment of our database, we utilized [Render](https://render.com/), a platform that simplifies the deployment process.

### Establishing a connection with the database using a API in Next.js
1: npm install dependencies if you haven't already.
2: DATABASE_URL variable using the external connection string should be placed in .env file.
3: Inside of db/db.js, modify the following code as needed for pg pool creation
```JavaScript
import { config } from 'dotenv';
import { Pool } from 'pg';
config();

const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: {
        rejectUnauthorized: false,
    }
});

export async function query(sql, params = []) {
    const client = await pool.connect();

    try {
        console.log('Connected to postgres database');
        const res = await client.query(sql, params);
        return res.rows;
    } catch (err) {
        console.error(err);
    } finally {
        // finally block is important to release the client from the pool so that it does not exhaust the resources of postgres. 
        client.release();
    }
}
```
4: Inside of pages/api you will find routes destructuring the {query} function from db.js for api needs. View this code from item.js for example:
```JavaScript
import { query } from '../../db/db.js';

export default async function handler(req, res) {
    const result = await query('SELECT * FROM item');
    res.json(result);
}
```
5: Finally run npm run dev and navigate to /api/{routename} to test db connection.

* Description of the development process (e.g., Agile, Scrum).
* Tools used for development (e.g., Postman, FetchAPI).
* Coding conventions and style guide.
* Version control practices.

[Details]

## Documentation

Links to relevant documentation (e.g., API documentation, design mockups).

[Link]

## Resources

Helpful resources for team members (e.g., tutorials, articles).

[Link]

## Communication

Communication channels used by the team (e.g., Slack, email).

[Link]

Troubleshooting
Common issues and solutions encountered during development.
[Details]

## Contributing

Guidelines for contributing to the project (e.g., code review process).

[Link]

***

## Overview Details

* Detailed project description.
* Timeline and milestones.
* Disney product page being cloned.

## Technologies Used Details

* Detailed list of technologies used.
* Role of each technology in the project.

## Development Process Details

* Detailed description of the development process.
* Tools and practices used in development.
* Coding conventions and style guide.
* Version control practices.

## Documentation Details

* Links to API documentation.
* Links to design mockups.

## Resources Details

* Additional resources for team members.

## Communication Details

* Details of communication channels used by the team.

## Troubleshooting Details

* Common issues and solutions.

## Contributing Details

* Detailed guidelines for contributing to the project.