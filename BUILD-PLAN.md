# cl-caveat build plan

This is the implementation plan from [PITCH.md](PITCH.md), laid out as a
hierarchy three levels deep:

1. **Milestones** (`M1`, `M2`, ...): each becomes a GitHub milestone.
2. **Features** (`F1.1`, `F1.2`, ...): each becomes an issue in its milestone.
3. **Tasks** (the bullets under a feature): each becomes a sub-issue of
   that feature's issue. A feature with only one task stays a single issue,
   with no sub-issue.

The sections before M1 are the design that the macaroon milestones build
from. Each milestone starts only after Colin approves it. The novelty survey
is done; see [SURVEY.md](SURVEY.md). This plan ends with the first Biscuit
release; the pitch's "Roadmap after v0.1" lists what comes later. A full code
review follows the last of those releases.

Every feature's tests use cl-falsify and follow the same evidence standard as
Colin's other public libraries: every exported symbol tested, branch coverage
measured on SBCL with sb-cover, and each test shown able to fail.

## Order, versions, and what each milestone waits for

| Milestone | Release | Waits for |
|---|---|---|
| M1, macaroons | | nothing |
| M2, the macaroon release | 0.1.0 | M1 |
| M3, Biscuit's wire format and signatures | | [protocol-beta](https://github.com/thephoeron/protocol-beta) 0.1.0 |
| M4, the authorizer | | M3 and [cl-datalog](https://github.com/thephoeron/cl-datalog) 1.0.0 |
| M5, one interface and Biscuit's limits | | M4 |
| M6, the Biscuit release | 0.2.0 | M5 |

Nothing in M1 or M2 waits for Biscuit. What the first plan kept for a shared
milestone after both formats (documentation, limits on untrusted input,
properties, release checks) is now in M2 for macaroons, and again in M5 and
M6 for Biscuit. The two later releases in the pitch's roadmap, which it calls
v0.2 and v0.3, become 0.3.0 and 0.4.0.

On 2026-12-26, cl-datalog 1.0.0 was released, and protocol-beta 0.1.0 was
written, on its pull request 2, and not merged. The pitch's section "What it
needs from the two libraries" lists what each one has to provide. Before M3
and M4 start, that list is checked against the library as built, and any gap
is settled there first, not worked around here.

## Where this plan disagrees with the pitch

Each of these was checked at the source or by running code on 2026-12-26.

- **The 16 `.vtest` files are not enough to call macaroons correct.** All of
  them use exact first-party caveats. None has a third-party caveat, a
  discharge, a general predicate or JSON. Those need the vectors of three
  other projects, listed under "Published vectors".
- **The macaroon half can't run on all seven Lisps today.** Ironclad depends
  on bordeaux-threads, whose system definition stops with an error on a CLISP
  built without threads, as Ubuntu's is. On Clasp, babel can't decode text
  outside ASCII. See D7.
- **Ironclad has no base64.** The pitch offered it as a choice for the text
  forms.
- **babel and cl-base64 aren't enough as they come.** On ABCL, whose
  characters stop at 16 bits, babel turned U+1F600 into one wrong character,
  and encoded its surrogate pair as six octets that aren't UTF-8. cl-base64
  refuses text without padding, which is how libmacaroons writes it, and pads
  the URL alphabet with full stops. Both are used, with the checks around them
  that "Encodings" lists.
- **libmacaroons is the reference for the formats, not for the verifier.** Its
  verifier follows every matching discharge, even one already in use, to a
  depth equal to their number. By reading it, not by a test, the work can grow
  exponentially with the discharges a client sends. Its JSON writer copies
  binary fields into strings unescaped, which isn't valid JSON. This library
  matches its tokens and signatures, and does neither.
- **Fly.io's macaroons can't be read.** The pitch names them as a deployment,
  but its superfly/macaroon library (read at 74397ae) encodes them in
  MessagePack with typed caveats, a format of its own.

## Premises

| Premise | Whose | State |
|---|---|---|
| Macaroons can be released first, with nothing waiting for Biscuit | Colin | Verified: the trial described below minted, wrote, read and verified macaroons, and its only library was Ironclad |
| Two systems in one repository keep Datalog and Protocol Buffers away from macaroon users | Colin | Verified for a program that loads `cl-caveat/macaroons`, by running cl-datalog, which is built the same way: ASDF loaded one system with the other's dependency missing. Not so for one that loads `cl-caveat`, from 0.2.0 on (D4) |
| Each half can have its own package, with both reexported by the main one | Colin | Verified on SBCL, ECL, ABCL and CLISP with small stand-in packages. Two different symbols with one name signal an error when the main package is defined |
| Existing libraries can do the UTF-8, base64 and JSON work | Colin | Verified on SBCL, ECL and CLISP, with a few checks around the calls. On ABCL one gap stays, under "Encodings" |
| Biscuit needs full Datalog and Protocol Buffers libraries under it | Colin | Partly: Biscuit uses only part of each, as the pitch says, and both are built in full for other uses too. Macaroons need neither |
| Ironclad provides HMAC-SHA256, XSalsa20, Poly1305, a constant-time comparison and the operating system's random source | the pitch | Verified by running 0.61 (Quicklisp, 2026-11-29) on SBCL 2.6.11, ECL 21.2.1 and ABCL 1.9.0. Read, not run, for Windows and LispWorks |
| Ironclad loads on the seven CI Lisps | the pitch | Disputed: not on CLISP. Verified on SBCL, ECL and ABCL. For CCL, Ironclad's own CI has a job. Unverified on Clasp and CMUCL |
| Ironclad loads on LispWorks 8.1 | this plan | Unverified. Its README lists LispWorks 5.0 and 5.1 |
| babel, cl-base64 and shasht load on CCL, Clasp and CMUCL | this plan | Reported by the protocol-beta build, which uses the same three, and not repeated here. Loading isn't enough on Clasp (D7) |
| babel, cl-base64 and shasht load on LispWorks 8.1 | this plan | Unverified |
| The key derivation, caveat chain, secretbox and discharge binding are as the pitch says | the pitch | Verified against the published signatures below |
| libmacaroons writes v2 JSON with the number 2 as its version, and its document says a string | the pitch | Verified by reading both. Go's library writes no version at all, so the reader takes a number, a string or nothing |
| The published vectors may be kept in an MIT repository | this plan | Verified: BSD 3-clause (libmacaroons, go-macaroon), MIT (pymacaroons) and ISC (libsodium), each kept with its notice |

The trial was a throwaway script outside this repository: 47 checks, none
wrong, on SBCL, ECL and ABCL. It covered libmacaroons' 19 files,
pymacaroons' signatures with third-party caveats, a bound discharge, nested
and circular discharges, and libsodium's secretbox. On SBCL it also gave
go-macaroon's v2 token octet for octet. It passed on CLISP too, once an empty
stand-in replaced bordeaux-threads, so that dependency is the only obstacle
there. It had no limits, and it used encoders of its own, which the library
won't have. The libraries that replace them were tested separately (see
"Encodings"), and haven't yet been run on whole macaroons.

