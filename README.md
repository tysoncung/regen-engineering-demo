# Regen Engineering demo

Delete the code, have a coding agent write it again from the written rules, and check it with the same tests.

![Running the check, deleting one server, and running it again on a newly generated one](docs/demo.gif)

This repo holds one small customer and orders service, written twice: once in JavaScript for Node, once in Python. Both were generated from the same rules, decisions and API descriptions in the `knowledge` folders. One set of 25 test scenarios checks both, over HTTP only.

It exists to make one claim checkable:

> The same knowledge regenerates into different languages, and one contract suite verifies all of them.

## Run it

You need Node 18+ and Python 3.9+. There is nothing to install.

```bash
git clone https://github.com/tysoncung/regen-engineering-demo
cd regen-engineering-demo
node verify.mjs
```

It takes a few seconds. No Python? Run `node verify.mjs typescript`.

```
25/25 scenarios passed across 6 contracts
...
PASS  typescript
PASS  python

Same knowledge. Same contracts. Different stacks. All green.
```

The folder is called `impl/typescript`, but the code in it is plain JavaScript with no build step.

## Try to break it

**Break a rule.** Change `ADDRESS_LIMIT = 20` to `50` in `impl/typescript/server.mjs` and run `node verify.mjs` again. Two scenarios in CT-004 fail.

**Delete the code.** This is the real test:

```bash
rm -rf impl/python
```

Start a coding agent in an empty folder, so that it can't read the old code or the test runner. Give it three folders:

- `customer/knowledge/`
- `orders/knowledge/`
- `knowledge/`, which describes the two endpoints the test runner needs

Ask it for one Python file, standard library only, that listens on `127.0.0.1` on the port in the `PORT` environment variable. Save the result as `impl/python/server.py` and run `node verify.mjs`.

If it passes, the knowledge was enough. If it fails, whatever the agent could not work out is missing from the knowledge. Please open an issue with what it got wrong: that is the most useful contribution there is.

## The knowledge graph, drawn from its own links

Generated with `regen-graph` from the frontmatter links, not drawn by hand. This snapshot is older than BR-011, CT-004 and CT-005, so they are missing from it. A rule with no contract pointing at it would render outlined in red, which is the traceability metric made visible.

```mermaid
flowchart LR
  subgraph customer["customer"]
    ADR-001[/"ADR-001<br/>Customer deletion is soft, not hard"/]
    BR-001["BR-001<br/>Customer email must be unique"]
    BR-002["BR-002<br/>Customer can own multiple addresses w..."]
    BR-003["BR-003<br/>Deleted customers cannot authenticate"]
    CT-001{{"CT-001<br/>Email uniqueness on registration"}}
    CT-002{{"CT-002<br/>Default address invariant"}}
    CT-003{{"CT-003<br/>Deleted customers cannot authenticate"}}
  end
  subgraph orders["orders"]
    BR-010["BR-010<br/>An order captures its shipping addres..."]
    CT-010{{"CT-010<br/>Orders capture the shipping address"}}
  end
  mod_customer[("customer")]
  mod_orders[("orders")]
  ADR-001 -..->|affects| mod_customer
  ADR-001 -..->|affects| mod_orders
  ADR-001 -->|built in| mod_customer
  BR-001 -..->|affects| mod_customer
  BR-001 -->|built in| mod_customer
  BR-002 -..->|affects| mod_customer
  BR-002 -..->|affects| mod_orders
  BR-002 -->|built in| mod_customer
  BR-003 -..->|affects| mod_customer
  BR-003 -->|built in| mod_customer
  BR-010 -..->|affects| mod_orders
  BR-010 -..->|affects| mod_customer
  BR-010 -->|built in| mod_orders
  CT-001 ==>|verifies| BR-001
  CT-002 ==>|verifies| BR-002
  CT-003 ==>|verifies| BR-003
  CT-010 ==>|verifies| BR-010
  classDef unverified stroke:#c0392b,stroke-width:2px;
  classDef mod fill:#e6f2ec,stroke:#2c7a58;
  class mod_customer,mod_orders mod
```

