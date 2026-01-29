Why both CR and LF are used for new line in HTTP headers?
---
HTTP headers use both a carriage return (\\r) and a line feed (\\n) sequence, known as CRLF, because of a legacy from the early days of computing and typewriters, and it is explicitly required by the official protocol specification.

# Historical Rationale

The use of both characters stems from the mechanics of old teleprinters and typewriters:
Carriage Return (CR, \\r, ASCII 13): This command moved the printing carriage back to the beginning of the current line (the left margin).

Line Feed (LF, \\n, ASCII 10): This command advanced the paper down one line, without moving the carriage horizontally.

To start a new line at the left margin, both operations were necessary. The CR was typically sent first to allow time for the mechanical carriage to return while the LF was processing. This established the \\r\\n sequence as the standard end-of-line marker in many early systems and protocols.

# Standardization in HTTP

When network protocols like HTTP (and others such as SMTP and POP3) were being developed, they adopted the existing, well-established \\r\\n sequence as the universal standard for separating lines in plain-text messages.

**Protocol Specification**: RFC 2616 (and its successor, RFC 7230) explicitly defines the sequence CRLF as the authoritative end-of-line marker for all protocol elements, including the start-line and header fields.

**Interoperability**: Following the standard ensures that all different types of systems (which might otherwise use only \\n like Unix/Linux, or historically only \\r like classic Mac OS) can correctly interpret the message format, preventing miscommunication and parsing errors.

**Header/Body Separation**: An empty line, consisting of a second consecutive CRLF (\\r\\n\\r\\n), is used to signal the end of the header section and the beginning of the message body.

While modern applications often tolerate a single line feed (\\n) when parsing incoming headers (a "tolerance provision" in the RFCs to accommodate non-conforming implementations), the official standard still requires the use of \\r\\n when generating HTTP messages.