- [[Oils Spec Tests]]
  - with a couple files from `toysh` -- more could be imported from Landley's blog
- [Smoosh Test Suite](https://github.com/mgree/smoosh/tree/master/tests/shell) (run by Oils)
- `brush` test suite is specified in YAML, and uses bash as an **oracle**
- bash-completion test suite
  - run by `brush`
- GNU Bash Test Suite
  - run by `sush`

## Test Data Formats

It would be nice to have something uniform...

- Oils uses a custom format based on shell - https://github.com/oils-for-unix/oils/wiki/Spec-Tests
- Smoosh uses `CASE.test CASE.out CASE.err` files, which is similar in concept - https://github.com/mgree/smoosh/tree/master/tests/shell
- brush uses YAML (no assertions because they are oracle tests)
- toysh?


