# Keep-Alive
The Keep-Alive header is used in conjunction with the Connection: keep-alive header to enable persistent connections (or HTTP keep-alive), a mechanism that allows a single TCP connection to remain open for multiple HTTP requests and responses. This significantly improves performance by reducing the overhead of establishing a new connection (which involves DNS lookups, TCP handshakes, and SSL/TLS negotiations) for every single resource requested by a client.

## How It Works

**HTTP/1.0**: Connections were closed by default after each request. Clients could opt-in to persistence by sending Connection: keep-alive in their request. If the server agreed, it would include the same header in its response, and the connection would remain open.

**HTTP/1.1**: Persistent connections became the default behavior. The Connection: keep-alive header is technically deprecated in HTTP/1.1, as persistence is assumed unless Connection: close is specified. However, for backward compatibility with older servers or proxies, many browsers still send Connection: keep-alive in their requests.
HTTP/2 and HTTP/3: These protocols handle connection management differently and prohibit the use of the Connection and Keep-Alive headers.

## The Keep-Alive Header Directives

The Keep-Alive general header (when used with Connection: keep-alive) allows the sender to specify how the open connection should be managed. It can contain two parameters:

**timeout**: An integer indicating the minimum amount of time (in seconds) the host will allow an idle connection to remain open before closing it. A connection is considered idle if no data is sent or received.

**max**: The maximum number of requests that can be sent over a single connection before it is closed.

## Example:

```http request
Connection: keep-alive
Keep-Alive: timeout=5, max=100
```

This tells the client or server to keep the connection open for an additional 5 seconds of inactivity, or until 100 requests have been sent over it.

## Benefits

**Reduced Latency**: Eliminates the need for the costly TCP and SSL/TLS handshakes for subsequent requests, leading to faster page load times.

**Lower Resource Usage**: Decreases the CPU and memory usage on the server by handling multiple requests within a single process or thread, rather than creating new ones for each request.

**Efficient Network Use**: Conserves network resources and reduces network congestion by using fewer total connections.