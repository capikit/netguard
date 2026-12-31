# AGENTS.md

For everyone who changes the code of **netguard**, people and AI agents. What is the same in every repository of the
family is in [the standard of capikit](https://github.com/capikit/.github/blob/main/STANDARD.md). Here:

- **It knows no program by name.** Names, folders and settings are given by who uses it.
- **It does one thing.** What only one program needs stays in that program.
- Before 1.0.0 a name can change. The tools of capikit that use it are corrected together.
- **It is asked at the moment of the connection**, with the address that was found, never before.
- A new kind of address begins closed. Loopback, link-local and the metadata of clouds have a test each.
- It imports nothing but the standard library.
- Say in the pull request what somebody could try against the change.
- Nothing private in the code, the tests or the messages. No target of the Makefile deletes files.

`make build`, `make test`, `make cover` (the total coverage) and `make check` (all the checks).