## Decisions

Settled by Colin on 2026-12-26:

- **D2:** one repository, with a system for each format.
- **D3:** macaroons are released first, as 0.1.0.
- **D4, systems and packages.** The first proposal, macaroons in the main
  system with Biscuit beside it, was turned down as lopsided. Macaroons and
  Biscuit each get a system and a package of their own, `cl-caveat/macaroons`
  and `cl-caveat/biscuit`, and `cl-caveat` loads and reexports both. See
  "Systems and packages".
- **D5, encoders.** The proposal to write small UTF-8, base64 and JSON
  encoders here was turned down. The library uses existing ones: babel,
  cl-base64 and shasht. See "Encodings".
- **D6, the shared generic functions now.** M1 defines `attenuate`, `verify`,
  `token-restrictions`, `token-octets` and `token-string` as generic
  functions, and Biscuit adds methods to them later. The risk is that Biscuit
  shows an argument to be wrong. Any such change comes to Colin first.
- **D7, CLISP** is left out of this repository's CI, and the README says why.
  **Clasp** goes the same way, under Colin's standing rule for failures that a
  dependency causes. The protocol-beta build found that babel on Clasp's
  nightly 3.0.1-432 fails to decode any UTF-8 outside ASCII. That result
  wasn't repeated here. Clasp can come back once babel works there.

**D1, the name,** stays CL-CAVEAT. The repository and its approval already
use it, and no clash has turned up, so it isn't asked again.

Not decided: whether to offer Ironclad a change that makes its thread
dependency optional, which would let CLISP load it. That is a public post, so
it waits for Colin's yes. Nothing in this plan depends on it.

## Systems and packages

| System | Holds | Loads | From |
|---|---|---|---|
| `cl-caveat/core` | the shared generic functions, class, conditions and limits, and the calls to babel and cl-base64 | babel, cl-base64 | 0.1.0 |
| `cl-caveat/macaroons` | macaroons | the core, four Ironclad subsystems, shasht | 0.1.0 |
| `cl-caveat/biscuit` | Biscuit | the core, Ironclad's signature code, cl-datalog, protocol-beta, cl-ppcre | 0.2.0 |
| `cl-caveat` | no code of its own; reexports the halves | every half released so far | 0.1.0 |

