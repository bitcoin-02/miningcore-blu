# Phoenix pool UI

The pool website is specified and will be built in [nerdminerrace](https://github.com/bitcoin-blu/nerdminerrace). The architecture document is `docs/architecture.md` in that repository (`/Users/alainhelfesntein/repositories/nerdminerrace/docs/architecture.md`).

Miningcore in this repository stays the pool engine. The new site only reads its HTTP API.

Decisions recorded there:

- Both pools, `BBLU` and `BBLU-TEST`, are on the public homepage.
- The footer matches https://www.bitcoin-blu.org.
- The Elixir app lives in nerdminerrace, not in this repository.
- It runs on the same pool machine as Miningcore.
- The first release adds a getting-started page.
- The Miningcore web UI is stopped. Phoenix is the only public website, on port 80.
- The open block keeps the 10 highest-difficulty shares. A closed block keeps its single best share. Share pages show a name as its first 5 and last 3 characters, and show the miner software in full.
