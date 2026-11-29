# Authentication-failure experiment in HACL*

## What I tested

I looked at the ChaCha20-Poly1305 decryption code in HACL*. The public API says that if authentication fails, the function returns failure and does not change the output buffer.

I wanted to check whether this “output stays unchanged” rule is also part of the formal specification checked by F*.

## The change

For this experiment, I changed the authentication-failure branch in:

```text
code/chacha20poly1305/Hacl.Impl.Chacha20Poly1305.fst
```

Instead of only returning failure, it now fills the output buffer with zeroes before returning failure:

```fstar
) else (
  memset (output <: lbuffer uint8 input_len) (u8 0) input_len;
  1ul
)
```

This is intentionally incorrect according to the documented API behavior. It is only present in this experimental fork.

## What happened

I ran HACL*'s `make code-verify` command in GitHub Actions.

The verification completed successfully.

- Commit tested: `8062b6c`
- Workflow: `Verify HACL mutant #2`
- Result: success
- Time taken: 2 hours 18 minutes 30 seconds

## Why it still verified

The formal postcondition allows the function to modify `output`:

```fstar
modifies1 output h0 h1
```

For the failure result, the contract only says that decryption did not produce plaintext:

```fstar
| 1ul -> None? plain
```

It does not say that `output` after the call must equal `output` before the call.

Because of that, F* accepts an implementation that returns failure and overwrites output.

## Conclusion

This is not a failure of F* or formal verification. F* verified that the code satisfies the specification it was given.

The experiment shows that the specification is weaker than the documented API behavior. The API promises that failed decryption leaves output unchanged, but that promise is not currently required by this shared formal contract.

A stronger failure condition would explicitly require the output buffer to be unchanged.
