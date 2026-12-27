# Changelog

## [Unreleased]

### Changed — 2026-12-27

- **PROTOCOL Flows 2 and 3 and the rejected anti-patterns; SECURITY's compliance list, attack 12 and aggregator risks.** The companion files say what the spec says: the wallet signs the hex id, not the canonical message (§4.5); a missing stake is `E_STAKE_UNMET` (§8.1 step 7, §10); stamps publish as kind 30083 (§7); an anchor shows the stamped text existed by its block, not when it was signed (§8.2); a relay can change `stake`, which is outside the id (§11); and a verifier MAY ignore unknown fields (§4.3). Non-normative.
- **LIFECYCLE §1.1, §1.3 and §1.5; README.** The lifecycle notes describe `stake` as §2 and §8.1 step 7 do: an unsigned reference outside the canonical message, id and signature, whose declared figures are ignored; a stake check re-resolves `stake.attestation_id` and speaks for verification time only (§8.2). §1.1 names the fields that the canonical message leaves out and no check ties to the stamp (`content.ref`, unknown top-level fields, `stake`). The §1.5 compliance row now asks a verifier with a stake policy to report `E_STAKE_UNMET` when the re-resolved attestation falls short, as step 7 does, while the stamp's id, signature and anchor still verify. The notes had named a `stake_at_signing` snapshot the spec does not define. No canonical-message, id, signature or vector change.

### Changed — 2026-12-09

- **Reference relay set** (§7): names `nostr-01.yakihonne.com` in place of `nostr.oxtr.dev`, as `@orangecheck/nostr-core` 0.8.4 and 0.9.1's default set does and the reference app now uses. Non-normative; nothing a client MUST do changes.

## [1.2.0] — 2026-12-02 — the key holder; a linked wallet

**Minor release. No canonical-message, id or signature change.** A verifier that checks neither key holders nor wallet links gives the same result as 1.1.0.

### Added — 2026-11-30

- **§8.1 step 8, the key holder (optional).** A verifier MAY judge step 4's signature for `signer.address` under OC Attest `KEY-HOLDER.md` 1.0 §8, with no evidence, reading the address's key-holder records from the relays it asks for stamps to that document's read floor. A refusal is the new code `E_KEY_HOLDER_REFUSED` (§10). An unread key holder leaves the envelope signed and its key holder unchecked, never refused, and is checked again later. An address with no record is plain Bitcoin. Step 5's anchor is not evidence, since it covers the id and the id leaves the signature out, so a stamp gets the address's verdict as its records stand at verification time. A verifier that skips the step MUST NOT report the key holder as checked, and the step becomes a MUST at this spec's next major. Additive: no result a verifier gave before changes. A minimal verification skips it too. §8.2, §11.1, §11.2, §12 and SECURITY.md attack 12 say the same. Vectors v17–v22 carry a `key_holder_check` block.

### Changed — 2026-11-29

- **README, PROTOCOL Flows 1, 4 and 5, LIFECYCLE §1.** The prose says what a confirmed anchor proves, as §8.2 and §11.1 do: the envelope id, and so the stamped text, existed by the block. The id leaves out the signature, so the anchor does not date the signing, and `signed_at` stays the signer's claim (§11.2). Non-normative; nothing a client MUST do changes.

### Added

- **§8.1 step 7b, a linked wallet (optional).** A verifier MAY accept a stake attestation by a wallet address linked to `signer.address` under OC Attest `KEY-HOLDER.md` §8.1: the link, asked about now, is to the signer and its verdict is accept. No money is kept at an orangecheck account's identity address, so this is how its stamps carry stake. Additive: a verifier that does not read wallet links refuses such an attestation, as before, and stays conformant. §2, §4.2, §8.2, §11.1, §11.4, §12, README.md, SECURITY.md and WHY.md say the same. Vectors v15 and v16 carry a `wallet_link_check` beside their `stake_check`.

### Changed — 2026-11-26

- **§7, WHY H6.** The list of kind 30078's users names all four that publish on it: OC Attest, OC Lock, OC Pledge and OC Chat. Both link the public family registry. No kind or `d`-tag change.

