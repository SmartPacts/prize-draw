# Verify this yourself

Four checks and one warning, in increasing order of what they prove. None of them needs a key, an account, or our
permission, and none of them sends a transaction.

If any of this disagrees with what you read elsewhere in this repository — **trust the chain, not
this repository.**

---

## 1. The chain is running this code

This is the one that matters, and for this contract it is unusually direct: **the module stored on
chain is the `(module …)` form of the file in `pact/modules/`, verbatim, comments and all.** There
is no stripped "deploy variant" to reconcile. What this check does not cover: the lines before and
after that form — the header, the `namespace` line, a load-time admin check and the footer that
creates the tables (in an upgrade, it requires the `"calendars"` flag and creates only that table
when it is `true`) — ran once, in the transaction that deployed it, and none of that is stored. The
transaction that put the current code on chain (the third upgrade, block 7468447, §5) carries this
file, every character of it, followed by one read-only call,
`(n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw.get-calendar "")`, whose answer is the
transaction's result — it shows the new table existed when the transaction ended. Anyone can read
both from the block's payload.

Two commands. Read both scripts first — they are short, and they only make a read-only `/local`
request. Pass any node URL you trust as an argument; the default is a public community node.

```bash
python3 .github/scripts/fetch-onchain.py > /tmp/onchain.pact
python3 .github/scripts/compare-onchain.py /tmp/onchain.pact
```

Expected output, measured 2026-12-06 after the third upgrade:

```
VERBATIM: the 81527 characters the chain runs appear exactly, in order, in
          pact/modules/prize-draw.pact, from character 7773.
          Outside them: 7773 characters before the (module …) form (header comments, the
          namespace line and a load-time admin check) and 901 after it (the
          create-table footer). Those ran once in the deploy transaction; they are not stored.
```

(Measured on the earlier versions: 69761 characters from character 7241 on 2026-09-19; 65450 from
character 7632 on 2026-09-30; 71362 from character 7773 on 2026-10-02.)

**Why it is two scripts and not a `curl`.** A Pact command carries its own hash, the node checks
that hash against the exact command *bytes*, and re-serialising the JSON changes those bytes — so
the request has to be built and hashed in one place. `fetch-onchain.py` does that (blake2b-256,
base64url, unpadded) and nothing else.

**The comparison fails closed.** `"" in anything` is True, so a truncated or failed fetch could
otherwise read as a pass; `compare-onchain.py` refuses to compare anything under 60,000 characters
and says so. You can check that yourself: run it against an empty file and it must refuse, and
change one character of the fetched file and it must report a mismatch. Both were verified when
this was written.

## 2. 🔴 Do NOT verify by comparing module hashes

A Pact 5 module hash covers the module's **dependencies' hashes**, not only its own code. The test
suite here loads a vendored snapshot of `coin`; mainnet runs a different `coin`. So a hash computed
locally will **never** equal the hash mainnet reports, and a mismatch tells you nothing about the
code.

We learned this the expensive way — on deploy day, against a value we had carried in our own
documents for weeks. The hash on chain is `Cp_QhQgdvHLWvtSeHQnfDTpqyUN00yR5bLBfA9oscI4` since the
upgrade of 2026-12-06 (it was `iOQQPMLIE-2igYcP1AX3qWqVeNImhjVRi4s33CVPiEU` from 2026-10-02,
`ROPuVZ3uzJ2LOLdW-18obFpmmg7XehIV_sQ5H7Taw-s` from 2026-09-30 and
`r1ecwafNL89gBUcstQ5GY4edqGOXq3HMWied_rOOhaI` before that); compare it with
what `describe-module` reports if you like, but the check in §1 is the one that means something.

To read it from the chain, change `'code` to `'hash` in `fetch-onchain.py`.

## 3. The tests pass on your machine, not just ours

