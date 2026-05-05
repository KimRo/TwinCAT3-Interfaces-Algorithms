# IDigest

**Type:** Interface  
**Namespace:** `Tc3_AlgoInterfaces`  
**Source:** `Tc3_AlgoInterfaces/Tc3_AlgoInterfaces/Tc3_AlgoInterfaces/ITFs/IDigest.TcIO`

## Purpose

`IDigest` defines the contract for streaming digest algorithms (hash functions, CRCs, MACs, etc.). By programming against this interface rather than a concrete function block, application code can swap algorithm implementations without any changes at the call site.

## Members

### Method `init`

```pascal
METHOD init
```

Resets the algorithm to its initial state. Must be called before the first `update`/`finalize` cycle, and again whenever you want to start a new digest computation on the same function block instance.

---

### Method `update`

```pascal
METHOD update
VAR_INPUT
    input     : POINTER TO BYTE;
    input_len : DWORD;
END_VAR
```

Feeds a contiguous byte buffer into the algorithm. Can be called any number of times between `init` and `finalize`, allowing data to be processed in chunks without buffering the entire input first.

| Parameter | Type | Description |
|-----------|------|-------------|
| `input` | `POINTER TO BYTE` | Address of the first byte to process |
| `input_len` | `DWORD` | Number of bytes to process |

---

### Method `finalize`

```pascal
METHOD finalize
VAR_IN_OUT
    out : ARRAY [*] OF BYTE;
END_VAR
```

Finalises the digest and writes the result into `out`. The array is passed by reference (`VAR_IN_OUT`) so that the caller controls the output buffer size — this accommodates algorithms with variable-length output (e.g. BLAKE3 XOF).

After `finalize`, call `init` before feeding new data.

| Parameter | Type | Description |
|-----------|------|-------------|
| `out` | `ARRAY [*] OF BYTE` (by reference) | Caller-allocated buffer that receives the digest bytes |

---

### Property `algorithm` (GET)

```pascal
PROPERTY algorithm : STRING
```

Returns the algorithm identifier as a human-readable string (e.g. `'BLAKE3'`, `'CRC32'`). Useful for logging and runtime assertions.

## Usage Example

```pascal
VAR
    digest  : REFERENCE TO IDigest;   // bound to a concrete FB instance at runtime
    chunk1  : ARRAY [0..31] OF BYTE;
    chunk2  : ARRAY [0..15] OF BYTE;
    output  : ARRAY [0..31] OF BYTE;
END_VAR

// --- single pass ---
digest.init();
digest.update(ADR(chunk1), SIZEOF(chunk1));
digest.update(ADR(chunk2), SIZEOF(chunk2));  // streaming: two chunks same as one
digest.finalize(output);

// --- re-use the same instance ---
digest.init();                               // reset before next computation
digest.update(ADR(chunk1), SIZEOF(chunk1));
digest.finalize(output);
```

## Implementation Notes

- `finalize` uses `VAR_IN_OUT` (pass-by-reference), so the array variable must be declared with a concrete size at the call site; it cannot be a pointer or a dynamic allocation.
- `update` accepts a raw pointer, so pass addresses with `ADR()` and lengths with `SIZEOF()` or explicit byte counts.
- The interface makes no assumption about whether an implementation is deterministic, keyed, or stateful beyond the three-phase call sequence.