## [1.1.0] — 2026-11-21 — event content read as JSON; signature vectors

**Minor release. No canonical-message, id or signature change.**

### Changed — 2026-11-11

- **§7 event content.** An event's content is the envelope as JSON, and a publisher SHOULD write its canonical JSON (§5). A reader parses the content and recomputes the id from the fields, and does not hash the bytes of the content, so content that differs from the canonical JSON in key order, whitespace or the final LF is still the same envelope. Nothing already published becomes non-conformant.
- **§2** names P2SH-P2WPKH among signer addresses, as §8.1 step 4 already accepts and v11 signs. **§11.3** (and SECURITY.md) names the four types §2 lists and the vectors that carry them, and says `@orangecheck/bip322` checks P2TR on the key path and not P2WSH. No canonical-message, id or signature change.

### Added — 2026-11-11

- **Signature vectors** v10–v14: v01's content signed by one disclosed burn key per address type (P2PKH in BIP-137 form; P2SH-P2WPKH, P2WPKH and P2TR in BIP-322 simple form), each MUST verify, plus v12 with one signature byte flipped, which MUST NOT (`E_BAD_SIG`). Each carries a `signature_check` block; `test-vectors/generate-signatures.mjs` writes them. Non-normative; nothing a client MUST do changes.

### Changed — 2026-11-07

- **Reference relay set** (§7): names `nostr.mom` in place of `relay.damus.io`, as `@orangecheck/nostr-core` 0.8.2's default set does and the reference app now uses. Non-normative; nothing a client MUST do changes.

### Changed — 2026-11-03

- **§7.** The family's kind range is 30078–30115 (OC Chat claims
  30110–30115), not 30078–30099, and the line links the public family
  registry. No kind or `d`-tag change.

### Changed — 2026-11-02

- **§7.** A client keeps publishing a stamp until at least two of the relays
  readers ask, each asked alone, serve back a copy that verifies (every one,
  when they ask fewer than two), and reports it as published only then.
- **§7.3.** A reader verifies each event under NIP-01 before it merges or
  deduplicates answers across relays, and drops one that fails, so a relay
  serving junk under another event's id cannot displace that stamp. No
  canonical-message, id or signature change.
- **§7.2.** A stamp's `id` covers neither its signature nor its OTS proof,
  so copies are never collapsed by `id` before they are verified: a reader
  considers each copy and uses one that verifies.

### Fixed — 2026-10-28

- **§3.1.** `content_length` is a non-negative integer, as §4.2's field rule
  already says and the reference stamp-core accepts, so a zero-byte file can
  be stamped. §3.1's format line read "positive". No canonical-message, id or
  signature change.

### Fixed — 2026-10-21

- **Reference relay set** (§7): names the relays the reference app now uses. `relay.snort.social` and `offchain.pub` left it on 2026-10-21: snort kept none of the family events it accepted, and offchain refused events signed by fresh keys. `relay.damus.io` and `nostr.oxtr.dev` joined. Non-normative; nothing a client MUST do changes.

## [1.0.6] — 2026-10-22 — errata: an anchor that could not be checked

**Errata release. No envelope, canonical-message or signature change, and no
id changes.**

- **§8.1 step 5d.** A block header that cannot be read leaves the anchor
  unchecked: the envelope is reported as signed, claiming an anchor at its
  declared height, and checked again later.
- **§10.** `E_BAD_ANCHOR` is reported only after the header has been read.

Reference implementation: `@orangecheck/stamp-core` 1.4.0 (`anchor.status:
'unchecked'`).

## [1.0.5] — 2026-10-22 — errata: choosing between republished copies

**Errata release. No envelope, canonical-message or signature change, and no
id changes.**

- **§7.2.** Between events that carry the same `id` with different `ots`, a
  verifier chooses by verified anchor: the copy whose proof it walks to the
  earliest checked block header. The height is derived from the proof, not read
  from the declared `block_height`, and `upgraded_at` plays no part. With no
  verified anchor, no copy is confirmed.

## [1.0.4] — 2026-10-21 — errata: one timestamp form, and which bytes end in LF

