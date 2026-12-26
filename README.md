# cl-caveat

A planned portable library of capability tokens for Common Lisp: access
tokens whose holder can add restrictions to them offline, and that nobody
can widen again. It will read, write, narrow and verify two formats:

- **Macaroons:** tokens chained with HMAC-SHA256, checked by the service
  that issued them.
- **Biscuit:** tokens signed with public keys, whose rules are written in a
  variant of Datalog and can be checked by any service that has the root
  public key.

**Status: planned. No code yet.** The first milestone, macaroons, has a
detailed plan. Macaroons are released first, as 0.1.0, and Biscuit follows.

- [PITCH.md](PITCH.md): the approved pitch, with the design, scope,
  portability approach, assumptions and the sources checked so far.
- [BUILD-PLAN.md](BUILD-PLAN.md): the implementation plan as milestones,
  features and tasks, with the design of the macaroon half and the decisions
  made so far.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## What it will build on

- **Macaroons** need
  [Ironclad](https://github.com/sharplispers/ironclad) for cryptography, and
  babel, cl-base64 and shasht for UTF-8, base64 and JSON.
- **Biscuit** needs Ironclad, babel and cl-base64 too, and a full Datalog
  library,
  [cl-datalog](https://github.com/thephoeron/cl-datalog), which has been
  released as 1.0.0, and a native, portable Protocol Buffers library,
  [protocol-beta](https://github.com/thephoeron/protocol-beta), whose 0.1.0 is
  written and not yet released.

Each format will have a system and a package of its own:

- `cl-caveat/macaroons`: macaroons only. It never loads the Datalog or
  Protocol Buffers library.
- `cl-caveat/biscuit`: Biscuit only, from 0.2.0.
- `cl-caveat`: loads and reexports both. In 0.1.0 that is macaroons alone.
  From 0.2.0 it also brings in everything Biscuit needs.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea, and orchestrates and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
