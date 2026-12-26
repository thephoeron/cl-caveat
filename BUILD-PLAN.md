# cl-caveat build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

Each milestone starts only after Colin approves it, as the pitch says. The
novelty survey is done; see [SURVEY.md](SURVEY.md). This plan covers v0.1;
the pitch's "Roadmap after v0.1" lists what comes later. A full code review
follows the last of those releases.

Every feature's tests use cl-falsify and follow the same evidence standard as
Colin's other public libraries: every exported symbol tested, branch coverage
measured on SBCL with sb-cover, and each test shown able to fail.

## Order, and what each milestone waits for

| Milestone | Waits for |
|---|---|
| M1, macaroons | nothing |
| M2, Biscuit's wire format and signatures | the Protocol Buffers library |
| M3, the authorizer | M2 and [cl-datalog](https://github.com/thephoeron/cl-datalog) |
| M4, the shared interface and limits | M1 to M3 |
| M5, documentation and first release | M4 |

The pitch's section "What it needs from the two libraries" lists what each
one has to provide. Before M2 and M3 start, that list is checked against the
library as built, and any gap is settled there first, not worked around here.

## Open decisions

These are Colin's to make. None of them is decided by this plan. The first
two are the pitch's own questions, and the plan goes by the pitch's proposals.

- **D1, the name** (before M1): CL-CAVEAT, or something else.
- **D2, one library or two** (before M1): this plan has one repository with
  both formats, as pitched. It keeps macaroons loadable without cl-datalog
  or Protocol Buffers (F1.1), so that splitting later stays cheap.
- **D3, when macaroons are released** (before M2): the pitch has one first
  release with both formats, and this plan follows it. Macaroons are now
  finished well before Biscuit can start, so they could be released alone
  after M1, with Biscuit in a later release.

## M1. Macaroons

### F1.1 System, packages and conditions

- Add `cl-caveat.asd`, with Claude as `:author`, Colin as `:maintainer`, the
  MIT licence and a SemVer version, so that the macaroon half loads without
  the two libraries that Biscuit needs (D2).
- Define the packages and the condition hierarchy under
  `capability-token-error`.

### F1.2 Test harness and continuous integration

- Set up the test system on cl-falsify, a test runner that exits non-zero on
  failure, and the sb-cover branch-coverage script.
- Add a GitHub Actions workflow on Linux for the seven Lisps Colin's other
  libraries use (SBCL, CCL, ECL, ABCL, Clasp, CLISP, CMUCL), with only SBCL
  required to pass and every result visible.
- List each implementation, version and result in the README.

### F1.3 Minting and first-party caveats

- The `macaroon` object: location, identifier, caveats and signature.
- Key derivation and the HMAC-SHA256 chain.
- Test against the two example signatures published in pymacaroons' tests
  and libmacaroons' README.

### F1.4 Third-party caveats and discharges

- NaCl's secretbox, built from Ironclad's XSalsa20 and Poly1305, tested
  against published secretbox vectors.
- Third-party caveats, with the caveat key encrypted under the current
  signature and a fresh random nonce.
- Discharge macaroons, bound to the root macaroon's signature.

### F1.5 Serialization

- Read and write the v1 packet format in base64.
- Read and write the v2 binary format.
- Read and write the v2 JSON format, taking the version field as a number or
  a string, since libmacaroons' code and its format document disagree.
- Choose the JSON library in this milestone's own plan, from those that load
  on the seven Lisps.

### F1.6 Verifier

- Exact-match caveats and general predicate functions.
- Discharge lookup with a depth limit.
- Signature comparison in constant time.

### F1.7 Published test vectors

- Run libmacaroons' 16 `.vtest` files, keeping their BSD notice with them.

## M2. Biscuit wire format and signatures

Waits for the Protocol Buffers library.

### F2.1 Messages

- Load Biscuit's `schema.proto` with the Protocol Buffers library.
- Map its messages to this library's objects and back, keeping each signed
  block's bytes exactly as received.
- Refuse blocks with a Datalog version this release doesn't support.

### F2.2 Symbol and public-key tables

- The default symbols, the reserved range below 1024 and each block's own
  symbols.
- Refuse a symbol that is repeated or not yet defined (sample 039).

### F2.3 Signatures

- The signed payloads, versions 0 and 1. For version 0, follow the order the
  published tokens use, which differs from the specification's text.
- Ed25519 chains from the root public key to the last block.
- Report the version 0 discrepancy to the specification's authors, if Colin
  wants it reported.

### F2.4 Token operations

- Create a token with a root key and an optional root key id.
- Attenuate: append a block signed with a fresh key pair.
- Seal, so that no block can be added.
- List revocation identifiers.

### F2.5 Published samples for the format

- Samples 001 to 006, 020 and 039: signatures and symbols accepted or
  refused as published.

## M3. Authorizer

Waits for M2 and cl-datalog.

### F3.1 Terms, rules and expressions

- Map Biscuit's terms, predicates, rules and expressions to cl-datalog's and
  back, keeping their order.
- Test that a block mapped there and back is equal to the original.
- Refuse a rule whose head has a variable missing from its body (sample 018).

### F3.2 Trust scopes

- Turn `authority`, `previous` and public keys into sets of block ids.
- Pass the origin of each fact and the trusted origins of each rule to
  cl-datalog.
- Test that a fact added in a later block never satisfies a rule, check or
  policy that doesn't trust that block.

### F3.3 Expressions

- The operations of Datalog v3.0 and v3.1, with overflow and type mismatch
  ending the authorization with an error.
- Regular expressions through cl-ppcre, with its known differences from the
  Rust implementation's regular expressions documented.

### F3.4 Checks, policies and results

- `check if` and `check all`, then allow and deny policies in order.
- The step limit, shared by everything one authorizer evaluates, with a
  default of 1000.
- Report which policy matched, or which checks failed.

### F3.5 Lisp syntax

- Facts, rules, checks and policies written as s-expressions.
- Print them back in the same syntax.

### F3.6 Published samples for v0.1

- The 27 samples v0.1 can pass: 001 to 023, 025, 027, 028 and 039. Their
  authorizer code is transcribed to s-expressions, since the text syntax is
  v0.2.
- Check that the other 14 are refused with a clear condition, not accepted
  or misread.

## M4. Shared interface and limits

### F4.1 One interface for both formats

- The generic functions `attenuate`, `verify` and `token-restrictions`, with
  methods for macaroons and Biscuit.

### F4.2 Limits on untrusted tokens

- Token size, block count, string and symbol lengths, and the allowed term
  types and operations, checked before a token reaches the authorizer.
- Separate limits for the authority block and for added blocks, as the
  Biscuit specification suggests.

### F4.3 Properties

- Attenuating never makes a check pass that failed before.
- A token that verifies still verifies after a round trip through every
  serialization.
- Changing any byte of a signed block makes verification fail.

## M5. Documentation and first release

### F5.1 Documentation

- README with a worked example of each format, a threat-model section on what
  a capability token does and doesn't protect against, and an "About this
  library" section crediting Claude as author and Colin as orchestrator and
  maintainer.
- API reference for every exported symbol.
- CHANGELOG.

### F5.2 Release readiness

- Confirm full branch coverage, or list each branch not reached with the
  reason.
- Confirm that both libraries underneath have releases to depend on.
- Set the release version to 0.1.0 by SemVer. Colin makes the tag.
