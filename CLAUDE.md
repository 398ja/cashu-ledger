# CLAUDE.md

Guidance for Claude Code when working in this repository.

## Project overview

`cashu-ledger` inspects Cashu vouchers stored on Nostr relays and runs the
forensic trace ledger that ingests signed kind-9079 trace events from producers
such as cashu-mint and gateway-customer. Trace events carry public `Y` values
only, never secrets or `C`.

Read `README.md` first for layout and build commands.

## Custody and security practices

These apply across the Imani platform and come from the December 2026 custody
audit. The rule behind all of them: **no Imani server may ever hold anything
that lets it spend a user's value.** Design every change as if the gateways,
databases, queues and relay will one day be in an attacker's hands.

"Spendable" means more than a token string: a bearer token; a proof's secret
together with its `C`; an output's secret and blinding factor (the mint's
public NUT-09 restore turns them back into a proof); a `SIG_INPUTS` witness;
the key a token is locked to; a credential that can redirect where a payment
is locked (a NIP-05 record, an issuer key). Encryption under a key the same
server also holds is not protection.

- **Spending happens in the wallet.** Swaps, splits, burns and receives run
  client-side against the mint. Check proof state with NUT-07 using `Y`
  values, never by posting a token to a server. Before a burn, send a proof's
  secret or `Y`, never its `C`.
- **Issue into outputs the recipient's wallet blinded**, not into secrets a
  server chose.
- **Lock before it leaves the wallet.** `P2PK_VOUCHER` to the recipient's key,
  `SIG_ALL` only, a refund key on every lock that has a locktime (without one,
  NUT-11 makes the proof spendable by anyone once it passes), and the locktime
  ahead of the coupon's expiry. Fail closed on a malformed or off-curve key.
- **User keys stay on the user's device.** No endpoint takes an nsec or a
  passphrase, or signs or decrypts on a user's behalf.
- **Servers store `Y`s, hashes, ids and locked proofs.** Anything spendable a
  server must hold briefly, crash-recovery state included, is deleted in the
  same transaction as the state change that ends its use. Every such column has
  an explicit end of life. Remove tables, endpoints and helpers together with
  the feature that used them.
- **Never log replayable material**: tokens, proofs, witnesses, keys,
  passphrases, authorization headers, or exception messages that may carry them.
- **Internal routes grant exact paths, not prefixes,** and check whose data it
  is (`issuer_id`, `merchant_pubkey`) from the caller's own records, never from
  client input. A mismatch answers like a missing record. Roll a new check out
  caller-first, then behind a default-off enforcement flag.
- **Least role per credential.** One database role per service; no usable
  default for any secret (`${VAR:?reason}`); staging isolated like prod.
  Directory credentials (Bottin) can redirect payments, so treat them like keys.
- **Fail closed** when a check cannot be performed.

Before merging a change that touches tokens, keys, internal routes or storage,
ask: could any request, response, message or log line let its reader spend
money? Does a server choose output secrets, or store something it could rebuild
into a proof? Is there a `SIG_INPUTS` witness or a locktime without a refund
key? Does a grant or role allow more than the caller needs? Do negative tests
show that a forged or mismatched input is refused and nothing spendable reaches
a server or a log?
