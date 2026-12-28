# The path of a web request

```mermaid
sequenceDiagram
  participant B as My browser
  participant D as DNS server
  participant S as Web server
  B->>D: 1. What is the IP address of example.com? (UDP 53)
  D-->>B: 2. Provides the IP address of example.com
  B->>S: 3. Establishes an TCP connection
  B->>S: 4. Start TLS handshake 
  S->>B: 5. Completes TLS handshake and establishes an secure connection
  B->>S: 5. Send HTTP request for the web page
  S->>B: 6. Process request and send HTTP respone
  B-->>B: 7. Display the received web page
```