Neither half loads the other. **Loading `cl-caveat` therefore starts to bring
in cl-datalog and protocol-beta at 0.2.0.** A program that only wants
macaroons loads `cl-caveat/macaroons`, and the README says so from the first
release.

| Package | Exports |
|---|---|
| `cl-caveat/generic-interface` | the shared generic functions, class and limits |
| `cl-caveat/conditions` | the shared conditions |
| `cl-caveat/internals` | what both halves use and users don't; never reexported |
| `cl-caveat/macaroons` | the two shared packages again, and the macaroon symbols |
| `cl-caveat/biscuit` | the two shared packages again, and the Biscuit symbols |
| `cl-caveat` | everything `cl-caveat/macaroons` and `cl-caveat/biscuit` export |

The names follow Colin's hyperlattices, whose top package also exports every
public symbol of the others. There the list is written out twice. Here
`uiop:define-package` with `:use-reexport` keeps it in one place, and UIOP
comes with ASDF.

- **A user needs one package,** whichever system they load, because each half
  exports the shared symbols too. They are the same symbols everywhere, so
  using both halves is no conflict.
- **Name clashes.** The halves must not export different symbols with one
  name. UIOP signals an error if they do, and a test checks it as well. The
  names are chosen to stay apart: macaroons have a `verifier` and `caveat`
  objects, Biscuit an `authorizer`, checks and policies. Limits differ
  between the formats, so each half has its own subclass and constructor.
  Biscuit's blocks are `biscuit-block`, since `block` belongs to Common Lisp.
  Biscuit's other names are settled in M3 and M4 under the same rule.

## Dependencies

Run time, for `cl-caveat/macaroons`: Ironclad, through four of its subsystems
so that its public-key code and most of its ciphers aren't compiled, and
babel, cl-base64 and shasht.

| Needed | From | Checked |
|---|---|---|
| UTF-8 | `babel` (MIT); its two dependencies come with Ironclad anyway | run |
| Base64 | `cl-base64` (BSD-style), no dependencies | run |
| JSON | `shasht` (MIT), with `closer-mop` and `trivial-do` (both MIT) | run |
| HMAC-SHA256 | `ironclad/mac/hmac`, `ironclad/digest/sha256` | run |
| XSalsa20 and Poly1305, for NaCl's secretbox | `ironclad/cipher/xsalsa20`, `ironclad/mac/poly1305` | run; Ironclad has no secretbox itself, so F1.4 builds it |
| Random octets from the operating system | `ironclad/core`, `(make-prng :os)`: `/dev/urandom` on Unix, `RtlGenRandom` on Windows for LispWorks and CCL, `CryptGenRandom` for SBCL | run on Linux; read for Windows |
| Constant-time comparison | `ironclad:constant-time-equal` | run |

Ironclad is BSD 3-clause and brings in bordeaux-threads (MIT) with alexandria,
global-vars, trivial-features and trivial-garbage. On ECL it uses a C compiler
to build, as ECL itself does. Its README says it shouldn't be considered safe
against side channels, and this library's documentation will repeat that.

Of Colin's own libraries:

- **cl-falsify** runs the tests.
- **cl-isaac** isn't used for keys or nonces: they need the operating
  system's randomness.
- **bit-smasher** converts hexadecimal, as Ironclad already does.
- **protocol-beta** isn't loaded by the macaroon half. None of its code is
  copied here.

## Encodings

The library has no UTF-8, base64 or JSON code of its own. Every library named
here was loaded from Quicklisp's 2026-11-29 release and run on SBCL 2.6.11,
ECL 21.2.1, ABCL 1.9.0 and CLISP 2.49.93, except where a row says otherwise.
The checks around the three chosen ones are a few lines each. They were tried
on the same four Lisps, and gave the right answer everywhere but for the gap
on ABCL below. Trouble on other Lisps is under D7 and "Premises".

