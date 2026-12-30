# CE-PROTOCOL-MERGE-1.0 — Open Conflict Resolution, Scoped Namespace Arbitration & Multi-Network Mesh Merge Standard

- **Protocol ID:** `CE-PROTOCOL-MERGE-1.0`
- **Reference Cell:** `cell:ce.merge@1.0.0` (`ce://merge`)
- **Capability Discovery:** `TRANA-CAP-CONTENT-1.0` (`/.well-known/ce-capability.json`, `/api/trana/catalog`)
- **Security Baseline:** `CE-SCOPE-20` + 4 Personal-Signature Passkey Locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend` -> `ce://approve`)
- **License:** `MIT OR Apache-2.0`
- **Status:** Active Reference Standard (v1.0.0)

---

## 1. Purpose & Design Invariants

An open, agentic-native internet (`ce://`) cannot rely on a single global registrar, central gatekeeper, or "last-writer-wins" overwrite semantics. Any person, organization, or autonomous community must be able to publish capabilities, contribute updates, resolve disagreements, and connect sovereign `ce-scale` meshes cleanly without corrupting anyone else's namespace or leaking private organizational capabilities.

`CE-PROTOCOL-MERGE-1.0` defines three composable, fail-closed mechanisms enforced identically by humans, browsers, and autonomous agents:

1. **Zero-Squatting Scoped Addressing** — canonical publisher-bound URIs and content-addressed BLAKE3 CIDs separated cleanly from local/org convenience aliases.
2. **Deterministic 3-Way CRDT / Merkle-DAG Conflict Resolution** — commutative, associative, idempotent merges for non-conflicting updates, paired with first-class signed `ConflictEnvelope` objects and three explicit resolution paths (local policy, side-by-side fork preservation, or `ce://trana` community governance).
3. **Multi-Network Mesh Merge Protocol (Bidirectional Attenuated Federation Bridge)** — explicit cross-mesh bridge grants enforcing `CE-SCOPE-20` isolation (`OwnerPrivate` and `OrgInternal` strictly NEVER cross a network merge) with instant 1-command unmerge/revocation.

### Core Protocol Laws (Fail-Closed)
- **Law 1 (Pure `ce://` Only):** Internal loopback router addresses, raw `http://`/`https://` URIs, path traversal (`..`), and embedded secret patterns are unconditionally rejected.
- **Law 2 (Zero Silent Clobber):** Two publishers claiming the same short slug (`maps`) NEVER overwrite each other. Ambiguous short names fail closed (`DisambiguationRequired`) unless resolved by explicit local/org policy.
- **Law 3 (Algebraic Merge Determinism):** Given identical inputs `(base, A, B)`, every conforming node MUST produce the exact same BLAKE3 `root_cid` and identical `ConflictEnvelope` digests regardless of arrival order:
  - Commutativity: `merge(base, A, B).root_cid == merge(base, B, A).root_cid`
  - Idempotency: `merge(base, A, A).root_cid == root_cid(A)`
  - Associativity (clean updates): `merge(base, merge(base, A, B), C).root_cid == merge(base, A, merge(base, B, C)).root_cid`
- **Law 4 (`CE-SCOPE-20` Hard Mesh Firewall):** `OwnerPrivate` and `OrgInternal` capabilities MUST return `403 ScopeLeakBlocked` both at bridge creation time and at cross-mesh dispatch time.
- **Law 5 (Four Passkey Locks Are Non-Delegable Across Bridges):** `Pay`, `SignLegal`, `PermanentDelete`, and `ExternalSend` fail closed (`403 PasskeyLockRequired`) across any mesh bridge and route to `ce://approve`.

---

## 2. Pillar 1 — Zero-Squatting Scoped Addressing

### 2.1 Canonical URI Grammar

Every published capability on `ce://` has two immutable canonical identifiers:

| Identifier Type | Format | Example | Properties |
|---|---|---|---|
| **Publisher-Bound Canonical URI** | `ce://<slug>@<pub16>` | `ce://maps@a1b2c3d4e5f60708` | Globally unique per publisher key; zero squatting; human-readable slug |
| **Content-Addressed Bundle CID** | `ce://cid/<blake3-64hex>` | `ce://cid/7f9c...e21a` | Cryptographically immutable snapshot; deterministic verification & rollback |
| **Local / Org Convenience Alias** | `ce://<slug>` | `ce://maps` | Scoped strictly to local device or org `AliasTable`; never globally authoritative |

**Validation Rules (Fail-Closed):**
- `<slug>`: `3..=40` lowercase ASCII characters (`^[a-z][a-z0-9-]{2,39}$`), no consecutive `--`, no trailing `-`.
- `<pub_key>`: `16..=64` lowercase hexadecimal characters representing the publisher's Ed25519/BLAKE3 key fingerprint; canonical short prefix `<pub16>` uses the first 16 hex characters.
- `<blake3-64hex>`: exact 64 lowercase hex characters (`std.hash.blake3` over canonical domain-separated payload).
- Any input containing loopback router patterns, `http://`, `https://`, `..`, control characters, or secret prefixes (`sk-`, `ghp_`, `AKIA`, `BEGIN PRIVATE KEY`, `AGE-SECRET-KEY`, `Bearer `) MUST fail closed before state mutation.

