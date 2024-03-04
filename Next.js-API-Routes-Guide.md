## Overview 

### This guide will show you how to create and use API routes in a Next.js application. We'll use two examples: reviews and items, which interact with a PostgreSQL database.

## Setting Up the Database Connection

### First, we need to set up our database connection. We're using the pg library for PostgreSQL and the dotenv library to manage environment variables. _**ALL THESE FILES MUST LIVE INSIDE YOUR "pages" FOLDER UNDER A SUBFOLDER "api" (see example project structure below)**_
<img width="184" alt="Screenshot 2024-03-04 at 10 14 30 AM" src="https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/208d9a2a-cbee-4526-8b44-63e50d40fe8e">

### Create a file named _db.js_ in your db directory:
### This database file will be the tool from which all queries will be made and passed to the client

```
// This line imports the config function from the dotenv library. 
// The config function is used to load the environment variables from the .env file into the process.env object 
// making them accessible throughout the application
import { config } from 'dotenv';

// Load environment variables from .env file
import { Pool } from 'pg';
config();

// Create a new pool here using the connection string in your _.env_ file 
const pool = new Pool({
    connectionString: process.env.DATABASE_URL,
    ssl: {
        rejectUnauthorized: false,
    }
});

// This function is used to execute queries on the database.
export async function query(sql, params = []) {
    // The pool will automatically create new clients for each query and release them after the query is executed.
    const client = await pool.connect();

    try {
        console.log('Connected to database'); 
        // The first parameter is the SQL query, and the second parameter is an array of parameters to be used in the query.
        const res = await client.query(sql, params);
        // The result of the query is returned to the caller.
        return res.rows;
    }
    catch (err) {
        console.error(err);
    }
    // finally block is important to release the client from the pool so that it does not exhaust the resources of postgres. 
    finally {
        client.release();
    }
}
```
## Reviews Route
### Create a file named review.js in your _pages/api_ directory:

```
\\// This line imports the query function from the db.js file located in the db directory. 
// The query function is used to execute SQL queries against the database. 
// By importing it, we can use this function in our API route to interact with the database
import { query } from '../../db/db.js';

// This is the API route to fetch all reviews from the database.
export default async function handler(req, res) {
    try {
        // Use the query function to fetch all reviews from the database.
        const result = await query('SELECT * FROM reviews');
        // Return the result of the query as a JSON response.
        res.status(200).json(result);
    } catch (error) {
        // If there is an error, log it and return an error response.
        console.error('Error fetching reviews:', error);
        res.status(500).json({ message: `Error fetching reviews: ${error}` });
    }
}
```
## Using the API Routes
### You can now use these API routes in your Next.js application or test them using a tool like Postman or cURL. For example, to fetch item:
![Screenshot 2024-03-04 at 11 06 05 AM](https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/b77536b9-258f-4fc7-88ca-8998d8a1be9c)
![Screenshot 2024-03-04 at 11 11 33 AM](https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/62426ae5-316c-415d-b37d-c1c034f212d8)


### fetch reviews
![Screenshot 2024-03-04 at 11 15 09 AM](https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/680e90c8-2d70-4d4f-a710-a1df848044a4)
![Screenshot 2024-03-04 at 11 15 16 AM](https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/075022d9-eb32-42de-8c80-20879fc9eb15)

### If you dont hit the DB ensure your files are inside its correct directory i.e, pages > api > files (item.js and reviews.js)
<img width="173" alt="Screenshot 2024-03-04 at 11 16 59 AM" src="https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/dfbd2e9c-cd79-46e8-8e4a-790d0672cabf">

