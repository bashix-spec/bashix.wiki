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



## Idea for Common Format

- JSON that can be re-exported to `CASE.test CASE.out CASE.err` with `jq`
- XML that can be re-exported to `CASE.test CASE.out CASE.err` with an equivalent too, like xq?

I think it should be a FLAT list of records, with TAGS.

### Schema for Tests

ALL are optional?

* sh_code_str
* sh_dialect  = this could be POSIX sh, bash, etc.
* assertions - denormalized?
  * {shell1, expect_stdout, expect_stderr, expect_status}
  * {shell2, expect_stdout, expect_stderr, expect_status}
  * {shell_regex, expect_stdout, expect_stderr, expect_status}
* tags: "failures_allowed" ?


### Schema for Results

For all of the following

* actual - for analyzing runs!!
  * actual_stdout
  * actual_stderr
  * actual_status


### Runtime

* each test runs in a clean temp dir?
* `$SH` vs. `$TEST_SHELL`




