# GraphQL Episodes Query – Rick and Morty API

## Overview

This project explains how to use Apollo Client in a Next.js app to fetch paginated episode data from the Rick and Morty GraphQL API. It walks through the flow from writing a GraphQL query to retrieving and rendering results with simple pagination.

---

## Installation & Setup

1. Install dependencies: Apollo Client and GraphQL.

```bash
npm install @apollo/client graphql
npm install @types/graphql
```

2. Create an Apollo Client instance that points to the Rick and Morty GraphQL endpoint (`https://rickandmortyapi.com/graphql`).
3. Wrap your application with Apollo Provider so components can run GraphQL operations.
4. Ensure your app starts successfully and can make requests to the GraphQL endpoint.

---

## Writing the Query

You will write a GraphQL query that requests the paginated list of episodes. The query accepts a page number and returns:

- Pagination info: total pages, next page number (if any), previous page number (if any), and total item count.
- Episode fields: id, name, air date, and episode code (for example, “S01E01”).

---

## Retrieving the Data

Use Apollo’s `useQuery` hook (or a similar API) to execute the query with a `page` variable. Display:

- A loading state while the request is in progress.
- An error state if the request fails.
- The episode list when data is available.

Add previous and next buttons to change the page number. When the page changes, re-run the query to fetch the new page. Apollo’s in-memory cache will store results and help with fast UI updates.

---

## How It Works

1. Your query and variables (e.g., the current page) are sent to the GraphQL endpoint.
2. The server resolves the request and returns only the fields you asked for.
3. Apollo caches the response in memory, keeping your UI responsive and minimizing redundant network calls.
4. Changing the page variable triggers a fresh request for the new page, and the UI updates automatically with the returned data.

---

## Example Response Structure

The response contains:

- An `info` object with pagination details such as total pages, next page, previous page, and total count.
- A `results` array where each item represents an episode with its id, name, air date, and episode code.

---

## Key Takeaways

- GraphQL lets you request exactly the data you need and nothing more.
- Apollo Client simplifies data fetching, caching, and UI reactivity in Next.js.
- Pagination is straightforward by passing a page number as a variable and re-running the query when it changes.

---

## Troubleshooting

- If you see loading indefinitely, check your endpoint URL and network connectivity.
- If errors appear, inspect the error message and verify that your query fields match the schema.
- If pagination doesn’t change results, confirm you’re updating the page variable and re-running the query.
