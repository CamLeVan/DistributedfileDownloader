# Distributed File Downloader

A distributed file download application in Java built with Maven, enabling parallel chunk downloads from multiple servers, file reassembly, and integrity verification via hashing.

## Key Objectives
- **Parallel Speedup:** Download different file chunks concurrently across multiple servers to utilize aggregate bandwidth.
- **Data Integrity:** Verify that the reassembled file matches the original file using cryptographic/hash checksums.
- **Networking & Concurrency Practice:** Apply TCP sockets, multithreading, and distributed client–server coordination.

## Project Structure
- `pom.xml` — Maven build and dependency configuration
- `src/` — Java source code for client coordination, multi-server chunk transfer, merging, and verification
