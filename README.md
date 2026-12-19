# Unit 1: Client-Server Architecture

## Client-Server Architecture Diagram

```mermaid
flowchart LR
    C[Client / Web Browser] -- "1. HTTP Request (URL)" --> S[Web Server]
    S -- "2. Fetch Data" --> DB[(Database)]
    DB -- "3. Return Data" --> S
    S -- "4. HTTP Response (HTML, CSS, JS)" --> C
```

## Explanation

Client-Server Architecture is the basic model behind how the World Wide Web works. It divides tasks between two main parts:

1. **Client (Frontend):**
   - The user's device or web browser (like Chrome, Edge, or Firefox).
   - It sends a request to the server when you type a URL or click a link.
   - Once it receives the response, it displays the webpage to the user.

2. **Server (Backend):**
   - A powerful computer that stores website files (HTML, CSS, JS, images) and handles requests.
   - It listens for incoming requests, processes them, fetches any needed data from the database, and sends back a response.

3. **Database (Optional Storage):**
   - Stores structured data like user accounts, posts, or product details.
   - The server queries the database whenever dynamic data is needed.

## How a Request Works (Step-by-Step)

1. **User enters a URL** in the browser (for example, `https://example.com`).
2. **DNS Lookup** converts the domain name into the server's IP address.
3. **HTTP Request** is sent from the client to the server asking for a webpage or data.
4. **Server Processing** checks the request and fetches data from the database if required.
5. **HTTP Response** is sent back to the client with a status code (like `200 OK` or `404 Not Found`) and the webpage files.
6. **Rendering** happens in the browser, turning the HTML, CSS, and JavaScript into the visual page you see.
