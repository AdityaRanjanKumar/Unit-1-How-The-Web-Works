# Unit 1: Client-Server Architecture

## Client-Server Architecture Diagram

```mermaid
flowchart LR
    C[Client / Web Browser] -- "1. HTTP Request (URL)" --> S[Web Server]
    S -- "2. Fetch Data" --> DB[(Database)]
    DB -- "3. Return Data" --> S
    S -- "4. HTTP Response (HTML, CSS, JS)" --> C