### 2.2 Local & Organizational Alias Arbitration (`AliasPolicy`)

When an application, browser, or agent resolves a short name `ce://<slug>`:

1. **Single Publisher Binding:** Resolves immediately to `ce://<slug>@<pub16>` with `disambiguated = false`.
2. **Multiple Publisher Bindings (Collision):** Evaluated according to the caller's configured `AliasPolicy`:
   - **`FailOnCollision` (Strict Default):** Fails closed with `DisambiguationRequired`. The caller or UI presents the sorted list of canonical candidates (`ce://maps@<pubA>`, `ce://maps@<pubB>`) so the user/org chooses explicitly.
   - **`PreferTrustedPublisher`:** Checks the local `trusted_publishers` allowlist. If **exactly one** colliding binding matches a trusted publisher, resolves to that canonical URI with `disambiguated = true`. If zero or multiple trusted publishers collide, fails closed with `DisambiguationRequired`.
   - **`PreserveAllScoped`:** Returns all colliding canonical URIs sorted lexicographically alongside a deterministic `resolution_cid`, allowing multi-provider panels (such as federated maps, search, or marketplaces) to mount both side by side.

---

## 3. Pillar 2 — Deterministic 3-Way CRDT / Merkle-DAG Conflict Resolution

### 3.1 Canonical Record Model (`ScopedBinding`)

Each state leaf in a catalog, knowledge graph, or capability registry carries:

```json
{
  "slug": "maps",
  "publisher_key": "a1b2c3d4e5f60708a1b2c3d4e5f60708",
  "canonical_uri": "ce://maps@a1b2c3d4e5f60708",
  "cid_uri": "ce://cid/<64-hex-blake3>",
  "scope": "PublicOpenSource",
  "schema_ver": 1,
  "value_body": "{\"tile_layer\":\"nordic-v2\"}",
  "value_cid": "<64-hex-blake3>",
  "lamport_ts": 12,
  "parent_cid": "<64-hex-blake3-or-genesis>",
  "record_cid": "<64-hex-blake3>"
}
```

### 3.2 Three-Way Merge Algorithm (`merge_catalogs_3way(base, left, right)`)

Keys are indexed by canonical merge key (`slug` for shared logical slots; `(slug, publisher_key)` for independent publisher lanes). For every key present across `base`, `left`, and `right`:

1. **Disjoint Addition (`base = None`):**
   - Only `left` present -> include `left` (clean).
   - Only `right` present -> include `right` (clean).
   - Both `left` and `right` present with identical `(value_cid, schema_ver)` -> include canonical winner (clean, idempotent convergence).
   - Both `left` and `right` present with distinct `value_cid` or incompatible `schema_ver` -> emit `ConflictEnvelope` (canonical ordering of candidates by `(publisher_key, value_cid)`).
2. **Single-Side Update (`base = Some(B)`):**
   - `left == B` and `right != B` -> fast-forward to `right` (clean).
   - `right == B` and `left != B` -> fast-forward to `left` (clean).
   - `left == right` (identical `value_cid` and `schema_ver`) -> converge cleanly to canonical record.
3. **True Semantic Conflict (`base = Some(B)`, `left != B`, `right != B`, `left != right`):**
   - Check causal ancestry: if `left.parent_cid == right.value_cid` and `left.schema_ver == right.schema_ver`, `left` strictly supersedes `right` (clean fast-forward); symmetrically for `right.parent_cid == left.value_cid`.
   - Otherwise, emit a deterministic, content-addressed **`ConflictEnvelope`**:
     - Reason is `IncompatibleSchemaVersion` when `left.schema_ver != right.schema_ver`, else `ConcurrentDistinctValues`.
     - Candidates are sorted canonically by `(publisher_key, value_cid)` so `envelope_cid` is strictly identical under `merge(base, A, B)` and `merge(base, B, A)`.
     - Both candidates remain intact in the envelope; zero contributor data is discarded.
4. **Merkle Root Computation (`root_cid`):**
   - Sort `merged_records` by `(slug, publisher_key, value_cid)` and `conflicts` by `envelope_cid`.
   - Compute `root_cid = BLAKE3("ce-merge-root-v1|" + canonical_records + "|" + canonical_conflicts)`.

### 3.3 Explicit Conflict Resolution Modes (`ResolutionReceipt`)

Every open `ConflictEnvelope` resolves through one of three auditable modes, producing a signed `ResolutionReceipt`:

| Mode | Behavior | When to Use |
|---|---|---|
| **`LocalPolicyPreference`** | Selects the candidate matching a locally trusted publisher (`preferred_publisher`), leaving remote peers free to hold their own preference | Org-local overrides, private defaults, zero global consensus delay |
| **`SideBySideForkPreservation`** | Preserves BOTH candidates simultaneously under publisher-scoped URIs (`ce://<slug>@<pubA>` and `ce://<slug>@<pubB>`) | Open ecosystems, competing plugins/themes/maps, zero lost work |
| **`CommunityGovernanceTrana`** | Escalates `envelope_cid` to `ce://trana/vote/<conflict_id>` (`trana.vote`); requires a non-empty verified `trana_vote_cid` tally receipt before applying the community winner | Shared commons registries, protocol defaults, community-curated indexes |