**Errata release. No envelope, canonical-message or signature change, and no
id changes.** Every existing vector keeps its id. Written from a third-party
implementation built from the published docs alone.

- **§5 and the id.** §3.1's canonical message (no trailing LF) is what the id
  hashes. §5's canonical envelope bytes (ending in LF) serialize the envelope
  and never feed the id. §5 now says so, and that a string form without the LF
  is the same canonicalization. The vector README called the canonical message
  "LF-terminated"; it is LF-joined with no trailing LF.
- **`signed_at` (§0, §3.1, §4.2).** §0 always allowed exactly two forms,
  `…:SSZ` and `…:SS.sssZ`. It now adds that the instant must exist, that an
  implementation MUST NOT round, truncate or reformat a timestamp it is given
  (the id covers it as written), and §4.2 says verifiers MUST reject any other
  form.
- **New vector.** v09: `signed_at` with milliseconds.
- **§6.1.** A client SHOULD treat a submission as made only once two calendars
  have returned a pending proof. `POST /digest` carries no `Content-Type`.
- **§6.2 step 4.** `confirmed` only after the header at the attested height has
  been fetched and compared; without it the status stays `pending`.

Reference implementation: `@orangecheck/stamp-core` 1.3.0 (`parseStamp`, one
`signed_at` rule) and `@orangecheck/stamp-ots` 0.4.0 (two calendars by default,
`headerSource` required).

## [1.0.3] — 2026-10-21 — errata: the stake is not signed

**Errata release. No envelope, canonical-message or signature change, and no
id changes.** `stake` has never been in the canonical message (§3.1), so it is
outside the id and the signature. Several passages said it was signed into the
id, or that it proved the stake at the moment of signing. Anyone who relays an
envelope can strip `stake`, add one, or swap in another address's attestation,
and the signature still verifies.

- **§2, §4.4.** `stake` is self-declared, re-verifiable and not signed. A
  verifier that cares MUST re-resolve it and MUST check that the attestation was
  signed by `signer.address`.
- **§8.1 step 7.** The stake check now requires, against the attestation as
  resolved now: its id is `stake.attestation_id`, its address is
  `signer.address`, and its current bond meets the policy. The declared values
  are ignored. A missing stake fails the check with `E_STAKE_UNMET`.
- **§8.2, §11.1.** A passing stake check says the signer's own attestation
  meets the policy at verification time. It says nothing about the stake when
  the stamp was signed.
- **§11.4.** Removed "the aggregator cannot strip stake context". It can strip,
  add or swap it; step 7 catches a swap.
- **§12.** New checklist item for the step 7 address check.
- **`SECURITY.md`, `WHY.md` H5 and H9, `PROTOCOL.md` Flow 3 and Flow 5,
  `README.md`.** The same correction. Flow 3's sample called `verifyStamp` and
  `ocGate.resolve`, which do not exist; it now uses `verify` and `checkStake`
  from `@orangecheck/stamp-core`.
