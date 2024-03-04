## Overview 

### This guide will show you how to create and use API routes in a Next.js application. We'll use two examples: reviews and items, which interact with a PostgreSQL database.

## Setting Up the Database Connection

### First, we need to set up our database connection. We're using the pg library for PostgreSQL and the dotenv library to manage environment variables. _**ALL THESE FILES MUST LIVE INSIDE YOUR "pages" FOLDER UNDER A SUBFOLDER "api" (see example project structure below)**_
<img width="184" alt="Screenshot 2024-03-04 at 10 14 30 AM" src="https://github.com/Control-Alt-Defeat-MCSP2312/disney-clone/assets/44214154/208d9a2a-cbee-4526-8b44-63e50d40fe8e">

### Create a file named db.js in your db directory:
### This database file will be the tool from which all queries will be made and passed to the client

```
// This file is used to connect to the database and execute queries.
import { config } from 'dotenv';

// Load environment variables from .env file
import { Pool } from 'pg';
config();

// Create a new pool here using the connection string above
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
### Create a file named review.js in your pages/api directory:




