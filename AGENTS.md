# Instructions for coding agents

Quotes, invoices and credit notes for [Twenty](https://twenty.com), by Exceev Technology. These documents have legal
weight: a wrong rate, number or mention is a real problem for the person who sends one.

[`CONTRIBUTING.md`](CONTRIBUTING.md) is the reference for set-up, layout, identifiers, presets, languages and pull
requests. Read it first. This file only adds what an agent gets wrong most easily.

## Check every change

```bash
npm ci
npm test
npm run typecheck
```

Node 24.5 or later. Changed a dependency? Follow the third-party notices step in `CONTRIBUTING.md`.

## Rules

- `engine/` and `lifecycle/` stay pure: no Twenty import. The store and the clock come in as arguments.
- Identifiers are generated. Run `npm run ids:sync` after you add an entity. Never edit `src/ids.ts` or
  `ids.lock.json` by hand.
- Never state a tax rate, a legal mention or an identifier format from memory. It needs an official source and a
  `verifiedOn` date, or it does not go in. Keep each country's rules in its own preset.
- `npm run deploy` and `npm run apply` change a live workspace. Releases and publishing are the maintainer's. Ask
  first, and always name the remote.
- The CLI is `./node_modules/.bin/twenty`, never `npx twenty`.
- This repository is public. Use made-up companies, people and amounts in code, tests, samples and pull requests.

## Documents and screens

Passing tests do not prove that a page looks right.

- After a change in `render/`, run `npm run render:samples` and open the PDFs: the ones in `docs/templates/`, and the
  long invoices and quotes in `.render-out/`. Check page breaks, totals, column alignment, long names and accents.
- The PDFs in `docs/templates/` are committed. Keep a new version only when the change is meant to alter it.
- Take colours, sizes and spacing from `render/tokens.ts`.
- Fix what looks wrong and look again. Say what you did not check, such as printing or a real Twenty workspace.
