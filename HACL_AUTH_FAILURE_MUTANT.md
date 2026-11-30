# Authentication-failure output contract in HACL*

## Summary

This experiment found a gap between the documented behavior of HACL*'s
ChaCha20-Poly1305 decryption API and the formal postcondition used to verify
its shared implementation.

The [public API documentation](https://github.com/still-rollin/hacl-star/blob/8062b6c/code/chacha20poly1305/Hacl.Chacha20Poly1305_32.fst#L34-L40)
says that, when authentication fails, decryption returns an error and leaves
the caller-provided output buffer unchanged. I made an intentionally incorrect
experimental change that zeroes that output buffer before returning the
authentication error. F* accepted the changed program. A separate runtime test
then showed that the extracted C code really does zero the buffer.

This is evidence of a specification/API-contract gap. It is **not** evidence
that the released upstream implementation currently corrupts output on
authentication failure: the output-zeroing change exists only in this
experimental fork.

## Question

Is the documented promise that failed decryption leaves `output` unchanged an
intended API guarantee? If it is, the shared formal contract should require it.
If it is not intended, the documentation should not make that promise.

## Experimental change

The modified function is in:

```text
code/chacha20poly1305/Hacl.Impl.Chacha20Poly1305.fst
```

Its authentication-failure branch was changed from returning an error alone to
zeroing the output buffer and then returning the same error:

```fstar
) else (
  memset (output <: lbuffer uint8 input_len) (u8 0) input_len;
  1ul
)
```

This deliberately contradicts the documented unchanged-output behavior. It is
not proposed as a production change.

## Formal-verification result

The mutated source was checked with HACL*'s ordinary full verification command:

```text
HACL_HOME="$PWD" make code-verify
```

The check completed successfully.

| Item | Evidence |
| --- | --- |
| Mutated commit | [`8062b6c`](https://github.com/still-rollin/hacl-star/commit/8062b6c) |
| Verification run | [Verify HACL mutant #2](https://github.com/still-rollin/hacl-star/actions/runs/46297221487) |
| Outcome | Success |
| Duration | 2 hours 18 minutes 30 seconds |

The verification run above is the formal-verification evidence. It was not run
with admitted solver obligations.

## Why F* accepted the mutation

The [common postcondition](https://github.com/still-rollin/hacl-star/blob/8062b6c/code/chacha20poly1305/Hacl.Impl.Chacha20Poly1305.fst#L177-L198)
permits the function to modify `output`:

```fstar
modifies1 output h0 h1
```

On the failure branch, it only says that no plaintext was produced:

```fstar
| 1ul -> None? plain
```

It does not require the final contents of `output` to equal its initial
contents. Therefore both of these implementations satisfy the present formal
contract:

1. return failure without changing `output`;
2. zero `output`, then return failure.

F* did what it was asked to do: it proved that the code satisfies this weaker
contract.

## Runtime confirmation

To make sure the change was not dead code, I added a focused C test. It fills
the output buffer with `0xA5`, corrupts one byte of an otherwise valid
authentication tag, calls decryption, and prints the buffer before and after
the call.

The runtime build used the same mutated F* source, generated the full HACL*
C distribution, compiled HACL*'s normal handwritten test target, and executed
it in GitHub Actions. `ADMIT=1` was used only during this build-and-extract
step to avoid repeating the already successful solver run above; it is not
formal-verification evidence.

| Item | Evidence |
| --- | --- |
| Runtime run | [Run HACL mutant runtime demo #4](https://github.com/still-rollin/hacl-star/actions/runs/46496317076/job/142122074469#logs) |
| Outcome | Success |
| Duration | 2 hours 14 minutes 15 seconds |

Observed output:

```text
Authentication-failure mutant demo:
output before: A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 A5 ...
output after:  00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 00 ...
status: 1 (expected 1)
all output bytes zeroed: yes
```

The runtime result confirms that the formally accepted mutation becomes
observable behavior in the generated C implementation.

## Scope and limits

- The original HACL* implementation was not shown to violate its behavior; the
  output mutation was introduced deliberately for this experiment.
- This experiment concerns one shared ChaCha20-Poly1305 decryption contract.
  It does not establish that every HACL* API has an incomplete specification.
- It does not show a cryptographic break, a memory-safety issue, or a confirmed
  vulnerability in an upstream release.
- The result is about completeness of an API-level property. Formal
  verification still provides the guarantees that are written into the formal
  specification.

## Suggested resolution

If unchanged output on authentication failure is intended, strengthen the
failure postcondition to preserve the pre-state of `output` (or state an
equivalent frame property), then add a regression test for it. If the API is
instead meant to leave output unspecified on failure, revise the public
documentation to say so clearly.
