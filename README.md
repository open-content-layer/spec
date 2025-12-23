## HTTP-SXP (Stateful Transfer Extension Protocol)

### The Problem

HTTP is fundamentally a **stateless, document-retrieval protocol**. While it has powered the web for decades, it introduces significant friction for modern, data-intensive applications:

* **Identity Gap:** Identity is handled at the application layer, leading to inconsistent implementations and security fragmentation.
* **Unbounded Data:** Handling terabyte-scale uploads requires manual management of timeouts, buffers, and memory.
* **Stateless Resumability:** There is no native, cross-platform standard for resuming interrupted uploads without custom logic.
* **Integrity Blindness:** Standard HTTP does not guarantee end-to-end data integrity at the protocol layer, often leading to silent corruption in massive transfers.

### The Solution: HTTP-SXP

**HTTP-SXP** is a cryptographic, session-oriented overlay that runs on top of standard HTTP. It bridges the gap between the ephemeral nature of HTTP and the requirements of stateful distributed systems. By treating every transfer as a verified, tracked session, SXP enables:

* **Cryptographic Identity:** Every data fragment is signed via **Ed25519** and verified against a session-bound public key.
* **Infinite Scalability:** Data is transferred in standardized chunks, allowing for transfers of arbitrary size (petabytes) without triggering middleware timeouts or OOM (Out of Memory) errors.
* **Native Resumability:** A built-in "Sync" mechanism allows clients to query the server-side reassembly buffer and resume exactly where they left off using bitfield maps.
* **Deterministic Integrity:** Uses **RFC 8785 (JCS)** for JSON canonicalization and **Merkle Trees** (for files) or **Hash Chaining** (for streams) to ensure every byte is exactly as the sender intended.

### Key Features

* **JSON-First:** Designed for modern APIs; even the protocol control signals are valid, signed JSON.
* **Observability-Driven:** Path-based parameterization (`/sxp/{sid}/{cid}`) allows SREs to monitor transfer health using standard infrastructure logs.
* **Transport Agnostic:** Runs over HTTP/1.1, HTTP/2, or HTTP/3 without modification to the underlying network stack.

---

[Read the full specification here.](./versions/v0.0.1/spec.md)