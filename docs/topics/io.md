# Java I/O

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>

## 1. What is a Java I/O stream?

A stream models sequential byte or character data. Byte streams transfer raw binary data; character streams handle text encoding and decoding.

## 2. What is `InputStream` versus `Reader`?

`InputStream` reads bytes. `Reader` reads characters and performs text decoding.

## 3. Why should you use try-with-resources?

It closes files, sockets, and database resources reliably and records suppressed close exceptions.

## 4. What is serialization?

Serialization converts object state into bytes or another representation. Java object serialization is less suitable for public APIs than explicit formats such as JSON or Protocol Buffers due to compatibility and security concerns.

## 5. What is the difference between `File` and `Path`?

`File` is an older abstract file-system API. `Path` is the modern API used with `Files` and `FileSystem` for portable path operations.

## 6. How do you read text efficiently?

Use `Files.readString()` for small files or `Files.lines()`/`BufferedReader` for streaming large files. Avoid loading huge files entirely into memory.

## 7. What is NIO.2?

NIO.2 provides `Path`, `Files`, file attributes, directory streams, channels, and asynchronous or non-blocking operations.

## 8. What should you consider for network I/O?

Set connect and read timeouts, manage backpressure, handle partial reads, close resources, and avoid blocking a constrained event loop.

**Follow-up:** How would you process a 10 GB CSV file while keeping memory bounded?

<div align="right"><a href="../topic-index.md">⬅️ Back to Index</a></div>