| Job | Chosen | Why | What the calls add |
|---|---|---|---|
| UTF-8 | babel | the only one that refused all of overlong forms, surrogates, truncated input and values above U+10FFFF with its own conditions on all four Lisps | refuse a string that holds a surrogate, which babel would encode; on a Lisp with 16-bit characters, treat octets that need more as not being text |
| Base64 | cl-base64 | refused every bad character on every Lisp, and has no dependencies | turn the URL alphabet into the standard one and back, add and trim the padding, forbid white space, and compare with the text encoded again, which catches stray bits |
| JSON | shasht | limits on nesting and on length; quick on the extreme exponents tried; can return objects as lists that keep equal keys | check every `\u` escape before shasht sees the text, refuse equal keys and text after the object, bind every shasht variable that changes its behaviour, and turn its errors into `malformed-token` |

Not chosen:

| Library | Licence | Why not |
|---|---|---|
| flexi-streams | BSD 2-clause | the same gap as babel on ABCL; a plain `type-error` for values above U+10FFFF on SBCL and ECL |
| trivial-utf-8 | zlib | decoded surrogates, and a value above U+10FFFF on SBCL and ECL |
| reckless-utf8 | BSD 2-clause | not run; it needs serapeum, a large dependency |
| qbase64 | BSD 3-clause | doesn't load on ABCL; elsewhere it decoded text with invalid characters without an error |
| s-base64, `base64` | LLGPL, Apache 2.0 | not run. The second can't be loaded beside cl-base64, since both claim the package name `BASE64` |
| com.inuoe.jzon | MIT | the strictest parser tried, but some short numbers take it far too long to read for text that comes from strangers |
| jsown | MIT | the same slow numbers, and it takes no limit on nesting |
| yason, st-json, cl-json | BSD, BSD, MIT | no limit on nesting: 60,000 brackets exhausted the stack on SBCL, ECL and ABCL, and on CLISP for the two of them that were tried there. yason and cl-json also ignored text after the object |
| json-streams | GPL 3 | its licence |

**Why the escapes are checked first.** shasht accepts a low surrogate alone on
all four Lisps. A high one followed by the wrong escape becomes a wrong
character on ABCL and CLISP. On all four it reads the escape's digits in other
scripts, such as Arabic, as if they were ASCII. The check requires four ASCII
hexadecimal digits, and surrogates only as a proper pair. On ABCL it refuses
pairs too. It gave the right answer on the four Lisps for each of these, and
for an escaped backslash before the letter u. shasht also loses the sign of -0.0,
and reads digits in other scripts after a first ASCII one. Neither matters
here: the only number in the format is the version, which must be the
integer 2.

**What stays wrong, and where:**

- **Characters above U+FFFF, such as emoji, on ABCL.** Its characters have 16
  bits, no UTF-8 library tried handles that right, and shasht misreads such a
  character when it is escaped. So on ABCL a caveat or identifier given as a
  string with one is refused with an error, never signed wrongly. A token from
  elsewhere that contains one can still be read and its signature checked, in
  the binary and v1 forms. That caveat has no text, so no check function sees
  it, and only an exact predicate given as octets can meet it. JSON that has
  such a character as plain text or as an escape is refused, and works in a
  base64 field. CMUCL also has 16-bit characters and should behave the same,
  but it wasn't run.
- **babel is slow on ABCL.** It took 1.3 seconds to encode 65,536 characters
  and 2.3 to decode as many octets, and the time grows with the length. The
  other three took at most 0.02 seconds. So a macaroon at the size limit costs
  seconds there. The library decodes nothing until it is asked to: reading a
  binary or v1 token decodes no text, exact predicates are compared as octets,
  and a caveat is decoded once, when the first check function needs it, after
  the signatures have been checked. JSON fields are encoded on reading, at
  most 0.4 seconds' worth. `:verify-octets` bounds the total for one call of
  `verify`. The documentation gives these figures.
- **Long numbers in JSON.** shasht's time grows with the square of a number's
  length. 60,000 digits took 0.3 seconds on SBCL, 0.5 on ABCL and 2.6 on ECL.
  JSON text therefore has a lower limit, 16,384 characters, where the same
  test took 0.05, 0.06 and 0.13 seconds.

A fix or a report to any of these projects is a public post, so none is made
without Colin's yes.

## Interface of the macaroon half

Everything here is exported by `cl-caveat/macaroons` and again by `cl-caveat`.
Text arguments may be strings, encoded as UTF-8, or vectors of octets. Tokens
are never changed in place: every operation returns a new one.

Shared by both formats (D6), from `cl-caveat/generic-interface`:

