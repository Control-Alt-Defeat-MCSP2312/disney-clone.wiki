# Disney Product Page Clone Project Wiki

## Overview

* Introduction: Brief description of the project and its goals.
* Team Structure: Overview of team members and their roles.

[Link]

## Technologies Used

* **Frontend Framework:** React
* **Backend Framework:** Next JS
* **Database:** PostgreSQL

[Link]
## Why we chose Next.JS vs Express.Js
Next.js offers a powerful and feature-rich framework for building modern web applications, with a focus on performance, developer experience, and scalability. While Express is a great choice for building server-side applications and APIs, Next.js provides additional benefits that make it particularly well-suited for building dynamic, SEO-friendly web applications and websites.
 
Here are a few reasons why using Next.js can be advantageous compared to using Express:
* Built-in Server-Side Rendering (SSR) and Static Site Generation (SSG): Next.js provides built-in support for Server-Side Rendering and Static Site Generation, which can greatly improve performance, SEO, and user experience compared to traditional client-side rendering approaches used with Express.
* File-based Routing: Next.js offers a simple and intuitive file-based routing system, where each file in the pages directory corresponds to a route in the application. This eliminates the need for manual route configuration, making development more efficient and reducing boilerplate code.
* Automatic Code Splitting: Next.js automatically splits code into smaller chunks, loading only the necessary JavaScript for each page. This can result in faster initial page loads and better performance, especially for larger applications.
* API Routes: Next.js provides an easy way to create API routes alongside your pages, allowing you to build API endpoints directly within your Next.js application without needing a separate server setup. This simplifies development and deployment, making it easier to build full-stack applications.

## Development Process

* Description of the development process (e.g., Agile, Scrum).
* Tools used for development (e.g., Postman, FetchAPI).
* Coding conventions and style guide.
### Filing/Naming Conventions for Components and Routes in Next.js

API Endpoints:
API endpoint files are located within the 'pages/api' directory, located within the root directory. These files should be named in the way that they will be used when listed at the end of a URL when using the Fetch API. 

For example, an endpoint that retrieves all items from an Items database table could be named 'item.js'. When using the Fetch API in a local environment, the URL would be 'http://localhost:3000/api/item.

* Version control practices.

## Deployment Details

For the deployment of our database, we utilized [Render](https://render.com/), a platform that simplifies the deployment process.

### Establishing a connection with the database using a API in Next.js
* npm install dependencies if you haven't already.
* DATABASE_URL variable using the external connection string should be placed in .env file.
* Inside of db/db.js, modify the following code as needed for pg pool creation.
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
* Inside of pages/api you will find routes destructuring the {query} function from db.js for api needs. View this code from item.js for example:
```JavaScript
import { query } from '../../db/db.js';

export default async function handler(req, res) {
    const result = await query('SELECT * FROM item');
    res.json(result);
}
```
* Finally run npm run dev and navigate to /api/{routename} to test db connection.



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