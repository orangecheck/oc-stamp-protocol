# OC Stamp Protocol v1.1 — Specification

**Status:** Stable
**Date:** 2026-11-21 (v1.0: 2026-04)
**Related:** [OC Attest](https://ochk.io/docs/attest) (identity + stake), [OC Lock v2](https://github.com/orangecheck/oc-lock-protocol) (private envelopes), [OpenTimestamps](https://opentimestamps.org) (block-anchored priority)

---

## 0. Notation

- All bytes serialized as lowercase hex unless marked `base64` or `base64url`.
- `||` denotes byte concatenation.
- `H()` = SHA-256 (RFC 6234).
- `BIP322(addr, msg)` = BIP-322 signature of `msg` by `addr`, encoded as base64.
- `OTS(h)` = an OpenTimestamps proof committing to the 32-byte hash `h`. A proof is either `pending` (only a calendar commitment) or `confirmed` (a Merkle path rooted in a specific Bitcoin block header). Format per [OpenTimestamps Client Spec](https://github.com/opentimestamps/python-opentimestamps).
- Canonical JSON = UTF-8 encoded JSON with lexicographically sorted object keys, no insignificant whitespace, LF-terminated. See §5.
- ISO 8601 UTC means `YYYY-MM-DDTHH:MM:SSZ` or `YYYY-MM-DDTHH:MM:SS.sssZ` (exactly three fractional digits), always ending in `Z`, naming a real instant. Implementations MUST NOT round, truncate or reformat a timestamp they are given: `signed_at` is hashed into the id exactly as written (§3.1), so a rewrite is a different id.

## 1. Actors

- **Signer** — the party creating a stamp. Holds a Bitcoin address capable of BIP-322 signing.
- **Verifier** — any party reading a stamp to confirm authorship, priority, and (optionally) stake.
- **Aggregator** — an optional service that batches stamp-id hashes into OpenTimestamps calendar submissions and returns pending proofs. Aggregators are trust-scoped for **liveness only**; they cannot forge stamps and cannot backdate them.
- **Calendar** — an OpenTimestamps calendar operator. See [OTS docs](https://opentimestamps.org/).
- **Directory** — a Nostr relay (or set of relays) that stores published stamp envelopes for durable public discovery. Optional.

A signer MAY verify their own stamps; a verifier MAY be the signer.

## 2. Identities

A signer is identified by a **mainnet Bitcoin address** (P2WPKH, P2SH-P2WPKH, P2TR, or P2PKH). The address is the full identity: there are no usernames, keyservers, or accounts in the protocol.

A stamp MAY include an optional **OrangeCheck attestation reference** (`stake.attestation_id`) pointing at a declared sats-bonded × days-unspent signal. The reference is **self-declared** and **re-verifiable**, and it is **not signed**: `stake` is outside the canonical message (§3.1), so it is outside the id and the signature, and anyone who handles the envelope can add, remove or change it without breaking verification. A verifier that cares about stake MUST re-resolve the attestation against current chain state rather than trusting the declared values, and MUST check that the attestation was signed by `signer.address`, or by a wallet linked to it (§8.1 step 7).

## 3. Canonical message

The **canonical message** is the exact byte sequence hashed to produce the envelope id (§3.2). The wallet signs the hex form of that id, not these bytes (§4.5), and the id commits to every byte here, so the signature covers every field. The message is human-legible so a client can show the signer what the id stands for.

### 3.1 Format

```
oc-stamp:v1
address: <btc_address>
content_hash: sha256:<64-hex>
content_length: <non-negative integer, decimal>
content_mime: <RFC 6838 media type; "application/octet-stream" if unknown>
signed_at: <ISO 8601 UTC, §0>
```

Each line is terminated by a single LF (`0x0a`). There is no trailing LF after the `signed_at` line. The first line is the literal 11-byte string `oc-stamp:v1` — a domain separator that commits future incompatible changes to explicit version bumps (§9).

### 3.2 Envelope id

```
id := H(canonical_message_bytes)
```

`id` is 32 bytes, serialized in the envelope as 64 lowercase hex characters. This id is:

- The message hashed by the OTS calendar (§6).
- The message signed by BIP-322, expressed as its 64-character lowercase hex string (§4.5).
- The envelope's self-referential identifier, re-derivable from the envelope.

Any change to the canonical message — including whitespace, capitalization, or trailing newlines — produces a different id. Compliant clients MUST produce byte-identical canonical messages for identical inputs.

### 3.3 Why this shape

The canonical message is short, structured, and legible. The wallet's signing prompt shows the 64-character hex id, not this text, so a signer relies on the client to show the message the id was computed from; anyone can recompute the id from it and check. The lines are domain-separated by `oc-stamp:v1`, so an id cannot collide with one computed from another OrangeCheck protocol's canonical message (e.g., OC Lock's `oc-lock:device-bind:v2`).

## 4. Envelope format

A stamp is a single canonical JSON object called the **envelope**. It is referred to by file extension `.stamp` and MIME type `application/vnd.oc-stamp+json`.

### 4.1 Envelope schema

```json
{
  "v": 1,
  "kind": "stamp",
  "id": "<64-hex, see §3.2>",

  "content": {
    "hash": "sha256:<64-hex>",
    "length": 12843,
    "mime": "text/markdown",
    "ref": "ipfs://bafy…" | "https://…" | null
  },

  "signer": {
    "address": "bc1q…",
    "alg": "bip322"
  },

  "signed_at": "2026-04-24T18:30:00Z",

  "stake": null | {
    "attestation_id": "<64-hex sha256 of OC canonical message>",
    "sats_bonded": 500000,
    "days_unspent": 180
  },

  "ots": {
    "status": "pending" | "confirmed",
    "proof": "<base64 OpenTimestamps proof>",
    "calendars": ["https://alice.btc.calendar.opentimestamps.org", "…"],
    "block_height": <integer | null>,
    "block_hash": "<64-hex | null>",
    "upgraded_at": "<ISO 8601 UTC | null>"
  } | null,

  "sig": {
    "alg": "bip322",
    "pubkey": "bc1q…",
    "value": "<base64 BIP-322 signature>"
  }
}
```

### 4.2 Field rules

| Field | Rule |
|---|---|
| `v` | Integer. Current version is `1`. Verifiers MUST reject unknown versions. |
| `kind` | MUST equal `"stamp"`. Reserved for future envelope sub-kinds. |
| `id` | MUST equal `H(canonical_message)` as hex (§3.2). |
| `content.hash` | MUST match `content_hash` in the canonical message. |
| `content.length` | MUST match `content_length` in the canonical message. Non-negative integer. |
| `content.mime` | MUST match `content_mime` in the canonical message. |
| `content.ref` | Optional pointer to content. `null`, `ipfs://…`, `https://…`, or a `magnet:` URI. Not cryptographic; content authenticity is proven by `content.hash`. |
| `signer.address` | MUST match `address` in the canonical message. |
| `signer.alg` | MUST equal `"bip322"` in v1. |
| `signed_at` | MUST match `signed_at` in the canonical message. One of §0's two forms; verifiers MUST reject any other. |
| `stake` | Optional. If present, `sats_bonded` MUST be a non-negative integer; `days_unspent` MUST be a non-negative integer. `attestation_id` SHOULD be the sha256 of an OrangeCheck canonical message signed by `signer.address`, or by a wallet linked to it (§8.1 step 7). Not in the canonical message, so not covered by `id` or `sig.value` (§2). |
| `ots` | See §6. `null` is permitted for "signed but not yet anchored" envelopes; verifiers MAY reject envelopes without `ots` depending on policy. |
| `sig.alg` | MUST equal `"bip322"` in v1. |
| `sig.pubkey` | MUST equal `signer.address`. |
| `sig.value` | MUST verify under BIP-322 as a signature by `signer.address` over the **hex-encoded** `id` (64 ASCII bytes). |

### 4.3 Unknown-field tolerance

Verifiers MUST preserve unknown top-level fields when relaying envelopes but MAY ignore them when verifying. Minor additions within `ots` (new calendar types, anchor-upgrade metadata) are handled the same way. Incompatible changes increment `v` (§9).

### 4.4 Content reference

`content.ref` is a convenience pointer, not a binding commitment. A verifier MAY:

1. Trust the hash and treat `ref` as purely informational.
2. Fetch the bytes at `ref` and re-hash to prove the stamp covers the retrieved bytes.

If the signer wants the content to travel with the stamp, they MAY inline the raw bytes in a URL fragment alongside the envelope, or bundle them separately. OC Stamp makes no claim about where content is stored — only about what it is.

### 4.5 Signing

The BIP-322 signature commits to the **hex string** of the envelope id (64 ASCII bytes, lowercase):

```
sig.value := BIP322(signer.address, hex(id))
```

The hex form is used (not the raw 32 bytes) because some wallets display the signed message to the user for confirmation; a hex string is legible, a raw byte blob is not. The id itself commits to the canonical message, so the signer's commitment transitively covers every field in the canonical message.

A verifier that has reconstructed `id` from the canonical message MUST verify `sig.value` under `signer.address` over the hex representation of `id`.

## 5. Canonicalization

The canonical byte representation of an envelope is required for over-the-wire equality checks, test-vector conformance, and any future operations that need deterministic envelope serialization (e.g., batch OTS submissions).

Canonical form:

- UTF-8 JSON with keys sorted lexicographically at every level.
- No insignificant whitespace (no spaces after `:` or `,`, no leading/trailing whitespace).
- Arrays preserve order.
- Numbers serialized with no fractional zeros and no exponents for integers within IEEE 754 double range.
- Strings serialized with `\uXXXX` escapes only for control characters and `"` / `\`; all other codepoints literal.
- Final byte is LF (`0x0a`).

These bytes serialize the envelope; they never feed the id. The id is `H` of the canonical message (§3.1), which has no trailing LF. An implementation that returns the canonical JSON as a string without the final LF has the same canonicalization; the LF belongs to the byte form.

Reference: [RFC 8785 JSON Canonicalization Scheme](https://www.rfc-editor.org/rfc/rfc8785).

Unlike OC Lock, OC Stamp envelopes contain no array field that requires stable per-element sorting. RFC 8785 alone is sufficient.

## 6. OpenTimestamps integration

OC Stamp uses OpenTimestamps (OTS) for block-anchored priority. We do not reimplement OTS; we compose with it. Clients SHOULD use a maintained OTS library (e.g., `javascript-opentimestamps`, `opentimestamps` Python package) for calendar submission, proof parsing, and upgrade.

### 6.1 Submission

After signing the envelope (§4.5), the client submits `id` (raw 32 bytes) to one or more OTS calendars. Default calendars:

- `https://alice.btc.calendar.opentimestamps.org`
- `https://bob.btc.calendar.opentimestamps.org`
- `https://finney.calendar.eternitywall.com`

The calendar returns a **pending proof** — a commitment to a calendar-internal Merkle tree that has not yet been anchored to Bitcoin. The client populates `envelope.ots`:

```json
"ots": {
  "status": "pending",
  "proof": "<base64>",
  "calendars": ["https://alice.btc.calendar.opentimestamps.org"],
  "block_height": null,
  "block_hash": null,
  "upgraded_at": null
}
```

Clients SHOULD submit to at least two calendars operated by different parties, and SHOULD treat the submission as made only once at least two have returned a pending proof. A stamp with only one calendar commitment is a single point of failure for upgrade liveness.

`POST <calendar>/digest` carries the raw 32 bytes as the body and no `Content-Type` header. A type outside the CORS-safelisted ones makes a browser send a preflight, which the public calendars refuse.

### 6.2 Upgrade

OTS calendars aggregate submissions and anchor the root to Bitcoin roughly once per hour. Once the root is in a confirmed block, the calendar serves an **upgraded proof** containing the Merkle path from the original `id` up through the calendar root up to the Bitcoin block's Merkle root.

Any client (the signer, a verifier, or an archival service) MAY fetch the upgrade:

1. Walk `ots.proof` from `id` to each pending calendar attestation. The message at that attestation is the **commitment** the calendar indexes; it is not `id`.
2. GET `<calendar>/timestamp/<hex(commitment)>`. A 404 means the calendar has not anchored it yet. Clients SHOULD only contact calendars listed in `ots.calendars`.
3. Merge the returned timestamp (rooted at the commitment) into the proof at that attestation, and replace `ots.proof` with the merged proof.
4. When the merged proof reaches a Bitcoin attestation, set `block_height` from it and `block_hash` from the header at that height whose Merkle root equals the attested message; set `status = "confirmed"`, `upgraded_at = now`. A client that has not fetched and compared that header MUST leave `status` as `"pending"`: it MUST NOT set `"confirmed"` from the proof alone.

The upgrade rewrites `ots` but does not change `id`, `sig`, or any other field. The signature domain does not include `ots`, so the upgrade is cryptographically independent of the BIP-322 commitment.

### 6.3 Anchor verification

A verifier with `ots.status === "confirmed"`:

1. Parses `ots.proof` per the OpenTimestamps format.
2. Walks the proof from `id` to a Bitcoin attestation at `block_height`. A detached `.ots` file whose file digest is not `id` is rejected.
3. Fetches (or is supplied) the Bitcoin block header at `block_height`, checks that its double-SHA256 is `block_hash`, and compares its Merkle root (header bytes 36–68, header byte order) to the message at the attestation.
4. Accepts the anchor iff both checks hold and the header chains to a full-node-verified chain (or a trusted SPV-style checkpoint).

A verifier that has no access to Bitcoin block headers (fully offline) MAY present the envelope as "signed, claims anchor at block N" and defer the anchor check. An **offline verifier with a block headers bundle** can verify anchors fully without any network call.

### 6.4 Aggregators (optional middleware)

An **aggregator** is a service that accepts draft envelopes from clients and batches their ids into OTS submissions on the client's behalf. Aggregator duties:

- Accept `POST /aggregate { id, envelope }` with the final signed envelope.
- Merkleize incoming ids on a rolling window (e.g., every 60 seconds).
- Submit the window root to OTS calendars.
- Serve `GET /proof/:id` returning the current OTS proof (pending or upgraded) for the contained id.
- Optionally republish upgraded envelopes to a Nostr directory (§7).

Aggregators are **liveness-scoped trust**: they can refuse service, but they cannot forge stamps, cannot backdate, and cannot withhold the proof once the OTS calendar has upgraded (any client can re-fetch directly from the calendar).

The reference aggregator at `stamp.ochk.io` is open-source and replaceable. A signer with their own Bitcoin node and OTS calendar has no need of an aggregator.

## 7. Nostr directory (optional)

For durable public discovery, stamps MAY be published to Nostr as **kind-30083** (addressable, replaceable) events.

Kind 30083 is **co-claimed** with [OC Agent](https://github.com/orangecheck/oc-agent-protocol) within the OrangeCheck family's 30078–30115 range (the family's kind registry is public at [ochk.io/docs/ecosystem/nostr-kind-30078](https://ochk.io/docs/ecosystem/nostr-kind-30078)). OC Stamp publishes stamp envelopes; OC Agent publishes delegation envelopes. The two are unambiguously distinguished by the `d` tag namespace:

| Sub-protocol | `d` tag prefix | Envelope `kind` field |
|---|---|---|
| OC Stamp | `oc-stamp:<id>` | `stamp` |
| OC Agent (delegation) | `oc-agent-del:<id>` | `agent-delegation` |

Tag filters match whole values. NIP-01 has no prefix match, so `"#d": ["oc-stamp:"]` matches no event at all, and a relay answers it with no events. A verifier that handles only stamps queries with a §7.1 filter (`#t`, or `#d` with a full `oc-stamp:<id>`) and discards any event whose envelope `kind` is not `stamp`. `#t: ["oc-stamp"]` returns stamps from conforming publishers, but anyone can set any tag, so the `kind` check still applies.

> **Errata (2026-10-20).** This paragraph said a verifier "MUST filter Nostr queries by `#d` (e.g., `["oc-stamp:"]` prefix match)". Relays match tag values exactly, so that filter returned nothing on every relay, and a client reading the empty answer as "no stamps" was wrong without any error to show it.

Other family kinds in this range: 30078 = OC Attest, OC Lock, OC Pledge and OC Chat, told apart by the `d` tag, which for an OC Attest attestation is its bare id; 30080–30082 = OC Vote; 30084 = OC Agent action; 30085 = OC Agent revocation. The [family registry](https://ochk.io/docs/ecosystem/nostr-kind-30078) lists every kind and prefix.

```
event.kind       = 30083
event.tags       = [
  ["d", "oc-stamp:" || id],
  ["t", signer.address],
  ["t", content.hash],
  ["t", "oc-stamp"]
]
event.content    = <envelope as JSON; SHOULD be its canonical JSON (§5)>
event.pubkey     = ephemeral_nostr_pubkey (any Nostr key)
event.created_at = unix_seconds
```

Discovery tags are `t` tags because relays index only single-letter tag names (NIP-01); a filter on a multi-letter tag returns nothing, and some relays (strfry) close the subscription outright. Publishers MAY add further tags. Tags are unsigned relay metadata: a verifier MUST NOT rely on them and reads the address and hash from the envelope in `content`.

`event.content` is the envelope as JSON. A publisher SHOULD write its canonical JSON (§5). A reader MUST parse the content and recompute the id from the envelope's fields (§3.1, §8 step 3), and MUST NOT hash the bytes of `event.content`: an envelope on a relay can differ from its canonical JSON in key order, whitespace or the final LF and still be the same envelope.

The Nostr event `pubkey` has no relationship to the Bitcoin identity — the authenticity of the stamp is proven by the BIP-322 signature inside the envelope, not by the Nostr author. A fresh ephemeral Nostr keypair SHOULD be derived per-publish:

```
nostr_sk := HKDF(ikm=random(32), salt="oc-stamp/v1/nostr-key", info=id, L=32)
```

Clients SHOULD publish to at least three relays from a diverse set. The reference app uses `relay.ochk.io`, `nos.lol`, `relay.primal.net`, `nostr.mom` and `nostr.oxtr.dev`, the default set in `@orangecheck/nostr-core`. A client SHOULD keep publishing a stamp until at least two of the relays readers ask, each asked alone, serve back a copy that verifies, or every one of them does when readers ask fewer than two, and SHOULD NOT report the stamp as published until then.

### 7.1 Discovery queries

By content hash:
```
REQ { "kinds": [30083], "#t": ["sha256:<hex>"] }
```

By signer address:
```
REQ { "kinds": [30083], "#t": ["bc1q…"] }
```

All stamps:
```
REQ { "kinds": [30083], "#t": ["oc-stamp"] }
```

By envelope id:
```
REQ { "kinds": [30083], "#d": ["oc-stamp:<id>"] }
```

A relay match only nominates candidates. A reader MUST check that the envelope's `content.hash` or `signer.address` is the one it asked for, and verify the envelope (§8), before using it.

**Older events.** Earlier drafts of this section specified multi-letter `addr` and `hash` tags, which no relay indexes. The reference app has published `t` tags for the signer address and `oc-stamp` since its first release, but no content-hash tag before 2026-09-24, and it published on kind 30084 before 2026-09-03 (see CHANGELOG). A reader that needs those stamps by content hash queries by signer address or `#t: ["oc-stamp"]` on kinds 30083 and 30084, and matches `content.hash` after fetching.

The d-tag is content-addressed (`oc-stamp:<id>` where `id` is a hash of the canonical message). Kind-30083 is *addressable*: relays replace prior events with the same `(pubkey, kind, d-tag)` tuple. For OC Stamp this is harmless: a "replacement" with the same d-tag must carry the same id, hence the same signed content, or fail verification. A republish with the **same** id and an **upgraded** OTS proof is the common case — see §6.2.

### 7.2 Republishing after upgrade

When an OTS proof is upgraded from pending to confirmed, any party (signer, aggregator, archival crawler) MAY republish the envelope with the updated `ots` field.

When several events carry the same envelope `id` with different `ots`, a verifier MUST choose by verified anchor, never by `upgraded_at`: `ots` sits outside the signature, and whoever republishes sets `upgraded_at`, `block_height` and `block_hash`.

1. Verify each candidate (§8), checking its anchor per §6.3.
2. For each candidate, the height that counts is that of the earliest Bitcoin attestation in its proof that the verifier itself walked to a checked block header. The declared `block_height` is ignored where it disagrees.
3. Among candidates with a verified anchor, take the one with the lowest such height: the earliest block that proves the `id` existed.
4. If no candidate's anchor verifies, none is confirmed. A declared anchor counts only as claimed, and a pending one as pending.

Every candidate carries the same signed fields, so the choice never changes who signed or what was signed. One `id` submitted to two calendars can honestly anchor in two different blocks; its priority is the earlier one that checks out.

Copies are never collapsed by `id` before this: a stamp's `id` covers neither its BIP-322 signature nor its OTS proof, so a reader considers each copy and uses one that verifies (§8), and a copy that fails never takes the place of one that passes.

> **Errata (1.0.5).** This section chose by the latest `upgraded_at`. It now chooses by verified anchor.

### 7.3 Reading relay replies

The §7.1 filters use only `#d` and `#t`, the tag names relays index. A client MUST NOT filter on a multi-letter tag name, and MUST NOT pass a prefix as a tag value.

A relay has **answered** a query only when it sent `EOSE` for that subscription and every event it returned satisfies the filter as sent. Any other outcome means the client has **not heard back** from that relay:

- a `CLOSED` for the subscription, or a `NOTICE` reporting an error;
- the connection failing or closing before `EOSE`;
- no `EOSE` before the client's deadline;
- an event that does not satisfy the filter, which shows the relay did not apply it.

Not hearing back MUST NOT be treated as evidence that no stamp exists. A reader MAY report that no stamp matches only from relays that answered, and only for stamps carrying the tag it asked for (see "Older events", §7.1). If no relay answered, the reader has not looked, and MUST NOT report that the content is unstamped. An event a relay returns is a candidate, never a verdict: check it against what you asked for and verify it (§8) before using it. A reader MUST also verify each event under NIP-01 (its `id` is the SHA-256 of its serialized fields, and its `sig` verifies for its `pubkey`) before it merges or deduplicates answers across relays, and drop one that fails, so it never takes the place of another relay's copy.

> **Errata (2026-10-20).** This section is new. The rule matches OC Agent `SPEC.md` §10.4.

## 8. Verification algorithm

A **full verification** of a stamp envelope produces one of:

- `OK { id, signer, content, signed_at, anchor }` — all checks passed.
- A `LockError`-style code (see §10).

### 8.1 Algorithm

Given an envelope `E` and optionally a block headers source:

1. **Version check.** If `E.v !== 1` → `E_UNSUPPORTED_VERSION`.
2. **Shape check.** Every required field (§4.1) present and typed correctly; else `E_MALFORMED`.
3. **Canonical consistency.** Reconstruct the canonical message from (`E.signer.address`, `E.content.hash`, `E.content.length`, `E.content.mime`, `E.signed_at`). Compute `id' = H(canonical_message)`. If `hex(id') !== E.id` → `E_BAD_ID`.
4. **Signature verify.** Verify `E.sig.value` under BIP-322 as a signature by `E.signer.address` over the ASCII string `E.id`. If invalid → `E_BAD_SIG`.
5. **Anchor verify.** If `E.ots` is present and `E.ots.status === "confirmed"`:
   a. Parse `E.ots.proof`.
   b. Walk the Merkle path from `id` to the declared block's Merkle root.
   c. Fetch the block header at `E.ots.block_height` (or use the provided headers bundle). If it does not hash to `E.ots.block_hash`, or its Merkle root differs from the walked root → `E_BAD_ANCHOR`.
   d. If the header cannot be read (the source fails or does not answer), the anchor is **unchecked**: report the envelope as signed, claiming an anchor at `E.ots.block_height`, and check again later. `E_BAD_ANCHOR` is reported only after the header has been read.
6. **Content check.** If the caller has the content bytes, compute `H(bytes)` and compare to `E.content.hash`. If mismatch → `E_BAD_CONTENT`.
7. **Stake check (optional).** If the caller has a stake policy: if `E.stake` is absent → `E_STAKE_UNMET`. Otherwise resolve `E.stake.attestation_id` against current chain state (for example `@orangecheck/sdk#verify`) and require all of:
   a. the attestation resolves, and its id is `E.stake.attestation_id`;
   b. the attestation's address equals `E.signer.address`, or is a wallet linked to it now (below);
   c. its resolved sats bonded and days unspent meet the caller's threshold.
   The declared `sats_bonded` / `days_unspent` are ignored. If any check fails → `E_STAKE_UNMET`. `stake` is unsigned (§2), so (b) is what stops another address's attestation from being attached to a stamp.

   **A linked wallet (optional).** No money is kept at an orangecheck account's identity address, so its own attestation weighs nothing. A verifier MAY accept in (b) an attestation by a wallet address linked to `E.signer.address` under OC Attest [KEY-HOLDER.md](https://github.com/orangecheck/oc-attest-protocol/blob/main/KEY-HOLDER.md) §8.1 (a proposal): the wallet's link, asked about now, is to `E.signer.address`, and its verdict is accept. The verifier reads the records under both addresses itself and refuses on anything short of accept, a read that did not reach the floor included. Only the holders of both keys can make a link, so (b) still stops a stranger's attestation. A verifier that does not read wallet links refuses such an attestation, as before.
8. **Key holder (optional).** A verifier MAY judge step 4's signature for `E.signer.address` under OC Attest [KEY-HOLDER.md](https://github.com/orangecheck/oc-attest-protocol/blob/main/KEY-HOLDER.md) 1.0-draft-14 §8 (a proposal), the rule for an address whose identity key orangecheck may hold. It reads the address's key-holder records (KEY-HOLDER §9) from the relays it asks for stamps (§7), as §7.3 reads them, to the read floor of KEY-HOLDER §7, and judges the signature with no evidence. Step 5's anchor is not evidence: it covers the id, which leaves the signature out, so it shows only that the stamped text existed by its block (§8.2).
   a. A refusal → `E_KEY_HOLDER_REFUSED`.
   b. An unread key holder (a read short of the floor, or any other case KEY-HOLDER §8 reads as unread) leaves the envelope signed and its key holder unchecked. Report it so, and check again later, as step 5d does for a header that could not be read. It is never `E_KEY_HOLDER_REFUSED`.
   c. An address with no record is plain Bitcoin, and the step accepts it.

   A verifier that skips this step MUST NOT report the key holder as checked. From the next major version of this spec, the step is a MUST.

A **minimal verification** skips steps 5 (anchor), 6 (content bytes), 7 (stake) and 8 (key holder) and reports the envelope as "authentic but not anchored / content not checked / key holder not checked." This is the right mode for offline readers that only care about authorship.

### 8.2 What verification guarantees

A stamp that passes full verification proves:

| Check | Guarantee |
|---|---|
| `E_BAD_ID` clean | The canonical message reconstructs to the declared id. |
| `E_BAD_SIG` clean | The holder of `E.signer.address` at signing time authorized the canonical message. |
| `E_BAD_ANCHOR` clean | The envelope id existed before the block at `E.ots.block_height`. |
| `E_BAD_CONTENT` clean | The bytes the caller examined are the bytes the signer attested to. |
| `E_STAKE_UNMET` clean | An attestation signed by the signer's address, or by a wallet linked to it now, meets the caller's stake policy at verification time. It says nothing about the stake when the stamp was signed. |
| `E_KEY_HOLDER_REFUSED` clean | The signer's key-holder records, read to their floor, do not refuse the signature (§8.1 step 8). A stamp carries no evidence of when it was signed, so this is the address's verdict as its records stand at verification time. |

Anyone, anywhere, anytime can run this algorithm offline given the envelope, a block headers snapshot and, for step 8, the signer's key-holder records from relays. **No ochk.io endpoint is required or consulted at verify time.**

## 9. Versioning

`envelope.v` is an integer. Future incompatible changes increment it. Clients MUST reject envelopes whose `v` they do not support. Minor additions (new optional `stake` subfields, new OTS status values, new Nostr discovery tags) are handled by unknown-field tolerance (§4.3).

## 10. Errors

Client errors MUST use these codes. Users see short human-readable messages; logs see the code.

| Code | Meaning |
|---|---|
| `E_UNSUPPORTED_VERSION` | Envelope `v` is unknown. |
| `E_MALFORMED` | Envelope shape / field types / required fields invalid. |
| `E_BAD_ID` | Reconstructed canonical message does not hash to the declared `id`. |
| `E_BAD_SIG` | BIP-322 signature did not verify. |
| `E_BAD_ANCHOR` | OTS proof does not chain to the declared Bitcoin block header, once that header has been read. A header that could not be read leaves the anchor unchecked (§8.1 step 5d). |
| `E_NO_ANCHOR` | Policy requires a confirmed OTS anchor; envelope has `pending` or missing `ots`. |
| `E_BAD_CONTENT` | Provided content bytes hash does not match `content.hash`. |
| `E_STAKE_UNMET` | Signer's OrangeCheck attestation does not meet the caller's threshold. |
| `E_KEY_HOLDER_REFUSED` | OC Attest KEY-HOLDER.md §8 refuses the signature for `signer.address` (§8.1 step 8). A key holder that could not be read is never this code. |
| `E_CALENDAR_UNREACHABLE` | Upgrade path required a calendar fetch that failed. |

## 11. Security model

### 11.1 What OC Stamp proves

- **Authorship.** Under the BIP-322 assumption, only the holder of `signer.address`'s private key could have produced `sig.value`.
- **Priority.** Under the Bitcoin consensus assumption, the envelope id existed on or before the block at `ots.block_height` (confirmed anchors only).
- **Integrity.** Any tampering with `content.hash`, `content.length`, `content.mime`, `signed_at`, or `signer.address` invalidates `id` and therefore `sig.value`.
- **Stake (when declared and re-verified per §8.1 step 7).** At the moment a verifier resolves `stake.attestation_id`, the attestation was signed by `signer.address`, or by a wallet linked to it then (§8.1 step 7), and its bond holds against current chain state.
- **Key holder (when checked per §8.1 step 8).** As the signer's key-holder records stand at verification time, its key is the user's, or no record names it.

### 11.2 What OC Stamp does NOT prove

- **Recency.** Signing timestamps are self-declared. The signer can set `signed_at` to any value; only the OTS anchor proves the id existed *before* a specific block. A stamp with `signed_at: 2020-01-01` anchored in 2026 proves priority relative to the 2026 block, not the 2020 date.
- **Uniqueness.** The signer may sign the same content twice with different `signed_at`. Verifiers interested in "first stamp" MUST compare anchor block heights, not `signed_at`.
- **Content liveness.** `content.ref` may 404. The hash is authoritative; the pointer is a convenience.
- **Sender anonymity.** `signer.address` is plaintext. If anonymity is required, sign from a fresh address — but you lose any stake signal and any identity continuity.
- **Post-quantum confidentiality / authenticity.** secp256k1 breaks under a sufficiently large quantum computer. There is no PQ layer in v1.
- **Who held the key when a stamp was signed.** A stamp carries no anchor of its own signature (§8.2), so §8.1 step 8 judges it as the address stands at verification time. A stamp made while orangecheck held an address's key is accepted once that address's takeover exists. That key signs nothing but its own binding, so such a stamp is misconduct, the residual OC Attest KEY-HOLDER.md §10 names.

### 11.3 Trust assumptions

- **Bitcoin's security model holds.** ECDSA / Schnorr over secp256k1 remains unforgeable at current parameter sizes.
- **BIP-322 is implemented correctly** by both signing and verifying clients. Implementations should pin a verifier to a version known to handle each address type in §2 (P2WPKH, P2SH-P2WPKH, P2TR, P2PKH); test vectors v10–v13 carry one real signature for each. `@orangecheck/bip322`, the verifier the reference packages use, checks a P2TR signature on the key path only and does not check P2WSH.
- **OTS calendars do not backdate.** Calendars cannot anchor an id to a block earlier than the one they submitted into; a collusion between a calendar and a Bitcoin miner to backdate would require rewriting the chain. Using multiple independently-operated calendars further reduces the risk.
- **Bitcoin block headers are available to the verifier.** Full nodes, SPV clients, and pre-computed header bundles all suffice.

### 11.4 Aggregator trust

The aggregator is **liveness-scoped**:

- An aggregator that refuses service — the client submits directly to the calendar.
- An aggregator that loses ids before submission — the client's envelope is signed but never anchored; re-submission is idempotent.
- An aggregator that delays the pending proof — the client can fetch the calendar directly.

The aggregator cannot:

- Forge envelopes (it would need the signer's Bitcoin key).
- Backdate envelopes (it would need to break OTS or Bitcoin).

The aggregator, like anyone who relays an envelope, can strip, add or swap the `stake` reference, which is outside the `id` (§2). A verifier that follows §8.1 step 7 rejects an attestation by any address but the signer's or a wallet linked to it, and treats a stripped one as no stake.

## 12. Compliance checklist

A client is OC Stamp v1 compliant if and only if:

- [ ] Produces canonical messages byte-for-byte per §3.1 for identical inputs
- [ ] Computes `id = H(canonical_message)` and serializes as lowercase hex
- [ ] Produces envelopes with all required fields per §4.1
- [ ] Signs the hex form of `id` via BIP-322 (§4.5)
- [ ] Canonicalizes envelopes per §5 (RFC 8785)
- [ ] Submits `id` (raw 32 bytes) to OTS calendars per §6.1
- [ ] Parses and upgrades OTS proofs per §6.2
- [ ] Verifies OTS anchor against Bitcoin block headers per §6.3 when `status === "confirmed"`
- [ ] Verifies sender BIP-322 signatures before trusting envelope contents
- [ ] Queries relays with the §7.1 filters only, whole values in `#d` and `#t`, and treats a relay that did not answer as not heard back, per §7.3
- [ ] When it enforces a stake policy, re-resolves `stake` and requires the attestation's address to equal `signer.address`, or to be a wallet linked to it under OC Attest KEY-HOLDER.md §8.1, per §8.1 step 7
- [ ] When it checks the key holder, judges step 4's signature under OC Attest KEY-HOLDER.md §8 with no evidence, and reports an unread key holder as unchecked, never refused or checked, per §8.1 step 8
- [ ] Produces error codes per §10
- [ ] Rejects unknown `v` values; preserves unknown fields on relay
- [ ] Passes every committed test vector in [`test-vectors/`](./test-vectors/)

## 13. Registry for extensions

Fields with extensible values use a short registry documented here. Implementations that encounter an unknown value MUST NOT reject the envelope on that basis alone (unknown-field tolerance, §4.3); they MAY log a warning.

| Field | Current values | Reserved for |
|---|---|---|
| `signer.alg` | `bip322` | Future: `bip340-schnorr-direct`, `pq-hybrid` |
| `sig.alg` | `bip322` | Same as `signer.alg` |
| `ots.status` | `pending`, `confirmed` | Future: `orphaned` (anchor block reorganized out) |
| `content.ref` URI schemes | `ipfs://`, `ipns://`, `https://`, `http://`, `magnet:` | Any IANA-registered URI scheme |
| `content.mime` | Any RFC 6838 media type | same |

New values are allocated by PR to this spec. Vendor-specific experimental values SHOULD use a `x-vendor/` prefix until standardized.

## 14. Future work (non-normative)

v1 explicitly does NOT solve:

- **Post-quantum authenticity.** secp256k1 breaks under a sufficiently large quantum computer. A v2 would add a SLH-DSA or ML-DSA signature alongside BIP-322.
- **Multi-signer stamps.** One envelope signed by multiple Bitcoin addresses (e.g., m-of-n committee sign-off). Trivial to express as multiple `sig` entries; deferred until a concrete use case.
- **Revocation semantics.** A signer can publish a "retract `id:X`" stamp, but v1 does not standardize how verifiers consume revocation feeds. Deferred.
- **Confidential content.** Stamps are public by construction. For confidentiality, seal content with [OC Lock](https://github.com/orangecheck/oc-lock-protocol) and stamp the sealed envelope's hash. Compose, don't extend.
- **Batched witness stamps.** Attest to a Merkle root over many other stamps for aggregator efficiency. The math is trivial; the spec work is deferred.
- **Anchor-reorg handling.** If the anchor block at `ots.block_height` is reorganized out, the stamp loses its anchor and needs re-upgrade against the new chain tip. v1 trusts that the confirmation depth at upgrade time was sufficient (typically ≥6 blocks from the OTS calendar's perspective).

## 15. IANA / external identifiers

- Nostr event kind: **30083** (addressable, general replaceable range). Co-claimed with OC Agent (delegations); the `d` tag namespace `oc-stamp:*` is claimed by this spec, while `oc-agent-del:*` is claimed by OC Agent. See §7 for verifier disambiguation rules.
- File extension: `.stamp`
- MIME type: `application/vnd.oc-stamp+json` (self-allocated; not IANA-registered as of this writing).

## 16. Acknowledgements

OC Stamp stands on the shoulders of [OpenTimestamps](https://opentimestamps.org) and credits **Peter Todd** and the OTS contributors unreservedly. OTS is the anchoring layer; we compose with it, we do not rebuild it.

---

End of specification.