| Symbol | What it is |
|---|---|
| `capability-token` | the class above `macaroon`, and later `biscuit` |
| `(attenuate token restriction &key)` | a token with one more restriction. For a macaroon, a first-party caveat |
| `(verify token key policy &key)` | returns the token, or signals a `verification-error`. For a macaroon, `key` is the root key, `policy` a `verifier`, and the keywords are `:discharges` and `:limits` |
| `(token-restrictions token)` | the restrictions, in order. For a macaroon, a list of `caveat` objects |
| `(token-octets token &key format)` | the binary form: `:v2` by default, or `:v1` |
| `(token-string token &key format)` | the text form: `:v2` in base64 by default, `:v1`, or `:v2-json` |
| `limits` | the class above `macaroon-limits`, and later Biscuit's, with the limits on a token's and a field's size |

Macaroons:

| Symbol | What it is |
|---|---|
| `(make-macaroon root-key identifier &key location)` | mints one. The root key may have any length above zero |
| `(add-third-party-caveat macaroon caveat-key identifier &key location)` | a macaroon that also needs a discharge |
| `(bind-discharge macaroon discharge)` | the discharge, bound to that macaroon, ready to send |
| `(third-party-caveats macaroon)` | the caveats a client has to collect discharges for |
| `(read-macaroon input &key limits)` | reads a string (v1, v2 or JSON) or octets (v1 or v2), telling them apart by their first character or octet |
| `macaroon` | class; readers `macaroon-location`, `macaroon-identifier`, `macaroon-signature` |
| `caveat`, `first-party-caveat`, `third-party-caveat` | classes; readers `caveat-identifier` (octets), `caveat-text` (a string, or NIL if it isn't UTF-8), `caveat-location` |
| `(make-verifier &key exact checks)` | `exact` is a list of predicates that hold. `checks` is a list of functions, each called with a predicate as a string and returning true if it holds |
| `verifier` | class; it isn't changed after it is made, so threads can share one |
| `(generate-root-key)` | 32 random octets |
| `macaroon-limits`, `(make-macaroon-limits ...)`, `*default-macaroon-limits*` | see "Limits on untrusted input" |

Conditions, all under `capability-token-error`. All are shared, from
`cl-caveat/conditions`, except the last two, which are the macaroon half's:

| Condition | Signalled when |
|---|---|
| `malformed-token` | the input isn't a macaroon in the format it seems to be; carries the format, and the position where it is known |
| `unsupported-format` | a version or format this release doesn't read, such as the older v1 JSON |
| `limit-exceeded` | the input passes a limit; carries which one, and its value |
| `unwritable-token` | the chosen format can't hold the token, such as a v1 packet above 65,535 octets |
| `verification-error` | the class above the next three |
| `invalid-signature` | a signature, or the key inside a third-party caveat, doesn't check |
| `missing-discharge` | no unused discharge has a caveat's identifier; carries the caveat |
| `unsatisfied-caveat` | no predicate or check holds for a caveat; carries the caveat |

An error inside a check function is not caught, so it can't be mistaken for a
caveat that holds. A predicate that isn't valid UTF-8 can only be met by an
exact one.

## How verification works

1. Recompute the root macaroon's chain from the root key. Each third-party
   caveat is decrypted on the way to give the key of its discharge.
2. Compare the result with the macaroon's signature, before anything else
   uses its contents.
3. For each third-party caveat, take the first unused discharge with the same
   identifier, and do steps 1 and 2 for it, bound to the root's signature. Its
   own third-party caveats join the queue.
4. Only then check the first-party caveats, in order. Application code never
   sees a caveat from a token whose signature is wrong.

Each discharge is used at most once, as in the Go and Python libraries, and
the queue replaces recursion. So the work grows only in proportion to the
input, a cycle ends as a missing discharge, and no input can exhaust the
stack. Discharges left over are ignored, as libmacaroons does and Go doesn't.

## Secrets and nonces

- **Nonces:** 24 fresh octets for each third-party caveat, taken directly from
  Ironclad's operating-system generator, not from `ironclad:*prng*`, which an
  application may have rebound. No exported function accepts a nonce. An
  internal one does, for the vectors that fix it at zero.
- **Root keys** are never stored in a token, a condition or a printed form.
- **Signatures are secrets too:** whoever has one can use the token. Printing
  a macaroon shows its location and number of caveats, and nothing else. No
  condition's report includes a signature or a key.
- **Comparisons** of signatures and authentication tags use Ironclad's
  constant-time function. Caveat identifiers aren't secret and don't.
- **Memory:** the library doesn't claim to erase keys, since a garbage
  collector may already have copied them. The documentation says so.
- **Locations aren't signed,** in any of the libraries read. Anyone can change
  one, so the documentation says never to trust it for a decision.

## Limits on untrusted input

| Limit | Default | Why |
|---|---|---|
| `:token-octets` | 65,536 | checked before any decoding |
| `:json-characters` | 16,384 | shasht takes quadratic time on a long number (see "Encodings") |
| `:field-octets` | 32,767 | the longest string libmacaroons takes when minting |
| `:caveats` | 1,000 | for each macaroon |
| `:discharges` | 100 | for each call of `verify` |
| `:verify-octets` | 131,072 | for a macaroon and its discharges together, in one call of `verify`. Decoding that much took ABCL 4.4 seconds; without this limit, 100 discharges could take minutes |

The values are judgments, and each can be changed for one call. Besides them:

- Every length is checked against the input before it is used. The trial
  showed why: on ABCL 1.9.0, a `subseq` past the end of an octet vector ended
  the program with a Java exception, which a handler for `error` didn't catch.
- Ironclad's inner loops run without safety checks, so it is only ever given
  fresh simple vectors of octets that this library made.
- The readers refuse trailing octets, varints above 64 bits, fields out of
  order, a signature that isn't 32 octets, an encrypted key that isn't 72, and
  base64 with stray bits, stray characters or wrong padding.
- shasht is given a nesting limit of three, which is a caveat's depth. What it
  returns is then checked: equal keys, a field given both plain and in
  base64, unknown keys and text after the object are refused. Lone surrogates
  are refused before that, since shasht lets some through (see "Encodings").
  `null` counts as an absent field, as in pymacaroons.
- babel, cl-base64 and shasht can signal errors of many types, among them
  arithmetic errors for a number out of range. The readers turn each of them
  into `malformed-token`.

## Writing JSON that everyone reads

A field is written as a plain string only if it is printable ASCII with no
quotation mark or backslash, and in base64 otherwise. So the text never needs
an escape, which libmacaroons' reader doesn't undo. shasht writes the object
from a list, which keeps the order of the keys, with pretty printing off. The
trial of it gave the same text on all four Lisps, in the shape of
libmacaroons' own.

## Published vectors

Kept in `tests/data/`, each source in its own directory with its licence, at
the commits named here. The longest-packet test raises the default limits.

| Source | What it tests |
|---|---|
| libmacaroons ca0211d, `root_v1_1`, `root_v2_1` | no caveats, right key: accepted |
| `root_v1_2`, `root_v2_2` | no caveats, wrong key: refused |
| `caveat_v1_1`, `caveat_v2_1` | one exact caveat that holds: accepted |
| `caveat_v1_2`, `caveat_v2_2` | the verifier knows only another predicate: refused |
| `caveat_v1_3`, `caveat_v2_3` | the verifier knows none: refused |
| `caveat_v1_4`, `caveat_v2_4` | two caveats that hold: accepted |
| `caveat_v1_5`, `caveat_v1_6`, `caveat_v2_5`, `caveat_v2_6` | only one of two holds: refused |
| libmacaroons `serialization_1` to `_3` | the same token in v1, v2 and v2 JSON, with none, one and two caveats: read as equal, and written back octet for octet |
| pymacaroons 78c55c1, `functional_tests.py` | a third-party caveat and a bound discharge with a zero nonce, nested discharges, a discharge that needs itself, v1 padding, and the longest v1 packet and one octet more |
| go-macaroon 1679699, `marshal_test.go`, `macaroon_test.go` and `packet-v2_test.go` | a v2 token with a third-party caveat, octet for octet; the same in three JSON spellings; bad JSON fields, varints and field orders |
| libsodium 0057d1c, `secretbox.c` and `.exp` | NaCl's secretbox on one 131-octet message |

Two things to know about the `.vtest` files. Their v1 tokens are in base64
twice, once for the format and once for the file. Every file says `version 1`,
even those that hold v2 tokens, and some comments say that the key is wrong
when it is right, so the tests go by the data and not the comments.

No published vector was found for a caveat outside ASCII, or for a
macaroon-specific limit. Those tests are this library's own.

## File layout

```text
cl-caveat.asd  VERSION  CHANGELOG.md
src/           packages     the main package, which reexports the halves
src/core/      packages, conditions, limits
               interface    the shared class and generic functions
               text         calls to babel and cl-base64
               octets       reading octets with checked bounds
src/macaroons/ packages, limits, conditions
               crypto       HMAC chain, secretbox, random octets
               macaroon     classes, minting, caveats, binding
               format-v1  format-v2  format-v2-json  read
               verify
src/biscuit/   from M3
tests/         one file for each of the above, and hostile, vectors
tests/data/    the published vectors, with their licences
tests/tools/   coverage, deliberate breaks, documentation check, LispWorks
docs/          guide, formats, security, reference (from M2)
.github/       the workflow, and one install script for each Lisp
```

No C sources. The scripts are in Common Lisp, apart from the workflow's
install scripts and a PowerShell script for LispWorks on Windows.

## Left out of 0.1.0

- **The older v1 JSON format** that the Go and Python libraries also read. It
  is refused by name, and can be added if someone needs it.
- **Several macaroons in one string,** as the Go library's `Slice` writes
  them.
- **A ready-made expiry caveat.** The libraries read don't share one spelling.
  The guide shows how to write one.
- **Minting from a key that is already derived,** as `macaroon_create_raw`
  does. None of the published vectors needs it.

## M1. Macaroons

### F1.1 System, packages and conditions

- Add `cl-caveat.asd` and `VERSION`, with Claude as `:author`, Colin as
  `:maintainer`, the MIT licence, version 0.1.0, and the systems
  `cl-caveat/core`, `cl-caveat/macaroons` and `cl-caveat` (D4).
- Define the packages, the condition hierarchy, the shared classes and the
  generic functions (D6).
- Test that `cl-caveat` exports every symbol its halves export and nothing
  else, and that loading `cl-caveat/macaroons` loads nothing of Biscuit's.

### F1.2 Test harness and continuous integration

- Set up the test system on cl-falsify, a runner that exits non-zero on
  failure, the sb-cover script and the deliberate-break script. All of them
  read CR LF and LF alike.
- Add a GitHub Actions workflow on Linux for SBCL, CCL, ECL, ABCL and CMUCL,
  from their latest binary releases, with only SBCL required to pass and every
  result visible.
- Load Ironclad, babel, cl-base64 and shasht on CCL and CMUCL there first,
  convert text outside ASCII both ways, and report before going on if anything
  fails.
- List each implementation, version and result in the README, and say why
  CLISP and Clasp aren't among them (D7).

### F1.3 Octets and text

- The calls to babel, with the checks listed under "Encodings", tested on
  characters above U+FFFF, lone surrogates and invalid octets.
- The calls to cl-base64: write the URL alphabet unpadded, and read both
  alphabets, padded or not.
- A reader of octets that checks every bound and counts against the limits.

### F1.4 Cryptography

- The key derivation and the HMAC-SHA256 chain, for one part and for two.
- NaCl's secretbox from XSalsa20 and Poly1305, tested against libsodium's
  vector.
- Root keys and nonces from the operating system.

### F1.5 Minting and caveats

- The `macaroon` and `caveat` classes, with printing that shows no secret.
- Minting and first-party caveats, tested against the published signatures.
- Third-party caveats, tested against pymacaroons' signature with a zero
  nonce.
- Binding a discharge, tested against pymacaroons' bound signature.

### F1.6 Serialization

- Read and write v1 packets, and their base64 form.
- Read and write the v2 binary form.
- Read and write v2 JSON with shasht and the checks listed under "Encodings",
  taking the version as a number, a string or nothing.
- Tell the formats apart in `read-macaroon`.

### F1.7 Verifier

- Signatures first, then discharges by queue, then the first-party caveats.
- Exact predicates and check functions.
- A discharge that is missing, unbound, bound to another macaroon, used twice,
  or part of a cycle is refused.

### F1.8 Published vectors

- A reader for the `.vtest` and `serialization` files, run on all 19.
- The vectors of pymacaroons, go-macaroon and libsodium, written as Lisp data
  with their notices.

## M2. The macaroon release

Waits for M1 only.

### F2.1 Properties, on seeded random input

- Adding a caveat never makes `verify` accept what it refused before.
- A token verifies the same after a round trip through each format.
- Changing any octet of the v2 form outside a location makes `verify` or
  `read-macaroon` refuse the token.
- Any octets or string given to `read-macaroon` return a macaroon or signal a
  `capability-token-error`, and nothing else.

### F2.2 Limits

- Each limit refuses at its value plus one and accepts at its value.
- The number of HMAC computations in `verify` stays within a stated multiple
  of the caveats and discharges, checked on inputs built to make a naive
  verifier explode.

### F2.3 Documentation

- README with a worked example, and an "About this library" section crediting
  Claude as author and Colin as orchestrator and maintainer.
- A guide, a page on the formats, a reference for every exported symbol, and a
  security page: what a macaroon does and doesn't protect against, unsigned
  locations, root keys, side channels, and binding discharges.
- Say which system to load for macaroons alone, that `cl-caveat` gains
  Biscuit's dependencies at 0.2.0, what ABCL can't do, and how slow text is
  there.
- The examples in the documentation run as tests.

### F2.4 Release 0.1.0

- A full code review of the macaroon half, recorded with what it found.
- Full branch coverage, or each branch not reached listed with the reason.
- A run on LispWorks 8.1 on Windows, by Colin, with one command.
- CHANGELOG, and version 0.1.0. Colin merges, tags and releases.

## M3. Biscuit wire format and signatures

Waits for protocol-beta 0.1.0.

### F3.1 Messages

- Add the system and package `cl-caveat/biscuit`, and have `cl-caveat` load
  and reexport it (D4).
- Check protocol-beta against the pitch's list of what Biscuit needs.
- Load Biscuit's `schema.proto` with protocol-beta.
- Map its messages to this library's objects and back, keeping each signed
  block's bytes exactly as received.
- Refuse blocks with a Datalog version this release doesn't support.

### F3.2 Symbol and public-key tables

- The default symbols, the reserved range below 1024 and each block's own
  symbols.
- Refuse a symbol that is repeated or not yet defined (sample 039).

### F3.3 Signatures

- The signed payloads, versions 0 and 1. For version 0, follow the order the
  published tokens use, which differs from the specification's text.
- Ed25519 chains from the root public key to the last block.
- Report the version 0 discrepancy to the specification's authors, if Colin
  wants it reported.

### F3.4 Token operations

- Create a token with a root key and an optional root key id.
- Attenuate: append a block signed with a fresh key pair.
- Seal, so that no block can be added.
- List revocation identifiers.

### F3.5 Published samples for the format

- Samples 001 to 006, 020 and 039: signatures and symbols accepted or
  refused as published.

## M4. Authorizer

Waits for M3. cl-datalog 1.0.0 is released.

### F4.1 Terms, rules and expressions

- Check cl-datalog against the pitch's list of what Biscuit needs.
- Map Biscuit's terms, predicates, rules and expressions to cl-datalog's and
  back, keeping their order.
- Test that a block mapped there and back is equal to the original.
- Refuse a rule whose head has a variable missing from its body (sample 018).

### F4.2 Trust scopes

- Turn `authority`, `previous` and public keys into sets of block ids.
- Pass the origin of each fact and the trusted origins of each rule to
  cl-datalog.
- Test that a fact added in a later block never satisfies a rule, check or
  policy that doesn't trust that block.

### F4.3 Expressions

- The operations of Datalog v3.0 and v3.1, with overflow and type mismatch
  ending the authorization with an error.
- Regular expressions through cl-ppcre, with its known differences from the
  Rust implementation's regular expressions documented.

### F4.4 Checks, policies and results

- `check if` and `check all`, then allow and deny policies in order.
- The step limit, shared by everything one authorizer evaluates, with a
  default of 1000.
- Report which policy matched, or which checks failed.

### F4.5 Lisp syntax

- Facts, rules, checks and policies written as s-expressions.
- Print them back in the same syntax.

### F4.6 Published samples for 0.2.0

- The 27 samples 0.2.0 can pass: 001 to 023, 025, 027, 028 and 039. Their
  authorizer code is transcribed to s-expressions, since the text syntax is
  0.3.0.
- Check that the other 14 are refused with a clear condition, not accepted
  or misread.

## M5. One interface, and Biscuit's limits

### F5.1 One interface for both formats

- Biscuit's methods for the generic functions that M1 defined. Any change
  they need to the macaroon half goes to Colin first (D6).

### F5.2 Limits on untrusted Biscuit tokens

- Token size, block count, string and symbol lengths, and the allowed term
  types and operations, checked before a token reaches the authorizer.
- Separate limits for the authority block and for added blocks, as the
  Biscuit specification suggests.

### F5.3 Properties of Biscuit tokens

- Attenuating never makes a check pass that failed before.
- A token that verifies still verifies after a round trip through every
  serialization.
- Changing any byte of a signed block makes verification fail.

## M6. The Biscuit release

### F6.1 Documentation

- A worked example of Biscuit in the README, and its part of the guide and of
  the security page.
- API reference for every new exported symbol.
- CHANGELOG.

### F6.2 Release 0.2.0

- Confirm full branch coverage, or list each branch not reached with the
  reason.
- Confirm that both libraries underneath have releases to depend on, and are
  in Quicklisp, since `cl-caveat` itself needs them from this release on.
- A code review of the Biscuit half, and a run on LispWorks by Colin.
- Set the version to 0.2.0. Colin merges, tags and releases.