## What is where

```
customer/knowledge/     rules, decisions, contracts, overview
orders/knowledge/       rules, contracts, overview
knowledge/              vision, open issues, and the endpoints the tests need
contracts/run.mjs       the runner: turns contract prose into HTTP calls
impl/typescript/        generated implementation, plain JavaScript for Node
impl/python/            generated implementation, stdlib only
verify.mjs              starts each implementation, runs the same suite
```

## Do the contracts assert anything?

```bash
node contracts/vacuity.mjs
```

Traceability counts contracts that *exist*. It cannot tell whether a contract would fail if the rule it claims to verify were violated, and this repository has already produced that failure: three of five new scenarios once passed against an implementation that ignored the rule entirely, while validation reported no problems.

The check is blunt. Run the suite against a straw implementation that answers every request with a plausible shape and no behaviour. Every scenario should fail; any that passes is asserting nothing. It found one on its first run: "authentication succeeds" was checking only for a 200, which a straw returns for everything, so it now asserts that the response identifies the customer who registered.

A contract nobody has seen fail is a contract nobody has tested.

## The part that matters

Look at [`contracts/run.mjs`](contracts/run.mjs) and notice what is missing from it: any mention of TypeScript or Python. It speaks only to the HTTP interface the knowledge describes.

That is not a coding style choice, it is the load-bearing constraint. A contract that reached inside an implementation, naming a class or a function, could not survive that implementation being regenerated in another language, and stack independence would be a slogan rather than a property.

Contracts live in the knowledge tree, are versioned as knowledge, and change only when a human deliberately changes them. Regenerated code must satisfy the contracts that existed **before** it was generated. Editing a contract to make a build pass is the one genuinely destructive move available in this methodology.

## Honest limits

**The contracts under-specify.** 25 scenarios do not prove these two implementations are equivalent, only that nothing contradicts what was specified. Either could carry a resource leak, a quadratic loop, or an injection flaw and still be green. Passing a contract suite is a floor, not a proof.

**This domain was chosen to be contract-friendly.** Business rules over an HTTP interface are the easy case, and honestly so. Interface feel, animation, and performance tuning against a specific runtime resist this treatment, which is why the manifesto puts them outside L3.

**The evidence is still thin.** Python has been rebuilt from the knowledge alone, and its lock files record the result. JavaScript has only the one rebuild shown in the clip above, so [ISS-001](knowledge/issues/ISS-001.md) is still open.

**Regeneration is not deterministic.** Two runs produce different code. The standard here is behavioural equivalence under contract, not textual reproduction.

## Validate the knowledge itself

```bash
npx -p regen-engineering-schema regen-validate .    # schema and graph
npx -p regen-engineering-schema regen-impact BR-002 # regeneration scope
npx -p regen-engineering-schema regen-debt .        # the five debt metrics
```

From [regen-engineering-schema](https://github.com/tysoncung/regen-engineering-schema).

## This demo is stateless, deliberately

Nothing here touches a database, which was an unexamined limit rather than a
simplification, and it hid the first question anyone asks about a real system.

[regen-engineering-stateful](https://github.com/tysoncung/regen-engineering-stateful)
is the reference for that, and it carries the result that came out of it: an
implementation that drops every table at startup passes all eighteen of its
ordinary contract scenarios and one of ten stateful ones.

## Related work

Chad Fowler's [The Phoenix Primitives](https://chadfowler.com/regenerative-software/3mjfruwwuck2d/) (April 2026) makes a closely related case: what defines a system is what you can't delete, and the code can be regenerated from it. I found Fowler's work after I had started this project. This demo is one small, runnable test of that idea, in two languages.

## Licence

- **Code** (`impl/`, `contracts/`, `verify.mjs`, workflows): MIT, in [LICENSE](LICENSE).
- **Knowledge and documentation** (the `knowledge` folders, `docs/`, this README): CC BY-SA 4.0, in [LICENSE-docs](LICENSE-docs).