Install [Pact 5.4ce](https://github.com/kda-community/pact-5), then:

```bash
cd pact/tests && ./run-tests.sh
```

Every suite is scored by **exit code**. This matters more than it sounds: a later hard error in a
Pact REPL suppresses earlier `FAILURE` lines, so a broken assertion can leave a transcript that
looks clean. Grepping for `FAILURE` is not a test result; an exit code is.

The runner also fails if `or`, `and` or `+` is ever given more than two operands, if any
`expect-failure` in the suites was written with too few arguments to say *why* it expected the
failure (that checker tests itself on a known sample first, so it cannot pass by scanning nothing),
if the frozen-module fixture is anything other than this module with its governance body
replaced, and if either inverted control — the third upgrade replayed with its `"calendars"` flag
missing or mistyped — does anything but fail with the module's own refusal.

## 4. The descriptions match the contract

[`docs/PRIZE-DRAW-SPEC.md`](docs/PRIZE-DRAW-SPEC.md) is the engineering statement: every property
it lists names the tests that fail if it is violated, and every function it cites is cited by name
so you can find it in the module.

`docs/PRIZE-DRAW-WHAT-IT-DOES.md` is **generated**, not written by hand, by a script in our
private repository that reads the contract source, the test results and a manifest of which test
backs which promise. That generator is not published, so from here its ✅ marks are our claim, not
something you can re-run — and some of them name tests in internal attack suites that are not
published either. `docs/PRIZE-DRAW-SPEC.md` is the checkable version: every property names the
public test that fails if it is violated, except two that only an internal suite covers, which its
§11 names.

Read it against the module and tell us if you find a sentence the code does not support.

## 5. What was deployed, and who holds the keys

Every line of this record is on chain. The calls are read-only and free, from any node on
mainnet01 chain 2 (for example with `/local` or Chainweaver).

| what | block | request key | gas |
|---|---:|---|---:|
| deploy the module | 7240922 | `5Bc0-gs7RFx-HBuIIVXVAZZ_05OWsNe1XhixZm8Dd1s` | 60,992 |
| `initialize` — names where fees go, once | 7240942 | `TP8zVpAtVFRwtbz0kvz_j2TafiL_JIVAKaXOeAX71H4` | 225 |
| **upgrade in place** — the draw is decided by a drand beacon instead of a block hash; no table or field changed | 7274939 | `qJ_h9Bl4iYHrTk_2PVc37a-Ua82e4lu11pOswqzwZfg` | 101,271 |
| **second upgrade in place** — a ticket purchase states the round and the terms it was signed for, and is refused on any other; no table or field changed | 7279034 | `73n0HFjarozPhK6TMrtYTZyJHZ8SUoYTshBtMumNSdQ` | 66,289 |
| **third upgrade in place** — standing calendars, and a crank share of 0 allowed; one table added (`calendars`), no existing table or field changed | 7468447 | `3vaiK5m0T3Oj0dfUAICCAKURJGBHCSGzRVhGxQRB1lM` | 79,540 |

All five were signed by **two of the three admin keys**, as the admin keyset requires, plus a
separate key that only pays gas. The first upgrade transaction's first form read every game and refused
to proceed if any round was still waiting for its draw (none was: both games were drawn and
retired), so no round opened under the old rules could be settled under the new ones. After it
landed, the code on chain was compared with the transaction's own module form and with this
repository's file, the two earlier rounds were read back unchanged, and `describe-module`'s
`tx_hash` was `qJ_h9Bl4iYHrTk_2PVc37a-Ua82e4lu11pOswqzwZfg`.

The second upgrade carried the module alone: it changes no stored field and no settlement, so a
round selling or scheduled when it landed would have been unaffected (none was). The same checks
were repeated after it landed — code equal to the transaction's module form and to this file, the
two earlier rounds unchanged, `tx_hash` `73n0HFjarozPhK6TMrtYTZyJHZ8SUoYTshBtMumNSdQ` — plus one more:
`terms-digest` returned the constant the test suite pins (`EXPECT-GOLD`).

The third upgrade was signed by the admin keys `3ce46b93…` and `729b3842…` (both in full below) and
carried the module with the transaction data `"calendars": true`, so the same transaction created
the new table, and then read it: its result is `get-calendar` of an empty name, which has none. After it
landed, the code on chain was compared with this file (§1: 81,527 characters, verbatim) and
`describe-module`'s `tx_hash` was `3vaiK5m0T3Oj0dfUAICCAKURJGBHCSGzRVhGxQRB1lM`. One operator
transaction followed, signed by the operator key `3ce46b93…` alone (block 7468467, request key
`ksG12aHOuGmRsea8HFp3GJ2XQIF-R3bTRCptdPJBkig`): it put the four games on standing calendars —
`wednesday-draw`, `pick-100` and `sunday-draw` weekly (period 604,800 s, anchors
2026-12-09T18:00:00Z, 2026-12-11T18:00:00Z and 2026-12-13T18:00:00Z), `month-end` monthly (the last
Sunday of each month, 68,400 s past midnight UTC: 19:00) — and checked each next window in the same
transaction. `get-calendar` returns those rules.

**The keys.** Two keysets govern the module, over the same three public keys:

| keyset | rule | may |
|---|---|---|
| `n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw-admin` | `keys-2` — any 2 of the 3 | upgrade or freeze the module; **until it is frozen, hold module admin** — move money out of any pool and rewrite any record the contract keeps, in one transaction, with no new code; redefine this keyset |
| `n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw-operator` | `keys-any` — any 1 of the 3 | create games, set their terms, schedule rounds or set their standing calendars, add a bonus, retire a game; **redefine this keyset** — any one key can replace the other two, and because keysets live outside the module a freeze does not end this |

```
2d1b2aae29e95a4a7e7a3eb22aa2b6dae8f5a0d269603e5a92275d21304e31aa
3ce46b93e74d8466ea0681f14ba0fcb6c83cbb3a8c815a0359cdf9c931cde3b2
729b3842bc5b33b45a1a559f76e407eeba470ac1a2a9664238c4a24db8970538
```

The contract's own functions let neither keyset choose a winner, change a round that is already
selling, or pay a prize the draw did not award. **The admin keyset can do all three anyway, until
the module is frozen**, and not only by publishing a new version: any 2 of the 3 keys hold *module
admin*, so one transaction can move money out of a pool or rewrite any stored record — a selling
round's terms, who owns a ticket, where fees go — with no new code. Such a transaction leaves the
module hash and the §1 check unchanged; it is visible only as a transaction signed by two of the
keys above. Freezing ends it permanently; it has not happened.

Check it yourself:

```lisp
(describe-keyset "n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw-admin")
(describe-keyset "n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw-operator")
(n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw.get-revenue)       ; where fees go
(at 'hash (describe-module "n_48867b242317a0216a67f8c7ca26696b5878e0e3.drand"))  ; the beacon verifier it pins
(at 'tx_hash (describe-module "n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw"))  ; the transaction that deployed the current code
(n_48867b242317a0216a67f8c7ca26696b5878e0e3.prize-draw.get-calendar "wednesday-draw")    ; a game's standing calendar
```

`get-revenue` returns SPT's funding account,
`m:n_48867b242317a0216a67f8c7ca26696b5878e0e3.SPT:SPT-funding`. The verifier's hash must be
`Y07t-duJmkXkcGth0TfBRg3ThbNR-uh9PdNUd1MKHBQ` — the hash this module names when it imports it, so it
refuses to load against any other code under that name. The verifier is sealed (its governance can
never pass), holds no state and is a copy of `pact/vendor/drand.pact`; because it depends on nothing,
the hash the REPL computes for that file equals the one on chain. The previous version pinned
`free.block-history` at `P3J_LK-Wivmuyw7SB7TzPmfj6t-GCtG3YnfHNAaU2UU`; the current one does not read it.

The games created on it, each with its own transactions, are in [`games/`](games/).

[`verification/artifact-baseline.json`](verification/artifact-baseline.json) records the same
identity in machine-readable form: the deploy-day record as written, plus one appended `upgrades`
entry per upgrade (2026-09-30, 2026-10-02 and 2026-12-06). We do not edit a published record, so two of its deploy-day notes are corrected
here instead: **no check in this repository reads that file**, though its first note says gates do;
and its review note (0 critical, 0 high, 0 medium) was written before we measured module admin on
mainnet — it says nothing about that power.

---

## What none of this proves

- **Not that the contract is correct.** It proves the code you can read is the code that runs, and
  that its own tests pass. Tests encode what their author believed.
- **Not that the tests are strong.** A green suite is a floor, not a ceiling. Read them.
- **Not that the operators are trustworthy.** It proves what the *code* can and cannot do. While
  the module is not frozen, its 2-of-3 admin keyset can replace it or override it directly, and
  §1 cannot see a direct override — it changes records, not code. That is stated in the README
  rather than hidden, and freezing is what ends it.
- **Not anything about a chain you did not query.** If you use our node URL and we lie to you, you
  have verified our lie. Use a node you trust, or run one.
