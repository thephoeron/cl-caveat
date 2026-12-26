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
  still open.
- [SURVEY.md](SURVEY.md): the novelty survey (metadata only) of prior art
  in Common Lisp and other languages.

## What it will build on

- **Macaroons** need only
  [Ironclad](https://github.com/sharplispers/ironclad).
- **Biscuit** also needs a full Datalog library,
  [cl-datalog](https://github.com/thephoeron/cl-datalog), which has been
  released as 1.0.0, and a native, portable Protocol Buffers library,
  [protocol-beta](https://github.com/thephoeron/protocol-beta), whose 0.1.0 is
  written and not yet released. Biscuit will be a second system in this
  repository, so using macaroons loads neither of them.

## About this library

The pitch, survey and build plan were written by Claude (Anthropic).
"the Phoeron" Colin J.E. Lupton <thephoeron@protonmail.com> approved the
idea, and orchestrates and maintains the project.

## License

MIT. See [LICENSE](LICENSE).