---

## 4. Pillar 3 — Multi-Network Mesh Merge Protocol (Federation Bridge)

Two sovereign `ce-scale` networks (for example `net:nordic-org` and `net:kenya-org`, or `net:community-x` and `net:global-commons`) merge capabilities **without** surrendering sovereignty or exposing private internal tools.

### 4.1 Bidirectional Attenuated Bridge Grants (`BridgeGrant`)

A network merge consists of explicit, scoped `BridgeGrant` objects (one per direction for asymmetric control, or paired for bidirectional sync):

```json
{
  "bridge_id": "brg-0001",
  "source_net": "net:nordic-mesh",
  "target_net": "net:commons-mesh",
  "allowed_scopes": ["FederatedShared", "PublicOpenSource"],
  "allowed_slugs": ["maps", "weather-lab"],
  "rights": ["CatalogRead", "CapInvoke", "ConflictPropose"],
  "issued_at_s": 1798589000,
  "expires_at_s": 1798675400,
  "parent_bridge_id": "",
  "depth": 0,
  "revoked": false,
  "bridge_cid": "<64-hex-blake3>"
}
```

### 4.2 `CE-SCOPE-20` Boundary Enforcement Matrix

| Capability Scope | Allowed in `BridgeGrant`? | Cross-Mesh Dispatch Result |
|---|---|---|
| `OwnerPrivate` | **HARD REJECTED** (`ScopeLeakBlocked`) | `403 ScopeLeakBlocked` — NEVER crosses a mesh merge |
| `OrgInternal` | **HARD REJECTED** (`ScopeLeakBlocked`) | `403 ScopeLeakBlocked` — NEVER crosses a mesh merge |
| `FederatedShared` | Allowed (explicit slug allowlist required) | `200 Allowed` iff slug in `allowed_slugs` AND right granted AND unexpired/unrevoked; else `403 ScopeLeakBlocked` |
| `PublicOpenSource` | Allowed | `200 Allowed` iff bridge active AND right granted |

### 4.3 Mathematical Attenuation & Transitive Depth Cap

A network holding `BridgeRight.BridgeDelegate` may attenuate a bridge for a sub-team or partner mesh (`attenuate_bridge_grant`):
- `child.depth = parent.depth + 1` MUST satisfy `child.depth <= 5`.
- `child.allowed_scopes` MUST be a subset of `parent.allowed_scopes` (and never include private scopes).
- `child.allowed_slugs` MUST be a subset of `parent.allowed_slugs`.
- `child.rights` MUST be a subset of `parent.rights`.
- `now_s < child.expires_at_s <= parent.expires_at_s`.
- Any widening attempt fails closed with `EscalationDenied`.

### 4.4 Instant 1-Command Unmerge & Cascading Revocation

Revoking `bridge_id` (`revoke_bridge`):
1. Marks `bridge.revoked = true` and appends `bridge_id` to `revoked_bridge_ids`.
2. Immediately invalidates all descendant attenuated bridges whose ancestry includes `bridge_id`.
3. Subsequent cross-mesh dispatch fails closed immediately with `403 RevokedBridge`.
4. Local bindings, local alias tables, and historical conflict receipts in both networks remain 100% intact and operational offline.

---

## 5. Conformance & Verification Requirements

Any implementation claiming conformance to `CE-PROTOCOL-MERGE-1.0` MUST pass:
1. **Zero-Squatting Collision Proof:** Two publishers registering identical `<slug>` produce distinct canonical URIs and zero silent overwrite.
2. **Algebraic CRDT Proof:** BLAKE3 `root_cid` equality for commutativity (`A⊕B == B⊕A`), idempotency (`A⊕A == A`), and 3-way associativity (`(A⊕B)⊕C == A⊕(B⊕C)`).
3. **Conflict Lifecycle Proof:** Semantic value and schema conflicts generate identical `ConflictEnvelope` digests across arrival orders and resolve cleanly via all 3 modes (with `CommunityGovernanceTrana` failing closed when `trana_vote_cid` is absent).
4. **CE-SCOPE-20 Firewall & Revocation Proof:** `OwnerPrivate`/`OrgInternal` rejected with `ScopeLeakBlocked`; passkey locks (`Pay`, `SignLegal`, `PermanentDelete`, `ExternalSend`) rejected with `PasskeyLockRequired`; escalation attempts rejected with `EscalationDenied`; instant revocation severs parent and child bridges immediately (`RevokedBridge`).
5. **Transport & Publishing Hygiene:** Exposes `TRANA-CAP-CONTENT-1.0` (`/.well-known/ce-capability.json` + `/api/trana/catalog`), passes `ce-scale-deploy verify merge --json` (`fail_closed_pqc: true`), and passes `ce-http-expose check` (`0` secrets, `0` leaks).
