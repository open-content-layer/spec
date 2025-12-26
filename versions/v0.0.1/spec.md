### **HTTP-SXP: Stateful Transfer Extension Protocol (v0.0.1-Core)**

**HTTP-SXP** is an application-layer sub-protocol designed to run over HTTP/1.1, 2, or 3. It provides a stateful, cryptographic, and session-oriented framework for unbounded, verifiable JSON data transfers.

---

**1. Discovery & Handshake**

Before data transfer, the client probes the endpoint for capability and cryptographic constraints.

**Method:** OPTIONS /sxp/handshake

**Server Response:**

```json
{  
  "sxp_version": "1.0",  
  "c14n": "RFC8785",  
  "hash_algo": "SHA256",  
  "auth": "ED25519",  
  "max_chunk_bytes": 10485760  
}
```

---

**2. Session & Identity**

Identity is verified via Ed25519 signatures. A session must be established before any data chunks are transmitted.

**Establishment (POST /sxp/session):**

* **Option A (Ephemeral):** Client provides client_pubkey.  
* **Option B (Pre-shared):** Client provides identity_id (fingerprint).

**Session Object (Server Response):**

```json
{  
  "sid": "uuid-v4-session-id",  
  "expires_at": 1735000000
}
```

---

**3. Unified Request Envelope**

Every interaction (Manifest, Chunk, Sync) uses a standardized JSON envelope. All data objects must be **Canonicalized (RFC 8785)** before hashing and signing.

```json
{  
  "meta": {  
    "type": "init | chunk | sync | commit",  
    "sid": "uuid-session-id",  
    "cid": 0,  
    "sig": "ed25519-signature-of-canonical-data",  
    "h": "sha256-hash-of-canonical-data"  
  },  
  "data": { }  
}
```

---

**4. Transfer Modes**

#### **Mode 1: Resumable (Manifest-Driven)**

Used for finite data (up to terabytes). Requires a type: init manifest first.

* **Integrity:** Simple manifest
* **Resumability:** Supported via state caching.  
* **Ordering:** Non-linear (Out-of-order chunks permitted).

Manifest Payload Example:

```json
{  
  "total_chunks": number,  
  "aggregate_hash": "full_hash",  
  "chunks": [  
	{ "cid": 0, "hash": "sha256-hash-of-chunk-0" },  
	{ "cid": 1, "hash": "sha256-hash-of-chunk-1" }  
  ]
}
```

Pushed as part of envelope with `meta.type` = "init" in `data`.

#### **Mode 2: Streaming (Chain-Driven)**

Used for unbounded or live-generated JSON.

* **Integrity:** Hash Chaining ($H\_n \= \\text{SHA256}(Payload\_n \+ H\_{n-1})$).  
* **Resumability:** Not supported.  
* **Ordering:** Strict Linear ($cid\_{n} \= cid\_{n-1} \+ 1$).

---

**5. Resumability & State Sync**

If a connection is severed, the client queries the current state of the reassembly buffer.

**Query (type: sync):**

```json
{ "meta": { "type": "sync", "sid": "uuid" }, "data": {} }
```

**Response:**

```json
{  
  "sid": "uuid",  
  "status": "partial",  
  "received_ranges": "0-104,106-200",  
  "missing_cids": [105],  
  "next_expected_cid": 105  
}
```

---

**6. Observability Standard**

To allow infrastructure-level filtering without body inspection, endpoints must follow this path regex:  
`POST {base_endpoint}/sxp/{sid}/{cid}/{hash_prefix}`

* **Filter 1:** .\*/sxp/.\* (Total SXP Traffic)  
* **Filter 2:** .\*/sxp/{sid}/.\* (Session Specific Latency/Volume)  
* **Filter 3:** .\*/sxp/.\*/.\*/{hash} (Duplicate detection via logs)

---

**7. Error States**

| Code | Meaning | Action |
| :---- | :---- | :---- |
| ERR_CRYPTO | Hash/Signature mismatch | Re-send Chunk |
| ERR_CHAIN_BROKEN | Streaming hash sequence failed | Re-init Stream |
| ERR_SESSION_VOID | sid not found or expired | Full Restart |
| ERR_C14N_VERSION | Standard mismatch (e.g., not RFC 8785) | Handshake Update |

---

**8. Finalization (Commit)**

The transfer is complete only when the server receives a type: commit envelope and validates the total aggregate hash.

**Commit Payload:**

```json
{  
  "meta": { "type": "commit", "sid": "uuid", "sig": "...", "h": "..." },  
  "data": {  
    "final_hash": "full_hash",  
    "total_chunks": number  
  }  
}
```

---