- **New vectors.** v06 (stake stripped), v07 (another address's attestation)
  and v08 (the signer's own, resolved below its declared values), each with a
  `stake_check` block.

Reference implementation: `@orangecheck/stamp-core` 1.2.0 adds `checkStake`.

## [1.0.2] — 2026-10-20 — errata: what the wallet signs

**Errata release. No envelope, canonical-message or signature change.** §4.5
was always the rule: the wallet signs `hex(id)`. Three passages said otherwise.

- **`SPEC.md` §3** called the canonical message "the exact byte sequence the
  signer's Bitcoin wallet signs". It is the sequence hashed into the id.
- **`SPEC.md` §3.3** said a signer sees the six lines in the wallet's prompt.
  The prompt shows the hex id; the client has to show the message, and anyone
  can recompute the id from it.
- **`PROTOCOL.md`** had Alice's wallet sign the message, then compute the id.
  The id comes first, and the wallet signs it.
- **`README.md`** said the message is signed and its result timestamped. The id
  is signed, and the id is what goes to the calendar.

## [1.0.1] — 2026-10-20 — errata: a discovery filter that matched nothing

**Errata release. No envelope, canonical-message or signature change. Verdicts
on every existing test vector are unchanged.** It also releases the
corrections listed below it, made between 1.0.0 and this date.

### Fixes

- **`SPEC.md` §7 co-claim paragraph.** A verifier was told it "MUST filter
  Nostr queries by `#d` (e.g., `["oc-stamp:"]` prefix match)". NIP-01 tag
  filters match whole values, so that filter matched no event on any relay.
  The relay still answers it, with no events, so a client reading that answer
  as "no stamps" got no error to show the mistake. A stamps-only verifier now
  queries with a §7.1 filter and checks the envelope `kind`.
- **`SPEC.md` §7.3 (new) reading relay replies.** Filters use only `#d` and
  `#t`, with whole values. A relay has answered only when it sent `EOSE` and
  every event it returned matches the filter. A `CLOSED`, an error `NOTICE`, a
  dropped connection, a timeout or an off-filter event means "not heard back",
  never "absent". A reader reports that content is unstamped only from relays
  that answered. The rule matches OC Agent `SPEC.md` §10.4.
- **`SPEC.md` §12.** The compliance checklist names the §7.3 rule.
- **`WHY.md` H6 note.** Repeated the prefix rule. Now says verifiers check the
  envelope `kind` after fetching.

What publishers set is unchanged: `d` = `oc-stamp:<id>`, and `t` tags for the
signer address, the content hash (`sha256:<hex>`) and `oc-stamp`. The
reference app at stamp.ochk.io sets those four, plus a multi-letter
`oc-stamp-id` tag no reader relies on.

### Evidence

Measured 2026-10-20, REQ only, on `relay.ochk.io`, `nos.lol` and
`relay.primal.net`. `#d: ["oc-stamp:"]` got `EOSE` and no events from all
three. Tag filters matched whole values only: on each relay, `#d` with a full
value returned the event it names, and `#d` with that value's prefix returned
nothing. Every §7.1 filter got `EOSE` from all three. `nos.lol` dropped some
connections when sent fourteen at once and answered the same filters when
sent one at a time, which is the "not heard back" case §7.3 describes.

### Migration

**None required.** `#t: ["oc-stamp"]` on kinds 30083 and 30084 returned no
events from `relay.ochk.io`, `nos.lol`, `relay.primal.net`, `offchain.pub` or
`relay.snort.social`, and a read of kinds 30083–30086 from those five found no
`oc-stamp:` `d`-tag. No stamp on those relays was hidden by the old filter.

## Corrections between 1.0.0 and 1.0.1 (2026-04 – 2026-10-08)

### Fixed — 2026-10-08

- **Reference relay set** (§7): names the five relays the reference app actually uses. It listed `relay.damus.io`, which the shared default set has never included. Non-normative; nothing a client MUST do changes.

### Changed — 2026-09-24

- **`SPEC.md` §7 discovery tags are single-letter `t` tags**: the signer
  address, the content hash, and `oc-stamp`. The previous `addr`, `hash` and
  `signed_at` tags were multi-letter, which relays do not index, so the §7.1
  queries `#addr` and `#hash` could not return results on any conformant
  relay. §7.1 now queries `#t`, requires readers to check the envelope
  against what they asked for, and says how to find events published before
  this change. Tags remain unsigned metadata; nothing about envelope
  verification changes.

### Errata — 2026-09-24

- **`SPEC.md` §6.2** told clients to POST `id` to `/timestamp/:hash`. The
  OpenTimestamps calendar protocol serves upgrades with
  `GET /timestamp/<hex(commitment)>`, where the commitment is the message at
  the pending calendar attestation, and the answer is a timestamp rooted there
  that the client merges into its proof. Corrected. `@orangecheck/stamp-ots`
  0.2.0 implements the corrected procedure.
- **`SPEC.md` §6.3 and §8 step 5** now state two checks that were implied but
  not written: the proof must commit to `id`, and the block header at
  `block_height` must hash to `block_hash`. The Merkle root is compared in
  header byte order.

### Errata — 2026-09-03

- **`SPEC.md` §7** described 30084 as a "OC Stamp / OC Agent shared action
  transport". It is not shared: 30084 is OC Agent's action kind alone
  (`oc-agent-protocol` §4 L55 — "OC Stamp v1 publishes stamps on kind 30083,
  not 30084"), and this spec's own normative text puts stamps on 30083 (§7
  L248, L260, §15). Corrected. No on-the-wire change to what this spec
  requires — the line was a stray cross-reference, not a rule.
- That line is the likely origin of a real defect: the reference site
  `oc-stamp-web` published every stamp on kind **30084** until 2026-09-03, so
  a conformant verifier querying `kinds:[30083]` found none of them, and
  `relay.ochk.io` (which allows only `oc-agent-act:` d-tags on 30084) rejected
  them outright. Fixed in `oc-stamp-web`; stamps published before that date are
  discoverable only under 30084, so a client wanting full history should read
  both kinds and route on the `oc-stamp:` d-tag.

### Spec

- **`LIFECYCLE.md`** — normative companion document specifying what a publisher MAY do to a stamp after publication and what a verifier MUST do in response. Pins down the stamp-is-immutable-and-non-revocable position that `SPEC.md` §10 left informal. No protocol changes; clarification only. Reaffirms that conforming verifiers MUST ignore any `retract id:X` informal pattern, dashboard-local hide flags, and NIP-09 deletion-request events.
- **`SPEC.md` §7, §15 + `WHY.md` H6 / design rule 7** — kind-30083 is now documented as **co-claimed** with OC Agent (delegation envelopes under the disjoint `d`-tag namespace `oc-agent-del:`). Verifiers MUST filter by `#d` prefix or by envelope `kind` when querying kind 30083. No on-the-wire change for OC Stamp; clarifies the family-level reality created by OC Agent v1 (2026-04).
- No other protocol changes; v1.0.0 remains current. SPEC §3.1 and §4 already required the constraints the SDK now enforces at runtime.

### Reference SDK

- `@orangecheck/stamp-core` **0.1.1** — non-breaking. Added `validateCanonicalInput(input)` that's called by `stamp()` before producing the canonical bytes, catching whitespace in addresses, non-hex content hashes, fractional lengths, and missing-Z signed_at values before they produce a signature nobody can verify. Added `hashContent(bytes)` helper. 60/60 tests green.


All notable changes to the OC Stamp protocol and reference SDK.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [1.0.0] — 2026-04

Initial public release.

### Added

- Canonical message format (§3 of SPEC) — `oc-stamp:v1` domain-separated, BIP-322 signable, wallet-legible.
- Self-contained `.stamp` envelope format (§4).
- OpenTimestamps integration with pending → confirmed upgrade path (§6).
- Optional Nostr kind-30083 directory with `oc-stamp:<id>` d-tag namespace (§7). _(Earlier release notes referenced kind-30078; that was a typo. The spec and reference SDK have always shipped on kind-30083.)_
- Full verification algorithm with 7 error codes (§8, §10).
- Optional stake context via OrangeCheck attestation reference (§2).
- RFC 8785 JSON canonicalization (§5).
- Compliance checklist (§12).
- Reference SDK in TypeScript, published from [`orangecheck/oc-packages`](https://github.com/orangecheck/oc-packages) as `@orangecheck/stamp-core` and `@orangecheck/stamp-ots`.
- Test vectors in [`test-vectors/`](./test-vectors/) covering minimal, with-stake, with-ref, and OTS-confirmed envelopes.
- `SECURITY.md` with threat model, trust assumptions, and report channel.

### Design principles

- Bitcoin-load-bearing: the combination of BIP-322 authorship + OTS Bitcoin anchor + OrangeCheck stake is not substitutable on Ed25519.
- Offline-verifiable: given the envelope and a Bitcoin headers bundle, verification needs no network call.
- Composable: stands on OpenTimestamps, BIP-322, OrangeCheck, Nostr — rebuilds none of them.
- Sub-product of OrangeCheck: shares envelope discipline, signing primitive, and directory kind with OC Lock.
